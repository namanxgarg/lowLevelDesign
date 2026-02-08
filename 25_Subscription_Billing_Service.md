# 💳 Subscription Management & Billing Service - LLD Interview Solution

## 📋 Problem Statement

Design a subscription and billing system where:
- Users can subscribe to plans
- Auto-renew subscriptions
- Handle payment failures
- Prorate billing
- Cancel subscriptions

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Subscription plans? (Monthly, yearly)
2. Proration on upgrades/downgrades?
3. Grace period for failed payments?
4. Trial periods?
5. Billing cycles?

**Functional Requirements:**
- Subscribe to plan
- Renew subscription
- Cancel subscription
- Upgrade/downgrade plan
- Handle payment failure
- Generate invoice

**Non-Functional:**
- Reliable billing
- Handle payment retries
- Accurate proration

---

### Step 2: Entity Design

**Entities:**

1. **SubscriptionPlan**
   - ID, Name, Price, BillingCycle, Features

2. **Subscription**
   - ID, UserID, PlanID, Status, StartDate, EndDate, NextBillingDate, AutoRenew

3. **Invoice**
   - ID, SubscriptionID, Amount, Status, DueDate, PaidDate

4. **Payment**
   - ID, InvoiceID, Amount, Status, PaymentMethod, ProcessedAt

**Enums:**
- SubscriptionStatus: ACTIVE, CANCELLED, EXPIRED, PAST_DUE
- BillingCycle: MONTHLY, YEARLY
- InvoiceStatus: PENDING, PAID, FAILED
- PaymentStatus: SUCCESS, FAILED, PENDING

---

### Step 3: Service & Pattern Design

**Main Service: SubscriptionService**

**Key Methods:**
- `Subscribe(userID, planID)` - Subscribe
- `RenewSubscription(subscriptionID)` - Renew
- `CancelSubscription(subscriptionID)` - Cancel
- `UpgradePlan(subscriptionID, newPlanID)` - Upgrade
- `ProcessBilling()` - Process billing (background job)
- `HandlePaymentFailure(invoiceID)` - Handle failure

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

type SubscriptionStatus string

const (
	ACTIVE   SubscriptionStatus = "ACTIVE"
	CANCELLED SubscriptionStatus = "CANCELLED"
	EXPIRED  SubscriptionStatus = "EXPIRED"
	PAST_DUE SubscriptionStatus = "PAST_DUE"
)

type BillingCycle string

const (
	MONTHLY BillingCycle = "MONTHLY"
	YEARLY  BillingCycle = "YEARLY"
)

type InvoiceStatus string

const (
	PENDING InvoiceStatus = "PENDING"
	PAID     InvoiceStatus = "PAID"
	FAILED   InvoiceStatus = "FAILED"
)

type SubscriptionPlan struct {
	ID          string
	Name        string
	Price       float64
	BillingCycle BillingCycle
	Features    []string
}

type Subscription struct {
	ID            string
	UserID        string
	PlanID        string
	Status        SubscriptionStatus
	StartDate     time.Time
	EndDate       time.Time
	NextBillingDate time.Time
	AutoRenew     bool
}

type Invoice struct {
	ID            string
	SubscriptionID string
	Amount        float64
	Status        InvoiceStatus
	DueDate       time.Time
	PaidDate      *time.Time
	CreatedAt     time.Time
}

type Payment struct {
	ID            string
	InvoiceID     string
	Amount        float64
	Status        string
	PaymentMethod string
	ProcessedAt   time.Time
}

type SubscriptionService struct {
	subscriptionRepo SubscriptionRepository
	planRepo         PlanRepository
	invoiceRepo      InvoiceRepository
	paymentRepo      PaymentRepository
	
	mu sync.Mutex
}

func NewSubscriptionService(
	subscriptionRepo SubscriptionRepository,
	planRepo PlanRepository,
	invoiceRepo InvoiceRepository,
	paymentRepo PaymentRepository,
) *SubscriptionService {
	return &SubscriptionService{
		subscriptionRepo: subscriptionRepo,
		planRepo:         planRepo,
		invoiceRepo:      invoiceRepo,
		paymentRepo:      paymentRepo,
	}
}

// Subscribe creates a new subscription
func (s *SubscriptionService) Subscribe(userID, planID string) (*Subscription, error) {
	plan, err := s.planRepo.GetByID(planID)
	if err != nil {
		return nil, err
	}
	
	// Check if user has active subscription
	existing := s.subscriptionRepo.GetActiveByUserID(userID)
	if existing != nil {
		return nil, errors.New("user already has active subscription")
	}
	
	now := time.Now()
	var endDate, nextBillingDate time.Time
	
	if plan.BillingCycle == MONTHLY {
		endDate = now.AddDate(0, 1, 0)
		nextBillingDate = endDate
	} else {
		endDate = now.AddDate(1, 0, 0)
		nextBillingDate = endDate
	}
	
	subscription := &Subscription{
		ID:            generateID(),
		UserID:        userID,
		PlanID:        planID,
		Status:        ACTIVE,
		StartDate:     now,
		EndDate:       endDate,
		NextBillingDate: nextBillingDate,
		AutoRenew:     true,
	}
	
	if err := s.subscriptionRepo.Create(subscription); err != nil {
		return nil, err
	}
	
	// Create initial invoice
	invoice := &Invoice{
		ID:            generateID(),
		SubscriptionID: subscription.ID,
		Amount:        plan.Price,
		Status:        PENDING,
		DueDate:       now,
		CreatedAt:     now,
	}
	
	if err := s.invoiceRepo.Create(invoice); err != nil {
		return nil, err
	}
	
	// Process payment
	if err := s.processPayment(invoice); err != nil {
		return nil, err
	}
	
	return subscription, nil
}

// RenewSubscription renews a subscription
func (s *SubscriptionService) RenewSubscription(subscriptionID string) error {
	subscription, err := s.subscriptionRepo.GetByID(subscriptionID)
	if err != nil {
		return err
	}
	
	if subscription.Status != ACTIVE {
		return errors.New("subscription is not active")
	}
	
	plan, _ := s.planRepo.GetByID(subscription.PlanID)
	
	// Create invoice
	invoice := &Invoice{
		ID:            generateID(),
		SubscriptionID: subscriptionID,
		Amount:        plan.Price,
		Status:        PENDING,
		DueDate:       subscription.NextBillingDate,
		CreatedAt:     time.Now(),
	}
	
	if err := s.invoiceRepo.Create(invoice); err != nil {
		return err
	}
	
	// Process payment
	if err := s.processPayment(invoice); err != nil {
		// Handle payment failure
		s.handlePaymentFailure(invoice.ID)
		return err
	}
	
	// Update subscription dates
	if plan.BillingCycle == MONTHLY {
		subscription.EndDate = subscription.EndDate.AddDate(0, 1, 0)
		subscription.NextBillingDate = subscription.EndDate
	} else {
		subscription.EndDate = subscription.EndDate.AddDate(1, 0, 0)
		subscription.NextBillingDate = subscription.EndDate
	}
	
	return s.subscriptionRepo.Update(subscription)
}

// CancelSubscription cancels a subscription
func (s *SubscriptionService) CancelSubscription(subscriptionID string) error {
	subscription, err := s.subscriptionRepo.GetByID(subscriptionID)
	if err != nil {
		return err
	}
	
	subscription.Status = CANCELLED
	subscription.AutoRenew = false
	
	return s.subscriptionRepo.Update(subscription)
}

// UpgradePlan upgrades subscription to new plan
func (s *SubscriptionService) UpgradePlan(subscriptionID, newPlanID string) error {
	subscription, err := s.subscriptionRepo.GetByID(subscriptionID)
	if err != nil {
		return err
	}
	
	oldPlan, _ := s.planRepo.GetByID(subscription.PlanID)
	newPlan, err := s.planRepo.GetByID(newPlanID)
	if err != nil {
		return err
	}
	
	// Calculate prorated amount
	remainingDays := int(subscription.EndDate.Sub(time.Now()).Hours() / 24)
	totalDays := int(subscription.EndDate.Sub(subscription.StartDate).Hours() / 24)
	
	oldPlanProrated := (oldPlan.Price / float64(totalDays)) * float64(remainingDays)
	newPlanProrated := (newPlan.Price / float64(totalDays)) * float64(remainingDays)
	
	upgradeAmount := newPlanProrated - oldPlanProrated
	
	// Create invoice for difference
	invoice := &Invoice{
		ID:            generateID(),
		SubscriptionID: subscriptionID,
		Amount:        upgradeAmount,
		Status:        PENDING,
		DueDate:       time.Now(),
		CreatedAt:     time.Now(),
	}
	
	if err := s.invoiceRepo.Create(invoice); err != nil {
		return err
	}
	
	// Process payment
	if err := s.processPayment(invoice); err != nil {
		return err
	}
	
	// Update subscription
	subscription.PlanID = newPlanID
	return s.subscriptionRepo.Update(subscription)
}

// processPayment processes payment for invoice
func (s *SubscriptionService) processPayment(invoice *Invoice) error {
	// In production, integrate with payment gateway
	payment := &Payment{
		ID:            generateID(),
		InvoiceID:     invoice.ID,
		Amount:        invoice.Amount,
		Status:        "SUCCESS",
		PaymentMethod: "CARD",
		ProcessedAt:   time.Now(),
	}
	
	if err := s.paymentRepo.Create(payment); err != nil {
		return err
	}
	
	now := time.Now()
	invoice.Status = PAID
	invoice.PaidDate = &now
	
	return s.invoiceRepo.Update(invoice)
}

// handlePaymentFailure handles payment failure
func (s *SubscriptionService) handlePaymentFailure(invoiceID string) {
	invoice, _ := s.invoiceRepo.GetByID(invoiceID)
	if invoice == nil {
		return
	}
	
	invoice.Status = FAILED
	s.invoiceRepo.Update(invoice)
	
	subscription, _ := s.subscriptionRepo.GetByID(invoice.SubscriptionID)
	if subscription != nil {
		subscription.Status = PAST_DUE
		s.subscriptionRepo.Update(subscription)
		
		// Schedule retry (in production, use job queue)
		go func() {
			time.Sleep(3 * 24 * time.Hour) // Retry after 3 days
			s.RenewSubscription(subscription.ID)
		}()
	}
}

// ProcessBilling processes all due invoices (background job)
func (s *SubscriptionService) ProcessBilling() error {
	dueInvoices := s.invoiceRepo.GetDueInvoices()
	
	for _, invoice := range dueInvoices {
		subscription, _ := s.subscriptionRepo.GetByID(invoice.SubscriptionID)
		if subscription != nil && subscription.AutoRenew {
			s.RenewSubscription(subscription.ID)
		}
	}
	
	return nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type SubscriptionRepository interface {
	Create(subscription *Subscription) error
	GetByID(id string) (*Subscription, error)
	GetActiveByUserID(userID string) *Subscription
	Update(subscription *Subscription) error
}

type PlanRepository interface {
	GetByID(id string) (*SubscriptionPlan, error)
	GetAll() []*SubscriptionPlan
}

type InvoiceRepository interface {
	Create(invoice *Invoice) error
	GetByID(id string) (*Invoice, error)
	GetDueInvoices() []*Invoice
	Update(invoice *Invoice) error
}

type PaymentRepository interface {
	Create(payment *Payment) error
	GetByInvoiceID(invoiceID string) []*Payment
}
```

---

## 🎯 Interview Presentation Tips

1. **Auto-Renewal**: "I process billing automatically on due date"
2. **Proration**: "I calculate prorated amounts for upgrades/downgrades"
3. **Payment Failure**: "I handle failures with retry mechanism"
4. **Billing Cycles**: "I support monthly and yearly cycles"

---

## 💡 Key Design Decisions

- **Auto-Renewal**: Automatic subscription renewal
- **Proration**: Calculate prorated amounts for plan changes
- **Payment Retry**: Retry failed payments after grace period
- **Status Management**: Track subscription and invoice status
