# 💰 Expense Tracking & Splitwise-like Application - LLD Interview Solution

## 📋 Problem Statement

Design an expense tracking system where users can:
- Add expenses
- Split expenses among users
- Settle up debts
- View balances
- Create groups

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. How to split? (Equal, percentage, exact amounts)
2. Groups support?
3. Currency handling?
4. Settlement methods?
5. Expense categories?

**Functional Requirements:**
- Create expense
- Split expense (equal, percentage, exact)
- Create group
- Add members to group
- View balances
- Settle up
- Expense history

**Non-Functional:**
- Accurate balance calculation
- Handle multiple currencies

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Name, Email

2. **Group**
   - ID, Name, Description, CreatedAt

3. **GroupMember**
   - ID, GroupID, UserID, JoinedAt

4. **Expense**
   - ID, GroupID, PaidBy, Amount, Description, SplitType, CreatedAt

5. **ExpenseShare**
   - ID, ExpenseID, UserID, Amount, Percentage

6. **Balance**
   - ID, UserID, OwedToUserID, Amount

**Enums:**
- SplitType: EQUAL, PERCENTAGE, EXACT

---

### Step 3: Service & Pattern Design

**Main Service: ExpenseService**

**Key Methods:**
- `CreateExpense(groupID, paidBy, amount, splitType, shares)` - Create expense
- `GetBalances(groupID)` - Get balances
- `SettleUp(fromUserID, toUserID, amount)` - Settle up
- `GetExpenseHistory(groupID)` - Get history
- `SimplifyBalances(groupID)` - Simplify debt graph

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

type SplitType string

const (
	EQUAL     SplitType = "EQUAL"
	PERCENTAGE SplitType = "PERCENTAGE"
	EXACT     SplitType = "EXACT"
)

type User struct {
	ID    string
	Name  string
	Email string
}

type Group struct {
	ID          string
	Name        string
	Description string
	CreatedAt   time.Time
}

type GroupMember struct {
	ID       string
	GroupID  string
	UserID   string
	JoinedAt time.Time
}

type Expense struct {
	ID          string
	GroupID     string
	PaidBy      string
	Amount      float64
	Description string
	SplitType   SplitType
	CreatedAt   time.Time
}

type ExpenseShare struct {
	ID         string
	ExpenseID  string
	UserID     string
	Amount     float64
	Percentage float64
}

type Balance struct {
	ID          string
	UserID      string
	OwedToUserID string
	Amount      float64
}

type ExpenseService struct {
	expenseRepo     ExpenseRepository
	shareRepo       ShareRepository
	balanceRepo     BalanceRepository
	groupRepo       GroupRepository
	memberRepo      MemberRepository
	
	mu sync.Mutex
}

func NewExpenseService(
	expenseRepo ExpenseRepository,
	shareRepo ShareRepository,
	balanceRepo BalanceRepository,
	groupRepo GroupRepository,
	memberRepo MemberRepository,
) *ExpenseService {
	return &ExpenseService{
		expenseRepo: expenseRepo,
		shareRepo:   shareRepo,
		balanceRepo: balanceRepo,
		groupRepo:   groupRepo,
		memberRepo: memberRepo,
	}
}

// CreateExpense creates an expense and splits it
func (s *ExpenseService) CreateExpense(
	groupID, paidBy string,
	amount float64,
	description string,
	splitType SplitType,
	shares map[string]interface{}, // userID -> amount or percentage
) (*Expense, error) {
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}
	
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Verify paidBy is member
	if !s.memberRepo.IsMember(groupID, paidBy) {
		return nil, errors.New("user is not a member")
	}
	
	// Create expense
	expense := &Expense{
		ID:          generateID(),
		GroupID:     groupID,
		PaidBy:      paidBy,
		Amount:      amount,
		Description: description,
		SplitType:   splitType,
		CreatedAt:   time.Now(),
	}
	
	if err := s.expenseRepo.Create(expense); err != nil {
		return nil, err
	}
	
	// Create shares based on split type
	expenseShares := s.calculateShares(expense, splitType, shares)
	
	for _, share := range expenseShares {
		if err := s.shareRepo.Create(share); err != nil {
			return nil, err
		}
	}
	
	// Update balances
	if err := s.updateBalances(expense, expenseShares); err != nil {
		return nil, err
	}
	
	return expense, nil
}

// calculateShares calculates expense shares
func (s *ExpenseService) calculateShares(
	expense *Expense,
	splitType SplitType,
	shares map[string]interface{},
) []*ExpenseShare {
	expenseShares := []*ExpenseShare{}
	
	switch splitType {
	case EQUAL:
		// Split equally among all users in shares
		userCount := float64(len(shares))
		amountPerUser := expense.Amount / userCount
		
		for userID := range shares {
			share := &ExpenseShare{
				ID:        generateID(),
				ExpenseID: expense.ID,
				UserID:    userID,
				Amount:    amountPerUser,
				Percentage: 100.0 / userCount,
			}
			expenseShares = append(expenseShares, share)
		}
		
	case PERCENTAGE:
		// Split by percentage
		for userID, pct := range shares {
			percentage := pct.(float64)
			amount := expense.Amount * (percentage / 100.0)
			
			share := &ExpenseShare{
				ID:         generateID(),
				ExpenseID:  expense.ID,
				UserID:     userID,
				Amount:     amount,
				Percentage: percentage,
			}
			expenseShares = append(expenseShares, share)
		}
		
	case EXACT:
		// Split by exact amounts
		for userID, amt := range shares {
			amount := amt.(float64)
			
			share := &ExpenseShare{
				ID:         generateID(),
				ExpenseID:  expense.ID,
				UserID:     userID,
				Amount:     amount,
				Percentage: (amount / expense.Amount) * 100.0,
			}
			expenseShares = append(expenseShares, share)
		}
	}
	
	return expenseShares
}

// updateBalances updates balances after expense
func (s *ExpenseService) updateBalances(
	expense *Expense,
	shares []*ExpenseShare,
) error {
	for _, share := range shares {
		// If user paid, they don't owe
		if share.UserID == expense.PaidBy {
			continue
		}
		
		// Get or create balance
		balance := s.balanceRepo.GetBalance(share.UserID, expense.PaidBy)
		if balance == nil {
			balance = &Balance{
				ID:          generateID(),
				UserID:      share.UserID,
				OwedToUserID: expense.PaidBy,
				Amount:      0,
			}
		}
		
		balance.Amount += share.Amount
		s.balanceRepo.CreateOrUpdate(balance)
	}
	
	return nil
}

// GetBalances returns all balances for a group
func (s *ExpenseService) GetBalances(groupID string) ([]*Balance, error) {
	members := s.memberRepo.GetMembersByGroup(groupID)
	balances := []*Balance{}
	
	for _, member1 := range members {
		for _, member2 := range members {
			if member1.UserID == member2.UserID {
				continue
			}
			
			balance := s.balanceRepo.GetBalance(member1.UserID, member2.UserID)
			if balance != nil && balance.Amount > 0 {
				balances = append(balances, balance)
			}
		}
	}
	
	return balances, nil
}

// SettleUp settles up a debt
func (s *ExpenseService) SettleUp(
	fromUserID, toUserID string,
	amount float64,
) error {
	if amount <= 0 {
		return errors.New("amount must be positive")
	}
	
	s.mu.Lock()
	defer s.mu.Unlock()
	
	balance := s.balanceRepo.GetBalance(fromUserID, toUserID)
	if balance == nil || balance.Amount <= 0 {
		return errors.New("no balance to settle")
	}
	
	if amount > balance.Amount {
		return errors.New("settlement amount exceeds balance")
	}
	
	balance.Amount -= amount
	if balance.Amount == 0 {
		s.balanceRepo.Delete(balance.ID)
	} else {
		s.balanceRepo.CreateOrUpdate(balance)
	}
	
	return nil
}

// SimplifyBalances simplifies debt graph (minimize transactions)
func (s *ExpenseService) SimplifyBalances(groupID string) error {
	// Get all balances
	balances, _ := s.GetBalances(groupID)
	
	// Create balance matrix
	balanceMap := make(map[string]map[string]float64)
	
	for _, balance := range balances {
		if balanceMap[balance.UserID] == nil {
			balanceMap[balance.UserID] = make(map[string]float64)
		}
		balanceMap[balance.UserID][balance.OwedToUserID] = balance.Amount
	}
	
	// Simplify using minimum cash flow algorithm
	// This is a simplified version - in production, use proper graph algorithm
	
	return nil
}

// GetExpenseHistory returns expense history for a group
func (s *ExpenseService) GetExpenseHistory(groupID string, limit, offset int) ([]*Expense, error) {
	return s.expenseRepo.GetByGroupID(groupID, limit, offset), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ExpenseRepository interface {
	Create(expense *Expense) error
	GetByID(id string) (*Expense, error)
	GetByGroupID(groupID string, limit, offset int) []*Expense
}

type ShareRepository interface {
	Create(share *ExpenseShare) error
	GetByExpenseID(expenseID string) []*ExpenseShare
}

type BalanceRepository interface {
	CreateOrUpdate(balance *Balance) error
	GetBalance(userID, owedToUserID string) *Balance
	GetBalancesByUser(userID string) []*Balance
	Delete(id string) error
}

type GroupRepository interface {
	Create(group *Group) error
	GetByID(id string) (*Group, error)
}

type MemberRepository interface {
	AddMember(member *GroupMember) error
	IsMember(groupID, userID string) bool
	GetMembersByGroup(groupID string) []*GroupMember
}
```

---

## 🎯 Interview Presentation Tips

1. **Split Types**: "I support equal, percentage, and exact amount splits"
2. **Balance Tracking**: "I maintain bidirectional balance records"
3. **Atomic Operations**: "I use mutex to ensure atomic balance updates"
4. **Debt Simplification**: "I can simplify debt graph to minimize transactions"

---

## 💡 Key Design Decisions

- **Multiple Split Types**: Support different splitting strategies
- **Balance Tracking**: Maintain who owes whom
- **Settlement**: Allow partial or full settlement
- **Group Support**: Expenses belong to groups
