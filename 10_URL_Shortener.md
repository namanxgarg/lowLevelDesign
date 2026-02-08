# 🔗 URL Shortener Service - LLD Interview Solution

## 📋 Problem Statement

Design a URL shortener service (like bit.ly) where users can:
- Shorten long URLs
- Redirect to original URL
- Track click analytics
- Set custom short codes (optional)
- Set expiration dates (optional)

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Short URL format? (e.g., bit.ly/abc123)
2. Custom short codes allowed?
3. Expiration support?
4. Analytics requirements?
5. Scale? (How many URLs per day?)

**Functional Requirements:**
- Shorten URL
- Redirect to original URL
- Get analytics (click count, timestamps)
- Custom short code (if available)
- Expiration handling

**Non-Functional:**
- Fast redirection (< 10ms)
- Handle millions of URLs
- Unique short code generation

---

### Step 2: Entity Design

**Entities:**

1. **ShortURL**
   - ID, OriginalURL, ShortCode, CreatedAt, ExpiresAt, ClickCount, UserID

2. **ClickAnalytics**
   - ID, ShortCode, ClickedAt, IPAddress, UserAgent, Referrer

**Enums:**
- None needed

---

### Step 3: Service & Pattern Design

**Main Service: URLShortenerService**

**Key Methods:**
- `ShortenURL(originalURL, customCode, expiresAt)` - Create short URL
- `GetOriginalURL(shortCode)` - Get original URL
- `Redirect(shortCode)` - Redirect (increment count)
- `GetAnalytics(shortCode)` - Get click analytics
- `GenerateShortCode()` - Generate unique code

**Design Patterns:**
- **Repository Pattern**: Data access
- **Strategy Pattern**: Different encoding strategies (base62, UUID)
- **Factory Pattern**: Code generation

---

### Step 4: Code Implementation

```go
package main

import (
	"crypto/rand"
	"encoding/base64"
	"errors"
	"fmt"
	"math/big"
	"strings"
	"sync"
	"time"
)

type ShortURL struct {
	ID          string
	OriginalURL string
	ShortCode   string
	CreatedAt   time.Time
	ExpiresAt   *time.Time
	ClickCount  int
	UserID      string
}

type ClickAnalytics struct {
	ID        string
	ShortCode string
	ClickedAt time.Time
	IPAddress string
	UserAgent string
	Referrer  string
}

type URLShortenerService struct {
	urlRepo    URLRepository
	analyticsRepo AnalyticsRepository
	
	// Base62 characters for encoding
	base62Chars string
	mu          sync.Mutex
}

func NewURLShortenerService(
	urlRepo URLRepository,
	analyticsRepo AnalyticsRepository,
) *URLShortenerService {
	return &URLShortenerService{
		urlRepo:      urlRepo,
		analyticsRepo: analyticsRepo,
		base62Chars:  "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz",
	}
}

// ShortenURL creates a short URL
func (s *URLShortenerService) ShortenURL(
	originalURL string,
	customCode string,
	expiresAt *time.Time,
	userID string,
) (*ShortURL, error) {
	// Validate URL
	if !s.isValidURL(originalURL) {
		return nil, errors.New("invalid URL")
	}
	
	var shortCode string
	var err error
	
	if customCode != "" {
		// Check if custom code is available
		if s.urlRepo.ShortCodeExists(customCode) {
			return nil, errors.New("custom code already exists")
		}
		shortCode = customCode
	} else {
		// Generate unique code
		shortCode, err = s.generateUniqueCode()
		if err != nil {
			return nil, err
		}
	}
	
	shortURL := &ShortURL{
		ID:          generateID(),
		OriginalURL: originalURL,
		ShortCode:   shortCode,
		CreatedAt:   time.Now(),
		ExpiresAt:   expiresAt,
		ClickCount:  0,
		UserID:      userID,
	}
	
	if err := s.urlRepo.CreateShortURL(shortURL); err != nil {
		return nil, err
	}
	
	return shortURL, nil
}

// GetOriginalURL gets original URL by short code
func (s *URLShortenerService) GetOriginalURL(shortCode string) (string, error) {
	shortURL, err := s.urlRepo.GetByShortCode(shortCode)
	if err != nil {
		return "", errors.New("short URL not found")
	}
	
	// Check expiration
	if shortURL.ExpiresAt != nil && time.Now().After(*shortURL.ExpiresAt) {
		return "", errors.New("short URL has expired")
	}
	
	return shortURL.OriginalURL, nil
}

// Redirect redirects to original URL and tracks analytics
func (s *URLShortenerService) Redirect(
	shortCode string,
	ipAddress, userAgent, referrer string,
) (string, error) {
	originalURL, err := s.GetOriginalURL(shortCode)
	if err != nil {
		return "", err
	}
	
	// Increment click count
	if err := s.urlRepo.IncrementClickCount(shortCode); err != nil {
		return "", err
	}
	
	// Record analytics
	analytics := &ClickAnalytics{
		ID:        generateID(),
		ShortCode: shortCode,
		ClickedAt: time.Now(),
		IPAddress: ipAddress,
		UserAgent: userAgent,
		Referrer:  referrer,
	}
	
	// Async analytics recording (don't block redirect)
	go s.analyticsRepo.RecordClick(analytics)
	
	return originalURL, nil
}

// GetAnalytics returns analytics for a short URL
func (s *URLShortenerService) GetAnalytics(shortCode string) (*ShortURL, []*ClickAnalytics, error) {
	shortURL, err := s.urlRepo.GetByShortCode(shortCode)
	if err != nil {
		return nil, nil, err
	}
	
	analytics := s.analyticsRepo.GetClicksByShortCode(shortCode)
	
	return shortURL, analytics, nil
}

// generateUniqueCode generates a unique short code
func (s *URLShortenerService) generateUniqueCode() (string, error) {
	maxAttempts := 10
	
	for i := 0; i < maxAttempts; i++ {
		// Generate random number
		randomNum, err := rand.Int(rand.Reader, big.NewInt(1e12))
		if err != nil {
			return "", err
		}
		
		// Convert to base62
		code := s.encodeBase62(randomNum.Int64())
		
		// Check if code exists
		if !s.urlRepo.ShortCodeExists(code) {
			return code, nil
		}
	}
	
	return "", errors.New("failed to generate unique code")
}

// encodeBase62 encodes number to base62 string
func (s *URLShortenerService) encodeBase62(num int64) string {
	if num == 0 {
		return "0"
	}
	
	var result strings.Builder
	base := int64(len(s.base62Chars))
	
	for num > 0 {
		result.WriteByte(s.base62Chars[num%base])
		num /= base
	}
	
	// Reverse string
	runes := []rune(result.String())
	for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
		runes[i], runes[j] = runes[j], runes[i]
	}
	
	return string(runes)
}

// isValidURL validates URL format
func (s *URLShortenerService) isValidURL(url string) bool {
	return strings.HasPrefix(url, "http://") || strings.HasPrefix(url, "https://")
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type URLRepository interface {
	CreateShortURL(shortURL *ShortURL) error
	GetByShortCode(shortCode string) (*ShortURL, error)
	ShortCodeExists(shortCode string) bool
	IncrementClickCount(shortCode string) error
	GetShortURLsByUser(userID string) []*ShortURL
}

type AnalyticsRepository interface {
	RecordClick(analytics *ClickAnalytics) error
	GetClicksByShortCode(shortCode string) []*ClickAnalytics
}
```

---

## 🎯 Interview Presentation Tips

1. **Code Generation**: "I use base62 encoding for compact codes"
2. **Uniqueness**: "I check database for collisions and retry"
3. **Analytics**: "I record clicks asynchronously to not block redirects"
4. **Expiration**: "I check expiration on each redirect"

---

## 💡 Key Design Decisions

- **Base62 Encoding**: Compact, URL-safe codes
- **Collision Handling**: Retry on collision
- **Async Analytics**: Don't block redirects
- **Expiration Check**: Validate on each access
