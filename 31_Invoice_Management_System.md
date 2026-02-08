# 📄 Invoice Generation & Management System - LLD Interview Solution

## 📋 Problem Statement

Design an invoice management system where:
- Generate invoices
- Track payments
- Send invoices
- Handle recurring invoices
- Generate reports

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Invoice types? (One-time, recurring)
2. Payment methods?
3. Invoice numbering?
4. Tax calculation?
5. Multi-currency?

**Functional Requirements:**
- Generate invoice
- Send invoice
- Track payment
- Create recurring invoice
- Generate reports

**Non-Functional:**
- Accurate calculations
- Invoice numbering
- Payment tracking

---

### Step 2: Entity Design

**Entities:**

1. **Invoice**
   - ID, InvoiceNumber, CustomerID, IssueDate, DueDate, Status, TotalAmount, TaxAmount

2. **InvoiceItem**
   - ID, InvoiceID, Description, Quantity, UnitPrice, Amount

3. **Payment**
   - ID, InvoiceID, Amount, PaymentDate, PaymentMethod, Status

**Enums:**
- InvoiceStatus: DRAFT, SENT, PAID, OVERDUE, CANCELLED
- PaymentStatus: PENDING, COMPLETED, FAILED

---

### Step 3: Service & Pattern Design

**Main Service: InvoiceService**

**Key Methods:**
- `GenerateInvoice(customerID, items, taxRate)` - Generate
- `SendInvoice(invoiceID)` - Send
- `RecordPayment(invoiceID, amount, paymentMethod)` - Record payment
- `CreateRecurringInvoice(customerID, items, frequency)` - Recurring
- `GetInvoiceReport(startDate, endDate)` - Report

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

type InvoiceStatus string

const (
	DRAFT   InvoiceStatus = "DRAFT"
	SENT    InvoiceStatus = "SENT"
	PAID    InvoiceStatus = "PAID"
	OVERDUE InvoiceStatus = "OVERDUE"
	CANCELLED InvoiceStatus = "CANCELLED"
)

type PaymentStatus string

const (
	PENDING   PaymentStatus = "PENDING"
	COMPLETED PaymentStatus = "COMPLETED"
	FAILED    PaymentStatus = "FAILED"
)

type Invoice struct {
	ID            string
	InvoiceNumber string
	CustomerID    string
	IssueDate     time.Time
	DueDate       time.Time
	Status        InvoiceStatus
	SubTotal      float64
	TaxAmount     float64
	TotalAmount   float64
	CreatedAt     time.Time
}

type InvoiceItem struct {
	ID          string
	InvoiceID   string
	Description string
	Quantity    int
	UnitPrice   float64
	Amount      float64
}

type Payment struct {
	ID            string
	InvoiceID     string
	Amount        float64
	PaymentDate   time.Time
	PaymentMethod string
	Status        PaymentStatus
}

type InvoiceService struct {
	invoiceRepo InvoiceRepository
	itemRepo    InvoiceItemRepository
	paymentRepo PaymentRepository
	
	invoiceNumberCounter int
	mu                   sync.Mutex
}

func NewInvoiceService(
	invoiceRepo InvoiceRepository,
	itemRepo InvoiceItemRepository,
	paymentRepo PaymentRepository,
) *InvoiceService {
	return &InvoiceService{
		invoiceRepo:         invoiceRepo,
		itemRepo:            itemRepo,
		paymentRepo:         paymentRepo,
		invoiceNumberCounter: 1,
	}
}

// GenerateInvoice generates a new invoice
func (s *InvoiceService) GenerateInvoice(
	customerID string,
	items []*InvoiceItem,
	taxRate float64,
) (*Invoice, error) {
	if len(items) == 0 {
		return nil, errors.New("invoice must have at least one item")
	}
	
	s.mu.Lock()
	invoiceNumber := fmt.Sprintf("INV-%d", s.invoiceNumberCounter)
	s.invoiceNumberCounter++
	s.mu.Unlock()
	
	// Calculate subtotal
	subTotal := 0.0
	for _, item := range items {
		item.Amount = float64(item.Quantity) * item.UnitPrice
		subTotal += item.Amount
	}
	
	// Calculate tax
	taxAmount := subTotal * (taxRate / 100.0)
	totalAmount := subTotal + taxAmount
	
	now := time.Now()
	invoice := &Invoice{
		ID:            generateID(),
		InvoiceNumber: invoiceNumber,
		CustomerID:    customerID,
		IssueDate:     now,
		DueDate:       now.AddDate(0, 0, 30), // 30 days
		Status:        DRAFT,
		SubTotal:      subTotal,
		TaxAmount:     taxAmount,
		TotalAmount:   totalAmount,
		CreatedAt:     now,
	}
	
	if err := s.invoiceRepo.Create(invoice); err != nil {
		return nil, err
	}
	
	// Create items
	for _, item := range items {
		item.ID = generateID()
		item.InvoiceID = invoice.ID
		if err := s.itemRepo.Create(item); err != nil {
			return nil, err
		}
	}
	
	return invoice, nil
}

// SendInvoice sends invoice to customer
func (s *InvoiceService) SendInvoice(invoiceID string) error {
	invoice, err := s.invoiceRepo.GetByID(invoiceID)
	if err != nil {
		return err
	}
	
	if invoice.Status != DRAFT {
		return errors.New("can only send draft invoices")
	}
	
	invoice.Status = SENT
	
	// In production, send email
	// sendEmail(invoice)
	
	return s.invoiceRepo.Update(invoice)
}

// RecordPayment records a payment
func (s *InvoiceService) RecordPayment(
	invoiceID string,
	amount float64,
	paymentMethod string,
) (*Payment, error) {
	invoice, err := s.invoiceRepo.GetByID(invoiceID)
	if err != nil {
		return nil, err
	}
	
	if invoice.Status == PAID {
		return nil, errors.New("invoice already paid")
	}
	
	// Get existing payments
	payments := s.paymentRepo.GetByInvoiceID(invoiceID)
	paidAmount := 0.0
	for _, payment := range payments {
		if payment.Status == COMPLETED {
			paidAmount += payment.Amount
		}
	}
	
	if paidAmount+amount > invoice.TotalAmount {
		return nil, errors.New("payment amount exceeds invoice total")
	}
	
	payment := &Payment{
		ID:            generateID(),
		InvoiceID:     invoiceID,
		Amount:        amount,
		PaymentDate:   time.Now(),
		PaymentMethod: paymentMethod,
		Status:        COMPLETED,
	}
	
	if err := s.paymentRepo.Create(payment); err != nil {
		return nil, err
	}
	
	// Update invoice status
	if paidAmount+amount >= invoice.TotalAmount {
		invoice.Status = PAID
	} else {
		invoice.Status = SENT
	}
	
	return payment, s.invoiceRepo.Update(invoice)
}

// CheckOverdueInvoices checks and updates overdue invoices
func (s *InvoiceService) CheckOverdueInvoices() error {
	invoices := s.invoiceRepo.GetSentInvoices()
	now := time.Now()
	
	for _, invoice := range invoices {
		if invoice.DueDate.Before(now) && invoice.Status != PAID {
			invoice.Status = OVERDUE
			s.invoiceRepo.Update(invoice)
		}
	}
	
	return nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type InvoiceRepository interface {
	Create(invoice *Invoice) error
	GetByID(id string) (*Invoice, error)
	GetSentInvoices() []*Invoice
	Update(invoice *Invoice) error
}

type InvoiceItemRepository interface {
	Create(item *InvoiceItem) error
	GetByInvoiceID(invoiceID string) []*InvoiceItem
}

type PaymentRepository interface {
	Create(payment *Payment) error
	GetByInvoiceID(invoiceID string) []*Payment
}
```

---

## 🎯 Interview Presentation Tips

1. **Invoice Numbering**: "I use sequential numbering for unique invoice numbers"
2. **Tax Calculation**: "I calculate tax as percentage of subtotal"
3. **Payment Tracking**: "I track partial payments and update status"
4. **Overdue Detection**: "I check due dates and mark overdue invoices"

---

## 💡 Key Design Decisions

- **Sequential Numbering**: Unique invoice numbers
- **Item Calculation**: Calculate item amounts and totals
- **Payment Tracking**: Support partial payments
- **Status Management**: Track invoice lifecycle
