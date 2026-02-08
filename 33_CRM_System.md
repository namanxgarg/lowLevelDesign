# 👥 Customer Relationship Management (CRM) System - LLD Interview Solution

## 📋 Problem Statement

Design a CRM system where:
- Track customers and contacts
- Manage deals/opportunities
- Track interactions
- Generate reports
- Manage tasks

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Deal pipeline stages?
2. Interaction types? (Call, email, meeting)
3. Reporting requirements?
4. Task management?
5. Contact organization?

**Functional Requirements:**
- Create customer/contact
- Create deal
- Update deal stage
- Log interaction
- Create task
- Generate reports

**Non-Functional:**
- Fast search
- Data analytics

---

### Step 2: Entity Design

**Entities:**

1. **Customer**
   - ID, Name, Company, Email, Phone, Industry, CreatedAt

2. **Contact**
   - ID, CustomerID, Name, Email, Phone, Role

3. **Deal**
   - ID, CustomerID, Title, Amount, Stage, ExpectedCloseDate, CreatedAt

4. **Interaction**
   - ID, CustomerID, Type, Description, Date, UserID

5. **Task**
   - ID, CustomerID, Title, Description, DueDate, Status, AssignedTo

**Enums:**
- DealStage: LEAD, QUALIFIED, PROPOSAL, NEGOTIATION, CLOSED_WON, CLOSED_LOST
- InteractionType: CALL, EMAIL, MEETING, NOTE
- TaskStatus: PENDING, IN_PROGRESS, COMPLETED

---

### Step 3: Service & Pattern Design

**Main Service: CRMService**

**Key Methods:**
- `CreateCustomer(name, company, email)` - Create customer
- `CreateDeal(customerID, title, amount)` - Create deal
- `UpdateDealStage(dealID, stage)` - Update stage
- `LogInteraction(customerID, type, description)` - Log interaction
- `CreateTask(customerID, title, dueDate)` - Create task
- `GetPipelineReport()` - Get pipeline report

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

type DealStage string

const (
	LEAD          DealStage = "LEAD"
	QUALIFIED     DealStage = "QUALIFIED"
	PROPOSAL      DealStage = "PROPOSAL"
	NEGOTIATION   DealStage = "NEGOTIATION"
	CLOSED_WON    DealStage = "CLOSED_WON"
	CLOSED_LOST   DealStage = "CLOSED_LOST"
)

type InteractionType string

const (
	CALL    InteractionType = "CALL"
	EMAIL   InteractionType = "EMAIL"
	MEETING InteractionType = "MEETING"
	NOTE    InteractionType = "NOTE"
)

type TaskStatus string

const (
	PENDING     TaskStatus = "PENDING"
	IN_PROGRESS TaskStatus = "IN_PROGRESS"
	COMPLETED   TaskStatus = "COMPLETED"
)

type Customer struct {
	ID        string
	Name      string
	Company   string
	Email     string
	Phone     string
	Industry  string
	CreatedAt time.Time
}

type Contact struct {
	ID         string
	CustomerID string
	Name       string
	Email      string
	Phone      string
	Role       string
}

type Deal struct {
	ID               string
	CustomerID       string
	Title            string
	Amount           float64
	Stage            DealStage
	ExpectedCloseDate time.Time
	CreatedAt        time.Time
}

type Interaction struct {
	ID          string
	CustomerID  string
	Type        InteractionType
	Description string
	Date        time.Time
	UserID      string
}

type Task struct {
	ID          string
	CustomerID  string
	Title       string
	Description string
	DueDate     time.Time
	Status      TaskStatus
	AssignedTo  string
}

type CRMService struct {
	customerRepo    CustomerRepository
	contactRepo     ContactRepository
	dealRepo        DealRepository
	interactionRepo InteractionRepository
	taskRepo        TaskRepository
	
	mu sync.Mutex
}

func NewCRMService(
	customerRepo CustomerRepository,
	contactRepo ContactRepository,
	dealRepo DealRepository,
	interactionRepo InteractionRepository,
	taskRepo TaskRepository,
) *CRMService {
	return &CRMService{
		customerRepo:    customerRepo,
		contactRepo:     contactRepo,
		dealRepo:        dealRepo,
		interactionRepo: interactionRepo,
		taskRepo:        taskRepo,
	}
}

// CreateCustomer creates a new customer
func (s *CRMService) CreateCustomer(
	name, company, email, phone, industry string,
) (*Customer, error) {
	customer := &Customer{
		ID:        generateID(),
		Name:      name,
		Company:   company,
		Email:     email,
		Phone:     phone,
		Industry:  industry,
		CreatedAt: time.Now(),
	}
	
	return customer, s.customerRepo.Create(customer)
}

// CreateDeal creates a new deal
func (s *CRMService) CreateDeal(
	customerID, title string,
	amount float64,
) (*Deal, error) {
	deal := &Deal{
		ID:          generateID(),
		CustomerID:  customerID,
		Title:       title,
		Amount:      amount,
		Stage:       LEAD,
		CreatedAt:   time.Now(),
	}
	
	return deal, s.dealRepo.Create(deal)
}

// UpdateDealStage updates deal stage
func (s *CRMService) UpdateDealStage(dealID string, stage DealStage) error {
	deal, err := s.dealRepo.GetByID(dealID)
	if err != nil {
		return err
	}
	
	deal.Stage = stage
	return s.dealRepo.Update(deal)
}

// LogInteraction logs a customer interaction
func (s *CRMService) LogInteraction(
	customerID string,
	interactionType InteractionType,
	description string,
	userID string,
) (*Interaction, error) {
	interaction := &Interaction{
		ID:          generateID(),
		CustomerID:  customerID,
		Type:        interactionType,
		Description: description,
		Date:        time.Now(),
		UserID:      userID,
	}
	
	return interaction, s.interactionRepo.Create(interaction)
}

// CreateTask creates a task
func (s *CRMService) CreateTask(
	customerID, title, description string,
	dueDate time.Time,
	assignedTo string,
) (*Task, error) {
	task := &Task{
		ID:          generateID(),
		CustomerID:  customerID,
		Title:       title,
		Description: description,
		DueDate:     dueDate,
		Status:      PENDING,
		AssignedTo:  assignedTo,
	}
	
	return task, s.taskRepo.Create(task)
}

// GetPipelineReport returns deal pipeline report
func (s *CRMService) GetPipelineReport() (map[DealStage]float64, error) {
	deals := s.dealRepo.GetAll()
	
	pipeline := make(map[DealStage]float64)
	for _, deal := range deals {
		if deal.Stage != CLOSED_WON && deal.Stage != CLOSED_LOST {
			pipeline[deal.Stage] += deal.Amount
		}
	}
	
	return pipeline, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type CustomerRepository interface {
	Create(customer *Customer) error
	GetByID(id string) (*Customer, error)
	GetAll() []*Customer
}

type ContactRepository interface {
	Create(contact *Contact) error
	GetByCustomerID(customerID string) []*Contact
}

type DealRepository interface {
	Create(deal *Deal) error
	GetByID(id string) (*Deal, error)
	GetAll() []*Deal
	Update(deal *Deal) error
}

type InteractionRepository interface {
	Create(interaction *Interaction) error
	GetByCustomerID(customerID string) []*Interaction
}

type TaskRepository interface {
	Create(task *Task) error
	GetByCustomerID(customerID string) []*Task
	Update(task *Task) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Deal Pipeline**: "I track deals through stages from lead to closed"
2. **Interaction Logging**: "I log all customer interactions for history"
3. **Task Management**: "I track tasks with due dates and assignments"
4. **Reporting**: "I generate pipeline reports by stage"

---

## 💡 Key Design Decisions

- **Deal Stages**: Track deals through pipeline stages
- **Interaction History**: Maintain complete interaction log
- **Task Tracking**: Manage follow-up tasks
- **Pipeline Reporting**: Aggregate deals by stage
