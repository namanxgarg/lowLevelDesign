# ✈️ Travel Itinerary & Trip Planning App - LLD Interview Solution

## 📋 Problem Statement

Design a travel itinerary planner where users can:
- Create trips
- Add activities/flights/hotels
- Share itineraries
- Get recommendations
- Track expenses

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Trip components? (Flights, hotels, activities)
2. Sharing mechanism?
3. Expense tracking?
4. Recommendations source?
5. Multi-user trips?

**Functional Requirements:**
- Create trip
- Add activity/flight/hotel
- Share itinerary
- Track expenses
- Get recommendations

**Non-Functional:**
- Handle complex itineraries
- Real-time collaboration

---

### Step 2: Entity Design

**Entities:**

1. **Trip**
   - ID, UserID, Title, StartDate, EndDate, Destination, CreatedAt

2. **Activity**
   - ID, TripID, Type, Title, Description, DateTime, Location, Cost

3. **Expense**
   - ID, TripID, Category, Amount, Description, Date

**Enums:**
- ActivityType: FLIGHT, HOTEL, RESTAURANT, ATTRACTION, TRANSPORT
- ExpenseCategory: ACCOMMODATION, FOOD, TRANSPORT, ACTIVITY, OTHER

---

### Step 3: Service & Pattern Design

**Main Service: TripService**

**Key Methods:**
- `CreateTrip(userID, title, startDate, endDate, destination)` - Create
- `AddActivity(tripID, activityType, title, dateTime, cost)` - Add activity
- `AddExpense(tripID, category, amount, description)` - Add expense
- `GetItinerary(tripID)` - Get itinerary
- `ShareTrip(tripID, userID, sharedWithUserID)` - Share
- `GetRecommendations(destination)` - Get recommendations

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sort"
	"sync"
	"time"
)

type ActivityType string

const (
	FLIGHT     ActivityType = "FLIGHT"
	HOTEL      ActivityType = "HOTEL"
	RESTAURANT ActivityType = "RESTAURANT"
	ATTRACTION ActivityType = "ATTRACTION"
	TRANSPORT  ActivityType = "TRANSPORT"
)

type ExpenseCategory string

const (
	ACCOMMODATION ExpenseCategory = "ACCOMMODATION"
	FOOD          ExpenseCategory = "FOOD"
	TRANSPORT     ExpenseCategory = "TRANSPORT"
	ACTIVITY      ExpenseCategory = "ACTIVITY"
	OTHER         ExpenseCategory = "OTHER"
)

type Trip struct {
	ID          string
	UserID      string
	Title       string
	StartDate   time.Time
	EndDate     time.Time
	Destination string
	CreatedAt   time.Time
}

type Activity struct {
	ID          string
	TripID      string
	Type        ActivityType
	Title       string
	Description string
	DateTime    time.Time
	Location    string
	Cost        float64
}

type Expense struct {
	ID          string
	TripID      string
	Category    ExpenseCategory
	Amount      float64
	Description string
	Date        time.Time
}

type TripService struct {
	tripRepo     TripRepository
	activityRepo ActivityRepository
	expenseRepo  ExpenseRepository
	
	mu sync.Mutex
}

func NewTripService(
	tripRepo TripRepository,
	activityRepo ActivityRepository,
	expenseRepo ExpenseRepository,
) *TripService {
	return &TripService{
		tripRepo:     tripRepo,
		activityRepo: activityRepo,
		expenseRepo:  expenseRepo,
	}
}

// CreateTrip creates a new trip
func (s *TripService) CreateTrip(
	userID, title string,
	startDate, endDate time.Time,
	destination string,
) (*Trip, error) {
	if startDate.After(endDate) {
		return nil, errors.New("start date must be before end date")
	}
	
	trip := &Trip{
		ID:          generateID(),
		UserID:      userID,
		Title:       title,
		StartDate:   startDate,
		EndDate:     endDate,
		Destination: destination,
		CreatedAt:   time.Now(),
	}
	
	return trip, s.tripRepo.Create(trip)
}

// AddActivity adds an activity to trip
func (s *TripService) AddActivity(
	tripID string,
	activityType ActivityType,
	title, description, location string,
	dateTime time.Time,
	cost float64,
) (*Activity, error) {
	trip, err := s.tripRepo.GetByID(tripID)
	if err != nil {
		return nil, err
	}
	
	// Validate date is within trip dates
	if dateTime.Before(trip.StartDate) || dateTime.After(trip.EndDate) {
		return nil, errors.New("activity date must be within trip dates")
	}
	
	activity := &Activity{
		ID:          generateID(),
		TripID:      tripID,
		Type:        activityType,
		Title:       title,
		Description: description,
		DateTime:    dateTime,
		Location:    location,
		Cost:        cost,
	}
	
	return activity, s.activityRepo.Create(activity)
}

// AddExpense adds an expense to trip
func (s *TripService) AddExpense(
	tripID string,
	category ExpenseCategory,
	amount float64,
	description string,
) (*Expense, error) {
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}
	
	expense := &Expense{
		ID:          generateID(),
		TripID:      tripID,
		Category:    category,
		Amount:      amount,
		Description: description,
		Date:        time.Now(),
	}
	
	return expense, s.expenseRepo.Create(expense)
}

// GetItinerary returns trip itinerary with activities sorted by date
func (s *TripService) GetItinerary(tripID string) (*Trip, []*Activity, []*Expense, error) {
	trip, err := s.tripRepo.GetByID(tripID)
	if err != nil {
		return nil, nil, nil, err
	}
	
	activities := s.activityRepo.GetByTripID(tripID)
	sort.Slice(activities, func(i, j int) bool {
		return activities[i].DateTime.Before(activities[j].DateTime)
	})
	
	expenses := s.expenseRepo.GetByTripID(tripID)
	
	return trip, activities, expenses, nil
}

// GetTotalExpenses returns total expenses for a trip
func (s *TripService) GetTotalExpenses(tripID string) (float64, error) {
	expenses := s.expenseRepo.GetByTripID(tripID)
	
	total := 0.0
	for _, expense := range expenses {
		total += expense.Amount
	}
	
	return total, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type TripRepository interface {
	Create(trip *Trip) error
	GetByID(id string) (*Trip, error)
	GetByUserID(userID string) []*Trip
}

type ActivityRepository interface {
	Create(activity *Activity) error
	GetByTripID(tripID string) []*Activity
	Update(activity *Activity) error
}

type ExpenseRepository interface {
	Create(expense *Expense) error
	GetByTripID(tripID string) []*Expense
}
```

---

## 🎯 Interview Presentation Tips

1. **Date Validation**: "I validate activity dates are within trip dates"
2. **Itinerary Ordering**: "I sort activities by date/time"
3. **Expense Tracking**: "I track expenses by category"
4. **Trip Structure**: "Trip contains activities and expenses"

---

## 💡 Key Design Decisions

- **Date Validation**: Ensure activities within trip dates
- **Chronological Ordering**: Sort activities by date/time
- **Expense Categories**: Organize expenses by category
- **Trip Components**: Separate activities and expenses
