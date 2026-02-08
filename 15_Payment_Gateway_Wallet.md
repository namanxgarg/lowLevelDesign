# 💳 Payment Gateway Wallet System - LLD Interview Solution

## 📋 Problem Statement

Design a payment gateway wallet system where users can:
- Add money to wallet
- Make payments
- Transfer money to other users
- View transaction history
- Refund transactions

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Payment methods? (Card, UPI, Net Banking)
2. Transaction fees?
3. Refund policy?
4. Wallet limits?
5. KYC requirements?

**Functional Requirements:**
- Add money to wallet
- Make payment
- Transfer to user
- Get balance
- Transaction history
- Refund payment

**Non-Functional:**
- Transaction atomicity
- Prevent double spending
- Audit trail

---

### Step 2: Entity Design

**Entities:**

1. **Wallet**
   - ID, UserID, Balance, Currency, CreatedAt

2. **Transaction**
   - ID, WalletID, Type, Amount, Status, Description, CreatedAt, ReferenceID

3. **PaymentMethod**
   - ID, UserID, Type, Details, IsActive

**Enums:**
- TransactionType: CREDIT, DEBIT, REFUND, TRANSFER
- TransactionStatus: PENDING, SUCCESS, FAILED, REVERSED
- PaymentMethodType: CARD, UPI, NET_BANKING

---

### Step 3: Service & Pattern Design

**Main Service: WalletService**

**Key Methods:**
- `AddMoney(walletID, amount, paymentMethodID)` - Add money
- `MakePayment(walletID, amount, merchantID)` - Make payment
- `Transfer(fromWalletID, toWalletID, amount)` - Transfer
- `GetBalance(walletID)` - Get balance
- `GetTransactions(walletID, limit, offset)` - Get history
- `Refund(transactionID)` - Refund

**Design Patterns:**
- **Repository Pattern**: Data access
- **Transaction Pattern**: Ensure atomicity
- **Strategy Pattern**: Different payment methods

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

type TransactionType string

const (
	CREDIT  TransactionType = "CREDIT"
	DEBIT   TransactionType = "DEBIT"
	REFUND  TransactionType = "REFUND"
	TRANSFER TransactionType = "TRANSFER"
)

type TransactionStatus string

const (
	PENDING TransactionStatus = "PENDING"
	SUCCESS TransactionStatus = "SUCCESS"
	FAILED  TransactionStatus = "FAILED"
	REVERSED TransactionStatus = "REVERSED"
)

type PaymentMethodType string

const (
	CARD        PaymentMethodType = "CARD"
	UPI         PaymentMethodType = "UPI"
	NET_BANKING PaymentMethodType = "NET_BANKING"
)

type Wallet struct {
	ID        string
	UserID    string
	Balance   float64
	Currency  string
	CreatedAt time.Time
}

type Transaction struct {
	ID          string
	WalletID    string
	Type        TransactionType
	Amount      float64
	Status      TransactionStatus
	Description string
	CreatedAt   time.Time
	ReferenceID string
	ToWalletID  string // For transfers
}

type PaymentMethod struct {
	ID        string
	UserID    string
	Type      PaymentMethodType
	Details   string // Encrypted
	IsActive  bool
}

type WalletService struct {
	walletRepo      WalletRepository
	transactionRepo TransactionRepository
	paymentMethodRepo PaymentMethodRepository
	
	// Locks per wallet for concurrent access
	walletLocks    map[string]*sync.Mutex
	locksMutex     sync.Mutex
}

func NewWalletService(
	walletRepo WalletRepository,
	transactionRepo TransactionRepository,
	paymentMethodRepo PaymentMethodRepository,
) *WalletService {
	return &WalletService{
		walletRepo:      walletRepo,
		transactionRepo: transactionRepo,
		paymentMethodRepo: paymentMethodRepo,
		walletLocks:     make(map[string]*sync.Mutex),
	}
}

func (s *WalletService) getWalletLock(walletID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.walletLocks[walletID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.walletLocks[walletID] = lock
	return lock
}

// GetOrCreateWallet gets or creates wallet for user
func (s *WalletService) GetOrCreateWallet(userID string) (*Wallet, error) {
	wallet := s.walletRepo.GetByUserID(userID)
	
	if wallet == nil {
		wallet = &Wallet{
			ID:        generateID(),
			UserID:    userID,
			Balance:   0,
			Currency:  "USD",
			CreatedAt: time.Now(),
		}
		
		if err := s.walletRepo.Create(wallet); err != nil {
			return nil, err
		}
	}
	
	return wallet, nil
}

// AddMoney adds money to wallet
func (s *WalletService) AddMoney(
	walletID string,
	amount float64,
	paymentMethodID string,
) (*Transaction, error) {
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}
	
	lock := s.getWalletLock(walletID)
	lock.Lock()
	defer lock.Unlock()
	
	wallet, err := s.walletRepo.GetByID(walletID)
	if err != nil {
		return nil, err
	}
	
	// Process payment (simplified - in production, integrate with payment gateway)
	paymentSuccess := s.processPayment(paymentMethodID, amount)
	if !paymentSuccess {
		return nil, errors.New("payment failed")
	}
	
	// Create credit transaction
	transaction := &Transaction{
		ID:          generateID(),
		WalletID:    walletID,
		Type:        CREDIT,
		Amount:      amount,
		Status:      SUCCESS,
		Description: "Add money to wallet",
		CreatedAt:   time.Now(),
		ReferenceID: generateID(),
	}
	
	if err := s.transactionRepo.Create(transaction); err != nil {
		return nil, err
	}
	
	// Update wallet balance
	wallet.Balance += amount
	if err := s.walletRepo.Update(wallet); err != nil {
		// Rollback transaction
		transaction.Status = REVERSED
		s.transactionRepo.Update(transaction)
		return nil, errors.New("failed to update wallet")
	}
	
	return transaction, nil
}

// MakePayment makes a payment from wallet
func (s *WalletService) MakePayment(
	walletID string,
	amount float64,
	merchantID string,
) (*Transaction, error) {
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}
	
	lock := s.getWalletLock(walletID)
	lock.Lock()
	defer lock.Unlock()
	
	wallet, err := s.walletRepo.GetByID(walletID)
	if err != nil {
		return nil, err
	}
	
	// Check balance
	if wallet.Balance < amount {
		return nil, errors.New("insufficient balance")
	}
	
	// Create debit transaction
	transaction := &Transaction{
		ID:          generateID(),
		WalletID:    walletID,
		Type:        DEBIT,
		Amount:      amount,
		Status:      PENDING,
		Description: fmt.Sprintf("Payment to merchant %s", merchantID),
		CreatedAt:   time.Now(),
		ReferenceID: generateID(),
	}
	
	if err := s.transactionRepo.Create(transaction); err != nil {
		return nil, err
	}
	
	// Update wallet balance
	wallet.Balance -= amount
	if err := s.walletRepo.Update(wallet); err != nil {
		transaction.Status = FAILED
		s.transactionRepo.Update(transaction)
		return nil, errors.New("failed to update wallet")
	}
	
	// Process payment to merchant (simplified)
	paymentSuccess := s.processMerchantPayment(merchantID, amount)
	if paymentSuccess {
		transaction.Status = SUCCESS
	} else {
		// Rollback
		wallet.Balance += amount
		s.walletRepo.Update(wallet)
		transaction.Status = FAILED
	}
	
	s.transactionRepo.Update(transaction)
	
	return transaction, nil
}

// Transfer transfers money between wallets
func (s *WalletService) Transfer(
	fromWalletID, toWalletID string,
	amount float64,
) (*Transaction, error) {
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}
	
	if fromWalletID == toWalletID {
		return nil, errors.New("cannot transfer to same wallet")
	}
	
	// Acquire locks in consistent order to prevent deadlock
	lock1 := s.getWalletLock(fromWalletID)
	lock2 := s.getWalletLock(toWalletID)
	
	if fromWalletID < toWalletID {
		lock1.Lock()
		lock2.Lock()
	} else {
		lock2.Lock()
		lock1.Lock()
	}
	defer lock1.Unlock()
	defer lock2.Unlock()
	
	fromWallet, err := s.walletRepo.GetByID(fromWalletID)
	if err != nil {
		return nil, err
	}
	
	toWallet, err := s.walletRepo.GetByID(toWalletID)
	if err != nil {
		return nil, err
	}
	
	// Check balance
	if fromWallet.Balance < amount {
		return nil, errors.New("insufficient balance")
	}
	
	// Create transfer transaction
	transaction := &Transaction{
		ID:          generateID(),
		WalletID:    fromWalletID,
		Type:        TRANSFER,
		Amount:      amount,
		Status:      PENDING,
		Description: fmt.Sprintf("Transfer to wallet %s", toWalletID),
		CreatedAt:   time.Now(),
		ReferenceID: generateID(),
		ToWalletID:  toWalletID,
	}
	
	if err := s.transactionRepo.Create(transaction); err != nil {
		return nil, err
	}
	
	// Update balances atomically
	fromWallet.Balance -= amount
	toWallet.Balance += amount
	
	if err := s.walletRepo.Update(fromWallet); err != nil {
		transaction.Status = FAILED
		s.transactionRepo.Update(transaction)
		return nil, err
	}
	
	if err := s.walletRepo.Update(toWallet); err != nil {
		// Rollback
		fromWallet.Balance += amount
		s.walletRepo.Update(fromWallet)
		transaction.Status = FAILED
		s.transactionRepo.Update(transaction)
		return nil, err
	}
	
	transaction.Status = SUCCESS
	s.transactionRepo.Update(transaction)
	
	return transaction, nil
}

// GetBalance returns wallet balance
func (s *WalletService) GetBalance(walletID string) (float64, error) {
	wallet, err := s.walletRepo.GetByID(walletID)
	if err != nil {
		return 0, err
	}
	
	return wallet.Balance, nil
}

// GetTransactions returns transaction history
func (s *WalletService) GetTransactions(walletID string, limit, offset int) ([]*Transaction, error) {
	return s.transactionRepo.GetByWalletID(walletID, limit, offset), nil
}

// Refund refunds a transaction
func (s *WalletService) Refund(transactionID string) (*Transaction, error) {
	originalTransaction, err := s.transactionRepo.GetByID(transactionID)
	if err != nil {
		return nil, err
	}
	
	if originalTransaction.Type != DEBIT {
		return nil, errors.New("can only refund debit transactions")
	}
	
	if originalTransaction.Status != SUCCESS {
		return nil, errors.New("can only refund successful transactions")
	}
	
	lock := s.getWalletLock(originalTransaction.WalletID)
	lock.Lock()
	defer lock.Unlock()
	
	// Create refund transaction
	refundTransaction := &Transaction{
		ID:          generateID(),
		WalletID:    originalTransaction.WalletID,
		Type:        REFUND,
		Amount:      originalTransaction.Amount,
		Status:      PENDING,
		Description: fmt.Sprintf("Refund for transaction %s", transactionID),
		CreatedAt:   time.Now(),
		ReferenceID: transactionID,
	}
	
	if err := s.transactionRepo.Create(refundTransaction); err != nil {
		return nil, err
	}
	
	// Update wallet balance
	wallet, _ := s.walletRepo.GetByID(originalTransaction.WalletID)
	wallet.Balance += originalTransaction.Amount
	
	if err := s.walletRepo.Update(wallet); err != nil {
		refundTransaction.Status = FAILED
		s.transactionRepo.Update(refundTransaction)
		return nil, err
	}
	
	refundTransaction.Status = SUCCESS
	s.transactionRepo.Update(refundTransaction)
	
	return refundTransaction, nil
}

// Helper methods
func (s *WalletService) processPayment(paymentMethodID string, amount float64) bool {
	// In production, integrate with payment gateway
	return true
}

func (s *WalletService) processMerchantPayment(merchantID string, amount float64) bool {
	// In production, process payment to merchant
	return true
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type WalletRepository interface {
	Create(wallet *Wallet) error
	GetByID(id string) (*Wallet, error)
	GetByUserID(userID string) *Wallet
	Update(wallet *Wallet) error
}

type TransactionRepository interface {
	Create(transaction *Transaction) error
	GetByID(id string) (*Transaction, error)
	GetByWalletID(walletID string, limit, offset int) []*Transaction
	Update(transaction *Transaction) error
}

type PaymentMethodRepository interface {
	Create(method *PaymentMethod) error
	GetByID(id string) (*PaymentMethod, error)
	GetByUserID(userID string) []*PaymentMethod
}
```

---

## 🎯 Interview Presentation Tips

1. **Atomicity**: "I use locks and transactions to ensure atomic operations"
2. **Deadlock Prevention**: "I acquire locks in consistent order for transfers"
3. **Balance Validation**: "I check balance before every debit operation"
4. **Rollback**: "I implement rollback for failed operations"

---

## 💡 Key Design Decisions

- **Per-Wallet Locking**: Prevent concurrent balance modifications
- **Transaction Logging**: Maintain audit trail
- **Atomic Operations**: Ensure balance updates are atomic
- **Refund Support**: Allow refunding successful transactions
