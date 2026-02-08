# ⚽ Sports Venue Booking System - LLD Interview Solution

## 📋 Problem Statement

Design a sports venue booking system where users can:
- Search sports venues (football, basketball, tennis courts)
- View available time slots
- Book a venue for a time slot
- Cancel bookings

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. What sports/venues are supported?
2. Can multiple users book same venue simultaneously? (Team sports)
3. What's the booking duration? (1 hour, 2 hours?)
4. Can users extend bookings?
5. Is there membership/pricing tiers?

**Functional Requirements:**
- Search venues by sport, location
- View available time slots
- Book venue for time slot
- Cancel booking
- Extend booking (if time available)
- View booking history

**Non-Functional:**
- Prevent double booking
- Handle concurrent bookings
- Fast availability check

---

### Step 2: Entity Design

**Entities:**

1. **Venue**
   - ID, Name, SportType, Location, Address, Capacity, PricePerHour, Amenities

2. **Booking**
   - ID, VenueID, UserID, StartTime, EndTime, Status, TotalAmount, BookingDate

3. **User**
   - ID, Name, Email, Phone, MembershipType

**Enums:**
- SportType: FOOTBALL, BASKETBALL, TENNIS, CRICKET, BADMINTON
- BookingStatus: CONFIRMED, CANCELLED, COMPLETED
- MembershipType: REGULAR, PREMIUM, VIP

---

### Step 3: Service & Pattern Design

**Main Service: VenueBookingService**

**Key Methods:**
- `SearchVenues(sportType, location)` - Search venues
- `GetAvailableSlots(venueID, date)` - Get available time slots
- `BookVenue(venueID, userID, startTime, endTime)` - Book venue
- `CancelBooking(bookingID)` - Cancel booking
- `ExtendBooking(bookingID, additionalTime)` - Extend booking
- `GetBookingHistory(userID)` - Get user bookings

**Design Patterns:**
- **Repository Pattern**: Data access
- **Strategy Pattern**: Pricing based on membership
- **Factory Pattern**: Different venue types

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

type SportType string

const (
	FOOTBALL   SportType = "FOOTBALL"
	BASKETBALL SportType = "BASKETBALL"
	TENNIS     SportType = "TENNIS"
	CRICKET    SportType = "CRICKET"
	BADMINTON  SportType = "BADMINTON"
)

type BookingStatus string

const (
	CONFIRMED BookingStatus = "CONFIRMED"
	CANCELLED BookingStatus = "CANCELLED"
	COMPLETED BookingStatus = "COMPLETED"
)

type MembershipType string

const (
	REGULAR MembershipType = "REGULAR"
	PREMIUM MembershipType = "PREMIUM"
	VIP     MembershipType = "VIP"
)

type Venue struct {
	ID          string
	Name        string
	SportType   SportType
	Location    string
	Address     string
	Capacity    int
	PricePerHour float64
	Amenities   []string
}

type Booking struct {
	ID          string
	VenueID     string
	UserID      string
	StartTime   time.Time
	EndTime     time.Time
	Status      BookingStatus
	TotalAmount float64
	BookingDate time.Time
}

type User struct {
	ID            string
	Name          string
	Email         string
	Phone         string
	MembershipType MembershipType
}

type VenueBookingService struct {
	venueRepo   VenueRepository
	bookingRepo BookingRepository
	userRepo    UserRepository
	
	// Lock per venue per date
	venueDateLocks map[string]*sync.Mutex
	locksMutex     sync.Mutex
	
	// Minimum and maximum booking duration
	minDuration time.Duration
	maxDuration time.Duration
}

func NewVenueBookingService(
	venueRepo VenueRepository,
	bookingRepo BookingRepository,
	userRepo UserRepository,
) *VenueBookingService {
	return &VenueBookingService{
		venueRepo:      venueRepo,
		bookingRepo:    bookingRepo,
		userRepo:       userRepo,
		venueDateLocks: make(map[string]*sync.Mutex),
		minDuration:    1 * time.Hour,
		maxDuration:    4 * time.Hour,
	}
}

func (s *VenueBookingService) getVenueDateLock(venueID string, date time.Time) *sync.Mutex {
	key := fmt.Sprintf("%s-%s", venueID, date.Format("2006-01-02"))
	
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.venueDateLocks[key]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.venueDateLocks[key] = lock
	return lock
}

// SearchVenues searches venues by sport type and location
func (s *VenueBookingService) SearchVenues(sportType SportType, location string) []*Venue {
	return s.venueRepo.SearchBySportAndLocation(sportType, location)
}

// GetAvailableSlots returns available time slots for a venue on a date
func (s *VenueBookingService) GetAvailableSlots(venueID string, date time.Time) ([]TimeSlot, error) {
	venue, err := s.venueRepo.GetVenueByID(venueID)
	if err != nil {
		return nil, err
	}
	
	// Get existing bookings for the date
	bookings := s.bookingRepo.GetBookingsByVenueAndDate(venueID, date)
	
	// Generate time slots (e.g., every hour from 6 AM to 10 PM)
	slots := s.generateTimeSlots(date)
	
	// Filter available slots
	availableSlots := []TimeSlot{}
	for _, slot := range slots {
		if s.isSlotAvailable(slot, bookings) {
			availableSlots = append(availableSlots, slot)
		}
	}
	
	return availableSlots, nil
}

type TimeSlot struct {
	StartTime time.Time
	EndTime   time.Time
}

func (s *VenueBookingService) generateTimeSlots(date time.Time) []TimeSlot {
	slots := []TimeSlot{}
	
	// Venue operating hours: 6 AM to 10 PM
	start := time.Date(date.Year(), date.Month(), date.Day(), 6, 0, 0, 0, date.Location())
	end := time.Date(date.Year(), date.Month(), date.Day(), 22, 0, 0, 0, date.Location())
	
	current := start
	for current.Add(s.minDuration).Before(end) || current.Add(s.minDuration).Equal(end) {
		slots = append(slots, TimeSlot{
			StartTime: current,
			EndTime:   current.Add(s.minDuration),
		})
		current = current.Add(s.minDuration)
	}
	
	return slots
}

func (s *VenueBookingService) isSlotAvailable(slot TimeSlot, bookings []*Booking) bool {
	for _, booking := range bookings {
		if booking.Status == CONFIRMED {
			// Check for overlap
			if (slot.StartTime.Before(booking.EndTime) && slot.EndTime.After(booking.StartTime)) {
				return false
			}
		}
	}
	return true
}

// BookVenue books a venue for given time
func (s *VenueBookingService) BookVenue(
	venueID, userID string,
	startTime, endTime time.Time,
) (*Booking, error) {
	// Validate time
	if startTime.After(endTime) || startTime.Before(time.Now()) {
		return nil, errors.New("invalid time")
	}
	
	duration := endTime.Sub(startTime)
	if duration < s.minDuration || duration > s.maxDuration {
		return nil, fmt.Errorf("booking duration must be between %v and %v", s.minDuration, s.maxDuration)
	}
	
	// Acquire lock
	date := time.Date(startTime.Year(), startTime.Month(), startTime.Day(), 0, 0, 0, 0, startTime.Location())
	lock := s.getVenueDateLock(venueID, date)
	lock.Lock()
	defer lock.Unlock()
	
	// Check availability
	bookings := s.bookingRepo.GetBookingsByVenueAndDate(venueID, date)
	requestedSlot := TimeSlot{StartTime: startTime, EndTime: endTime}
	
	if !s.isSlotAvailable(requestedSlot, bookings) {
		return nil, errors.New("time slot not available")
	}
	
	// Get venue and user for pricing
	venue, err := s.venueRepo.GetVenueByID(venueID)
	if err != nil {
		return nil, err
	}
	
	user, err := s.userRepo.GetUserByID(userID)
	if err != nil {
		return nil, err
	}
	
	// Calculate price (apply membership discount)
	hours := duration.Hours()
	basePrice := venue.PricePerHour * hours
	totalAmount := s.applyMembershipDiscount(basePrice, user.MembershipType)
	
	// Create booking
	booking := &Booking{
		ID:          generateID(),
		VenueID:     venueID,
		UserID:      userID,
		StartTime:   startTime,
		EndTime:     endTime,
		Status:      CONFIRMED,
		TotalAmount: totalAmount,
		BookingDate: time.Now(),
	}
	
	if err := s.bookingRepo.CreateBooking(booking); err != nil {
		return nil, err
	}
	
	return booking, nil
}

// applyMembershipDiscount applies discount based on membership
func (s *VenueBookingService) applyMembershipDiscount(price float64, membership MembershipType) float64 {
	switch membership {
	case PREMIUM:
		return price * 0.9 // 10% discount
	case VIP:
		return price * 0.8 // 20% discount
	default:
		return price
	}
}

// CancelBooking cancels a booking
func (s *VenueBookingService) CancelBooking(bookingID string) error {
	booking, err := s.bookingRepo.GetBookingByID(bookingID)
	if err != nil {
		return err
	}
	
	if booking.Status != CONFIRMED {
		return errors.New("can only cancel confirmed bookings")
	}
	
	// Check cancellation policy (e.g., 2 hours before)
	if time.Until(booking.StartTime) < 2*time.Hour {
		return errors.New("cannot cancel within 2 hours of booking")
	}
	
	booking.Status = CANCELLED
	return s.bookingRepo.UpdateBooking(booking)
}

// ExtendBooking extends a booking if time is available
func (s *VenueBookingService) ExtendBooking(
	bookingID string,
	additionalTime time.Duration,
) error {
	booking, err := s.bookingRepo.GetBookingByID(bookingID)
	if err != nil {
		return err
	}
	
	if booking.Status != CONFIRMED {
		return errors.New("can only extend confirmed bookings")
	}
	
	newEndTime := booking.EndTime.Add(additionalTime)
	
	// Check if extended time is available
	date := time.Date(booking.StartTime.Year(), booking.StartTime.Month(), booking.StartTime.Day(), 0, 0, 0, 0, booking.StartTime.Location())
	lock := s.getVenueDateLock(booking.VenueID, date)
	lock.Lock()
	defer lock.Unlock()
	
	// Get other bookings (excluding current)
	bookings := s.bookingRepo.GetBookingsByVenueAndDate(booking.VenueID, date)
	otherBookings := []*Booking{}
	for _, b := range bookings {
		if b.ID != bookingID && b.Status == CONFIRMED {
			otherBookings = append(otherBookings, b)
		}
	}
	
	// Check if extended time conflicts
	extendedSlot := TimeSlot{StartTime: booking.EndTime, EndTime: newEndTime}
	if !s.isSlotAvailable(extendedSlot, otherBookings) {
		return errors.New("extended time not available")
	}
	
	// Update booking
	venue, _ := s.venueRepo.GetVenueByID(booking.VenueID)
	user, _ := s.userRepo.GetUserByID(booking.UserID)
	
	additionalHours := additionalTime.Hours()
	additionalAmount := venue.PricePerHour * additionalHours
	additionalAmount = s.applyMembershipDiscount(additionalAmount, user.MembershipType)
	
	booking.EndTime = newEndTime
	booking.TotalAmount += additionalAmount
	
	return s.bookingRepo.UpdateBooking(booking)
}

// GetBookingHistory returns user's booking history
func (s *VenueBookingService) GetBookingHistory(userID string) []*Booking {
	return s.bookingRepo.GetBookingsByUser(userID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type VenueRepository interface {
	SearchBySportAndLocation(sportType SportType, location string) []*Venue
	GetVenueByID(id string) (*Venue, error)
}

type BookingRepository interface {
	CreateBooking(booking *Booking) error
	GetBookingByID(id string) (*Booking, error)
	GetBookingsByUser(userID string) []*Booking
	GetBookingsByVenueAndDate(venueID string, date time.Time) []*Booking
	UpdateBooking(booking *Booking) error
}

type UserRepository interface {
	GetUserByID(id string) (*User, error)
	CreateUser(user *User) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Time Slot Management**: "I generate hourly slots and check for overlaps"
2. **Membership Pricing**: "I apply discounts based on membership tier"
3. **Extension Logic**: "Extension checks availability for additional time"
4. **Cancellation Policy**: "I enforce minimum notice period"

---

## 💡 Key Design Decisions

- **Fixed Duration Slots**: Generate hourly slots for easy booking
- **Overlap Detection**: Check time conflicts before booking
- **Membership Discounts**: Strategy pattern for pricing
- **Extension Feature**: Allow extending if time available
