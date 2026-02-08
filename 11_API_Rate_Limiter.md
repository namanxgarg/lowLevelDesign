# ⚡ API Rate Limiter Service - LLD Interview Solution

## 📋 Problem Statement

Design an API rate limiter that:
- Limits requests per user/IP
- Supports different rate limit strategies (sliding window, token bucket)
- Works in distributed systems
- Configurable limits per endpoint

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Rate limit by user, IP, or both?
2. What rate limit strategy? (Fixed window, sliding window, token bucket)
3. Distributed system? (Need shared state)
4. Different limits per endpoint?
5. What happens when limit exceeded? (429 status)

**Functional Requirements:**
- Check if request allowed
- Track request count
- Reset limits after time window
- Support multiple strategies
- Per-endpoint limits

**Non-Functional:**
- Low latency (< 1ms)
- Handle high throughput
- Thread-safe

---

### Step 2: Entity Design

**Entities:**

1. **RateLimitRule**
   - ID, Endpoint, Limit, WindowSeconds, Strategy

2. **RateLimitRecord**
   - Key (userID/IP), Endpoint, Count, WindowStart, ExpiresAt

**Enums:**
- RateLimitStrategy: FIXED_WINDOW, SLIDING_WINDOW, TOKEN_BUCKET

---

### Step 3: Service & Pattern Design

**Main Service: RateLimiterService**

**Key Methods:**
- `IsAllowed(key, endpoint)` - Check if request allowed
- `RecordRequest(key, endpoint)` - Record request
- `GetRemainingRequests(key, endpoint)` - Get remaining count

**Design Patterns:**
- **Strategy Pattern**: Different rate limit algorithms
- **Repository Pattern**: Data access (Redis for distributed)

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

type RateLimitStrategy string

const (
	FIXED_WINDOW   RateLimitStrategy = "FIXED_WINDOW"
	SLIDING_WINDOW RateLimitStrategy = "SLIDING_WINDOW"
	TOKEN_BUCKET   RateLimitStrategy = "TOKEN_BUCKET"
)

type RateLimitRule struct {
	ID           string
	Endpoint     string
	Limit        int
	WindowSeconds int
	Strategy     RateLimitStrategy
}

type RateLimitRecord struct {
	Key         string
	Endpoint    string
	Count       int
	WindowStart time.Time
	ExpiresAt   time.Time
	Tokens      int // For token bucket
	LastRefill  time.Time
}

type RateLimiterService struct {
	rules    map[string]*RateLimitRule // endpoint -> rule
	records  map[string]*RateLimitRecord // key+endpoint -> record
	mu       sync.RWMutex
	
	defaultLimit int
	defaultWindow time.Duration
}

func NewRateLimiterService() *RateLimiterService {
	return &RateLimiterService{
		rules:        make(map[string]*RateLimitRule),
		records:      make(map[string]*RateLimitRecord),
		defaultLimit: 100,
		defaultWindow: 60 * time.Second,
	}
}

// AddRule adds a rate limit rule for an endpoint
func (s *RateLimiterService) AddRule(rule *RateLimitRule) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.rules[rule.Endpoint] = rule
}

// IsAllowed checks if request is allowed
func (s *RateLimiterService) IsAllowed(key, endpoint string) (bool, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Get rule for endpoint
	rule := s.getRule(endpoint)
	
	// Get or create record
	recordKey := fmt.Sprintf("%s:%s", key, endpoint)
	record := s.getOrCreateRecord(recordKey, rule)
	
	// Apply strategy
	allowed := false
	switch rule.Strategy {
	case FIXED_WINDOW:
		allowed = s.checkFixedWindow(record, rule)
	case SLIDING_WINDOW:
		allowed = s.checkSlidingWindow(record, rule)
	case TOKEN_BUCKET:
		allowed = s.checkTokenBucket(record, rule)
	default:
		allowed = s.checkFixedWindow(record, rule)
	}
	
	if allowed {
		record.Count++
		s.records[recordKey] = record
	}
	
	return allowed, nil
}

// checkFixedWindow checks fixed window rate limit
func (s *RateLimiterService) checkFixedWindow(
	record *RateLimitRecord,
	rule *RateLimitRule,
) bool {
	now := time.Now()
	
	// Check if window expired
	if now.After(record.ExpiresAt) {
		// Reset window
		record.Count = 0
		record.WindowStart = now
		record.ExpiresAt = now.Add(time.Duration(rule.WindowSeconds) * time.Second)
		return true
	}
	
	// Check limit
	return record.Count < rule.Limit
}

// checkSlidingWindow checks sliding window rate limit
func (s *RateLimiterService) checkSlidingWindow(
	record *RateLimitRecord,
	rule *RateLimitRule,
) bool {
	// For simplicity, using fixed window
	// In production, use Redis with sorted sets for true sliding window
	return s.checkFixedWindow(record, rule)
}

// checkTokenBucket checks token bucket rate limit
func (s *RateLimiterService) checkTokenBucket(
	record *RateLimitRecord,
	rule *RateLimitRule,
) bool {
	now := time.Now()
	
	// Refill tokens if needed
	if record.LastRefill.IsZero() {
		record.Tokens = rule.Limit
		record.LastRefill = now
	} else {
		// Calculate tokens to add
		elapsed := now.Sub(record.LastRefill)
		tokensToAdd := int(elapsed.Seconds()) * (rule.Limit / rule.WindowSeconds)
		
		if tokensToAdd > 0 {
			record.Tokens = min(record.Tokens+tokensToAdd, rule.Limit)
			record.LastRefill = now
		}
	}
	
	// Check if token available
	if record.Tokens > 0 {
		record.Tokens--
		return true
	}
	
	return false
}

// GetRemainingRequests returns remaining requests
func (s *RateLimiterService) GetRemainingRequests(key, endpoint string) (int, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	
	rule := s.getRule(endpoint)
	recordKey := fmt.Sprintf("%s:%s", key, endpoint)
	
	record, exists := s.records[recordKey]
	if !exists {
		return rule.Limit, nil
	}
	
	// Check if window expired
	if time.Now().After(record.ExpiresAt) {
		return rule.Limit, nil
	}
	
	remaining := rule.Limit - record.Count
	if remaining < 0 {
		remaining = 0
	}
	
	return remaining, nil
}

// getRule gets rule for endpoint or returns default
func (s *RateLimiterService) getRule(endpoint string) *RateLimitRule {
	if rule, exists := s.rules[endpoint]; exists {
		return rule
	}
	
	// Default rule
	return &RateLimitRule{
		ID:           "default",
		Endpoint:     endpoint,
		Limit:        s.defaultLimit,
		WindowSeconds: int(s.defaultWindow.Seconds()),
		Strategy:     FIXED_WINDOW,
	}
}

// getOrCreateRecord gets or creates rate limit record
func (s *RateLimiterService) getOrCreateRecord(
	recordKey string,
	rule *RateLimitRule,
) *RateLimitRecord {
	record, exists := s.records[recordKey]
	
	if !exists || time.Now().After(record.ExpiresAt) {
		now := time.Now()
		record = &RateLimitRecord{
			Key:         recordKey,
			Endpoint:    rule.Endpoint,
			Count:       0,
			WindowStart: now,
			ExpiresAt:   now.Add(time.Duration(rule.WindowSeconds) * time.Second),
			Tokens:      rule.Limit,
			LastRefill:  now,
		}
	}
	
	return record
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}

// Example usage
func main() {
	limiter := NewRateLimiterService()
	
	// Add rule for specific endpoint
	limiter.AddRule(&RateLimitRule{
		ID:           "api1",
		Endpoint:     "/api/users",
		Limit:        10,
		WindowSeconds: 60,
		Strategy:     FIXED_WINDOW,
	})
	
	// Check rate limit
	allowed, _ := limiter.IsAllowed("user123", "/api/users")
	fmt.Printf("Allowed: %v\n", allowed)
	
	remaining, _ := limiter.GetRemainingRequests("user123", "/api/users")
	fmt.Printf("Remaining: %d\n", remaining)
}
```

---

## 🎯 Interview Presentation Tips

1. **Strategy Pattern**: "I support multiple algorithms via strategy pattern"
2. **Fixed Window**: "Simplest, resets at window boundary"
3. **Token Bucket**: "Refills tokens over time, allows bursts"
4. **Distributed**: "For production, use Redis for shared state"

---

## 💡 Key Design Decisions

- **Multiple Strategies**: Support different algorithms
- **Per-Endpoint Rules**: Configurable limits per endpoint
- **Thread Safety**: Use mutex for concurrent access
- **Distributed Support**: Design for Redis integration
