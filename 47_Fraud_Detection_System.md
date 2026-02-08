# 🚨 Fraud Detection System Design - LLD Interview Solution

## 📋 Problem Statement

Design a fraud detection system where:
- Monitor transactions
- Detect suspicious patterns
- Score transactions
- Flag fraudulent transactions
- Learn from patterns

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Detection methods? (Rule-based, ML-based)
2. Real-time vs batch?
3. False positive handling?
4. Pattern types?
5. Alert mechanism?

**Functional Requirements:**
- Process transaction
- Score transaction
- Flag fraud
- Review flagged transactions
- Update rules

**Non-Functional:**
- Low latency
- High accuracy
- Handle high volume

---

### Step 2: Entity Design

**Entities:**

1. **Transaction**
   - ID, UserID, Amount, MerchantID, Location, Timestamp, Status

2. **FraudScore**
   - ID, TransactionID, Score, Reasons, IsFlagged, CreatedAt

3. **FraudRule**
   - ID, Name, Condition, Threshold, IsActive, CreatedAt

4. **FraudPattern**
   - ID, PatternType, Description, IsActive

**Enums:**
- TransactionStatus: PENDING, APPROVED, REJECTED, FLAGGED
- PatternType: VELOCITY, AMOUNT, LOCATION, TIME

---

### Step 3: Service & Pattern Design

**Main Service: FraudDetectionService**

**Key Methods:**
- `ProcessTransaction(transaction)` - Process
- `CalculateFraudScore(transaction)` - Calculate score
- `CheckRules(transaction)` - Check rules
- `FlagTransaction(transactionID, reasons)` - Flag
- `ReviewTransaction(transactionID, isFraud)` - Review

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

type TransactionStatus string

const (
	PENDING  TransactionStatus = "PENDING"
	APPROVED TransactionStatus = "APPROVED"
	REJECTED TransactionStatus = "REJECTED"
	FLAGGED  TransactionStatus = "FLAGGED"
)

type PatternType string

const (
	VELOCITY PatternType = "VELOCITY"
	AMOUNT   PatternType = "AMOUNT"
	LOCATION PatternType = "LOCATION"
	TIME     PatternType = "TIME"
)

type Transaction struct {
	ID        string
	UserID    string
	Amount    float64
	MerchantID string
	Location  string
	Timestamp time.Time
	Status    TransactionStatus
}

type FraudScore struct {
	ID          string
	TransactionID string
	Score       float64 // 0-100
	Reasons     []string
	IsFlagged   bool
	CreatedAt   time.Time
}

type FraudRule struct {
	ID        string
	Name      string
	Condition string
	Threshold float64
	IsActive  bool
	CreatedAt time.Time
}

type FraudPattern struct {
	ID          string
	PatternType PatternType
	Description string
	IsActive    bool
}

type FraudDetectionService struct {
	transactionRepo TransactionRepository
	scoreRepo       ScoreRepository
	ruleRepo        RuleRepository
	patternRepo     PatternRepository
	
	mu sync.Mutex
}

func NewFraudDetectionService(
	transactionRepo TransactionRepository,
	scoreRepo ScoreRepository,
	ruleRepo RuleRepository,
	patternRepo PatternRepository,
) *FraudDetectionService {
	return &FraudDetectionService{
		transactionRepo: transactionRepo,
		scoreRepo:       scoreRepo,
		ruleRepo:        ruleRepo,
		patternRepo:     patternRepo,
	}
}

// ProcessTransaction processes a transaction for fraud
func (s *FraudDetectionService) ProcessTransaction(
	transaction *Transaction,
) (*FraudScore, error) {
	// Calculate fraud score
	score, reasons := s.calculateFraudScore(transaction)
	
	fraudScore := &FraudScore{
		ID:            generateID(),
		TransactionID: transaction.ID,
		Score:         score,
		Reasons:       reasons,
		IsFlagged:     score >= 70, // Threshold
		CreatedAt:     time.Now(),
	}
	
	if err := s.scoreRepo.Create(fraudScore); err != nil {
		return nil, err
	}
	
	// Update transaction status
	if fraudScore.IsFlagged {
		transaction.Status = FLAGGED
		s.transactionRepo.Update(transaction)
	} else if score < 30 {
		transaction.Status = APPROVED
		s.transactionRepo.Update(transaction)
	} else {
		transaction.Status = PENDING // Manual review
		s.transactionRepo.Update(transaction)
	}
	
	return fraudScore, nil
}

// calculateFraudScore calculates fraud score
func (s *FraudDetectionService) calculateFraudScore(
	transaction *Transaction,
) (float64, []string) {
	score := 0.0
	reasons := []string{}
	
	// Check velocity (too many transactions in short time)
	recentCount := s.transactionRepo.CountByUserAndTimeRange(
		transaction.UserID,
		transaction.Timestamp.Add(-1*time.Hour),
		transaction.Timestamp,
	)
	
	if recentCount > 10 {
		score += 30.0
		reasons = append(reasons, "High transaction velocity")
	}
	
	// Check amount (unusually large)
	avgAmount := s.transactionRepo.GetAverageAmountByUser(transaction.UserID)
	if avgAmount > 0 && transaction.Amount > avgAmount*3 {
		score += 25.0
		reasons = append(reasons, "Unusually large amount")
	}
	
	// Check location (unusual location)
	recentLocations := s.transactionRepo.GetRecentLocationsByUser(
		transaction.UserID,
		10,
	)
	
	isUnusualLocation := true
	for _, loc := range recentLocations {
		if loc == transaction.Location {
			isUnusualLocation = false
			break
		}
	}
	
	if isUnusualLocation && len(recentLocations) > 0 {
		score += 20.0
		reasons = append(reasons, "Unusual location")
	}
	
	// Check time (unusual time)
	hour := transaction.Timestamp.Hour()
	if hour < 6 || hour > 23 {
		score += 15.0
		reasons = append(reasons, "Unusual transaction time")
	}
	
	// Check rules
	ruleScore, ruleReasons := s.checkRules(transaction)
	score += ruleScore
	reasons = append(reasons, ruleReasons...)
	
	if score > 100 {
		score = 100
	}
	
	return score, reasons
}

// checkRules checks fraud rules
func (s *FraudDetectionService) checkRules(
	transaction *Transaction,
) (float64, []string) {
	rules := s.ruleRepo.GetActiveRules()
	score := 0.0
	reasons := []string{}
	
	for _, rule := range rules {
		// Evaluate rule condition (simplified)
		if s.evaluateRule(rule, transaction) {
			score += rule.Threshold
			reasons = append(reasons, rule.Name)
		}
	}
	
	return score, reasons
}

// evaluateRule evaluates a rule (simplified)
func (s *FraudDetectionService) evaluateRule(
	rule *FraudRule,
	transaction *Transaction,
) bool {
	// In production, use proper rule engine
	// For now, simple condition matching
	return true // Simplified
}

// ReviewTransaction reviews a flagged transaction
func (s *FraudDetectionService) ReviewTransaction(
	transactionID string,
	isFraud bool,
) error {
	transaction, err := s.transactionRepo.GetByID(transactionID)
	if err != nil {
		return err
	}
	
	if isFraud {
		transaction.Status = REJECTED
	} else {
		transaction.Status = APPROVED
	}
	
	return s.transactionRepo.Update(transaction)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type TransactionRepository interface {
	Create(transaction *Transaction) error
	GetByID(id string) (*Transaction, error)
	Update(transaction *Transaction) error
	CountByUserAndTimeRange(userID string, start, end time.Time) int
	GetAverageAmountByUser(userID string) float64
	GetRecentLocationsByUser(userID string, limit int) []string
}

type ScoreRepository interface {
	Create(score *FraudScore) error
	GetByTransactionID(transactionID string) *FraudScore
}

type RuleRepository interface {
	Create(rule *FraudRule) error
	GetActiveRules() []*FraudRule
	Update(rule *FraudRule) error
}

type PatternRepository interface {
	Create(pattern *FraudPattern) error
	GetActivePatterns() []*FraudPattern
}
```

---

## 🎯 Interview Presentation Tips

1. **Multi-Factor Scoring**: "I calculate score based on velocity, amount, location, and time"
2. **Rule Engine**: "I support configurable fraud rules"
3. **Threshold-Based**: "I flag transactions above threshold score"
4. **Review Process**: "I support manual review for flagged transactions"

---

## 💡 Key Design Decisions

- **Multi-Factor Analysis**: Combine multiple signals
- **Configurable Rules**: Support custom fraud rules
- **Score Threshold**: Flag based on score threshold
- **Review Workflow**: Manual review for flagged transactions
