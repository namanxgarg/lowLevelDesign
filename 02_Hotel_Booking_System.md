# 🏨 Hotel Booking Platform - LLD Interview Solution

## 📋 Problem Statement

Design a hotel booking system where users can:
- Search hotels by location, dates, and filters
- View room availability
- Book rooms
- Manage bookings (cancel, modify)

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions I would ask:**
1. Can users book multiple rooms in one booking?
2. What's the check-in/check-out time policy?
3. Can users modify existing bookings?
4. Is there a cancellation policy?
5. Do we need to handle different room types?
6. What about pricing variations (weekend vs weekday)?

**Functional Requirements:**
- Search hotels by location, dates
- Filter by price, ratings, amenities
- View available rooms for dates
- Book rooms with check-in/check-out dates
- Cancel bookings
- Modify bookings (change dates/rooms)
- View booking history

**Non-Functional Requirements:**
- Handle concurrent bookings for same room
- Prevent overbooking
- Fast search performance

---

### Step 2: Entity Design

**Entities:**

1. **Hotel**
   - ID, Name, Location, City, Address, Rating, Amenities

2. **Room**
   - ID, HotelID, RoomNumber, RoomType, Price, Capacity, Amenities

3. **RoomType**
   - Type (SINGLE, DOUBLE, SUITE), BasePrice, MaxOccupancy

4. **Booking**
   - ID, UserID, HotelID, CheckInDate, CheckOutDate, Status, TotalAmount, BookingDate

5. **BookingRoom** (Many-to-Many)
   - BookingID, RoomID, Price

6. **User**
   - ID, Name, Email, Phone

**Enums:**
- BookingStatus: CONFIRMED, CANCELLED, CHECKED_IN, CHECKED_OUT
- RoomType: SINGLE, DOUBLE, SUITE, DELUXE

---

### Step 3: Service & Pattern Design

**Main Service: HotelBookingService**

**Key Methods:**
- `SearchHotels(location, checkIn, checkOut, filters)` - Search available hotels
- `GetAvailableRooms(hotelID, checkIn, checkOut)` - Get available rooms
- `BookRooms(hotelID, roomIDs, checkIn, checkOut, userID)` - Book rooms
- `CancelBooking(bookingID)` - Cancel booking
- `ModifyBooking(bookingID, newCheckIn, newCheckOut)` - Modify booking
- `GetBookingHistory(userID)` - Get user bookings

**Design Patterns:**
- **Repository Pattern**: Data access
- **Strategy Pattern**: Pricing strategies (dynamic pricing)
- **Factory Pattern**: Room type creation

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

type BookingStatus string

const (
	CONFIRMED  BookingStatus = "CONFIRMED"
	CANCELLED  BookingStatus = "CANCELLED"
	CHECKED_IN BookingStatus = "CHECKED_IN"
	CHECKED_OUT BookingStatus = "CHECKED_OUT"
)

type RoomType string

const (
	SINGLE  RoomType = "SINGLE"
	DOUBLE  RoomType = "DOUBLE"
	SUITE   RoomType = "SUITE"
	DELUXE  RoomType = "DELUXE"
)

type Hotel struct {
	ID        string
	Name      string
	Location  string
	City      string
	Address   string
	Rating    float64
	Amenities []string
}

type Room struct {
	ID         string
	HotelID    string
	RoomNumber string
	RoomType   RoomType
	Price      float64
	Capacity   int
	Amenities  []string
}

type Booking struct {
	ID          string
	UserID      string
	HotelID     string
	CheckInDate time.Time
	CheckOutDate time.Time
	Status      BookingStatus
	TotalAmount float64
	BookingDate time.Time
	RoomIDs     []string
}

type HotelBookingService struct {
	bookingRepo BookingRepository
	hotelRepo   HotelRepository
	roomRepo    RoomRepository
	
	// Lock per hotel for booking operations
	hotelLocks  map[string]*sync.Mutex
	locksMutex  sync.Mutex
}

func NewHotelBookingService(
	bookingRepo BookingRepository,
	hotelRepo HotelRepository,
	roomRepo RoomRepository,
) *HotelBookingService {
	return &HotelBookingService{
		bookingRepo: bookingRepo,
		hotelRepo:   hotelRepo,
		roomRepo:    roomRepo,
		hotelLocks:  make(map[string]*sync.Mutex),
	}
}

func (s *HotelBookingService) getHotelLock(hotelID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.hotelLocks[hotelID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.hotelLocks[hotelID] = lock
	return lock
}

// SearchHotels finds hotels with available rooms for given dates
func (s *HotelBookingService) SearchHotels(
	location string,
	checkIn, checkOut time.Time,
	filters map[string]interface{},
) ([]*Hotel, error) {
	if checkIn.After(checkOut) || checkIn.Before(time.Now()) {
		return nil, errors.New("invalid dates")
	}
	
	hotels := s.hotelRepo.SearchByLocation(location)
	availableHotels := []*Hotel{}
	
	for _, hotel := range hotels {
		availableRooms := s.GetAvailableRooms(hotel.ID, checkIn, checkOut)
		if len(availableRooms) > 0 {
			// Apply filters
			if s.matchesFilters(hotel, filters) {
				availableHotels = append(availableHotels, hotel)
			}
		}
	}
	
	return availableHotels, nil
}

// GetAvailableRooms returns rooms available for given dates
func (s *HotelBookingService) GetAvailableRooms(
	hotelID string,
	checkIn, checkOut time.Time,
) []*Room {
	allRooms := s.roomRepo.GetRoomsByHotel(hotelID)
	bookings := s.bookingRepo.GetBookingsByHotelAndDates(hotelID, checkIn, checkOut)
	
	// Get booked room IDs
	bookedRoomIDs := make(map[string]bool)
	for _, booking := range bookings {
		if booking.Status == CONFIRMED || booking.Status == CHECKED_IN {
			for _, roomID := range booking.RoomIDs {
				bookedRoomIDs[roomID] = true
			}
		}
	}
	
	// Filter available rooms
	availableRooms := []*Room{}
	for _, room := range allRooms {
		if !bookedRoomIDs[room.ID] {
			availableRooms = append(availableRooms, room)
		}
	}
	
	return availableRooms
}

// BookRooms books rooms for given dates
func (s *HotelBookingService) BookRooms(
	hotelID string,
	roomIDs []string,
	checkIn, checkOut time.Time,
	userID string,
) (*Booking, error) {
	if checkIn.After(checkOut) {
		return nil, errors.New("invalid dates")
	}
	
	// Acquire lock
	lock := s.getHotelLock(hotelID)
	lock.Lock()
	defer lock.Unlock()
	
	// Verify rooms are available
	availableRooms := s.GetAvailableRooms(hotelID, checkIn, checkOut)
	availableRoomMap := make(map[string]bool)
	for _, room := range availableRooms {
		availableRoomMap[room.ID] = true
	}
	
	for _, roomID := range roomIDs {
		if !availableRoomMap[roomID] {
			return nil, fmt.Errorf("room %s not available", roomID)
		}
	}
	
	// Calculate total amount
	rooms := s.roomRepo.GetRoomsByIDs(roomIDs)
	totalAmount := 0.0
	nights := int(checkOut.Sub(checkIn).Hours() / 24)
	
	for _, room := range rooms {
		if room.HotelID != hotelID {
			return nil, errors.New("room does not belong to hotel")
		}
		totalAmount += room.Price * float64(nights)
	}
	
	// Create booking
	booking := &Booking{
		ID:          generateID(),
		UserID:      userID,
		HotelID:     hotelID,
		CheckInDate: checkIn,
		CheckOutDate: checkOut,
		Status:      CONFIRMED,
		TotalAmount: totalAmount,
		BookingDate: time.Now(),
		RoomIDs:     roomIDs,
	}
	
	if err := s.bookingRepo.CreateBooking(booking); err != nil {
		return nil, err
	}
	
	return booking, nil
}

// CancelBooking cancels a booking
func (s *HotelBookingService) CancelBooking(bookingID string) error {
	booking, err := s.bookingRepo.GetBookingByID(bookingID)
	if err != nil {
		return err
	}
	
	if booking.Status == CANCELLED || booking.Status == CHECKED_OUT {
		return errors.New("cannot cancel this booking")
	}
	
	lock := s.getHotelLock(booking.HotelID)
	lock.Lock()
	defer lock.Unlock()
	
	return s.bookingRepo.UpdateBookingStatus(bookingID, CANCELLED)
}

// ModifyBooking modifies booking dates
func (s *HotelBookingService) ModifyBooking(
	bookingID string,
	newCheckIn, newCheckOut time.Time,
) error {
	booking, err := s.bookingRepo.GetBookingByID(bookingID)
	if err != nil {
		return err
	}
	
	if booking.Status != CONFIRMED {
		return errors.New("can only modify confirmed bookings")
	}
	
	lock := s.getHotelLock(booking.HotelID)
	lock.Lock()
	defer lock.Unlock()
	
	// Check if rooms are available for new dates
	availableRooms := s.GetAvailableRooms(booking.HotelID, newCheckIn, newCheckOut)
	availableRoomMap := make(map[string]bool)
	for _, room := range availableRooms {
		availableRoomMap[room.ID] = true
	}
	
	// Check if all booked rooms are available for new dates
	for _, roomID := range booking.RoomIDs {
		if !availableRoomMap[roomID] {
			return errors.New("rooms not available for new dates")
		}
	}
	
	// Recalculate amount
	rooms := s.roomRepo.GetRoomsByIDs(booking.RoomIDs)
	nights := int(newCheckOut.Sub(newCheckIn).Hours() / 24)
	totalAmount := 0.0
	for _, room := range rooms {
		totalAmount += room.Price * float64(nights)
	}
	
	booking.CheckInDate = newCheckIn
	booking.CheckOutDate = newCheckOut
	booking.TotalAmount = totalAmount
	
	return s.bookingRepo.UpdateBooking(booking)
}

func (s *HotelBookingService) GetBookingHistory(userID string) []*Booking {
	return s.bookingRepo.GetBookingsByUser(userID)
}

func (s *HotelBookingService) matchesFilters(hotel *Hotel, filters map[string]interface{}) bool {
	if rating, ok := filters["minRating"].(float64); ok {
		if hotel.Rating < rating {
			return false
		}
	}
	// Add more filter logic
	return true
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type BookingRepository interface {
	CreateBooking(booking *Booking) error
	GetBookingByID(id string) (*Booking, error)
	GetBookingsByUser(userID string) []*Booking
	GetBookingsByHotelAndDates(hotelID string, checkIn, checkOut time.Time) []*Booking
	UpdateBookingStatus(id string, status BookingStatus) error
	UpdateBooking(booking *Booking) error
}

type HotelRepository interface {
	SearchByLocation(location string) []*Hotel
	GetHotelByID(id string) (*Hotel, error)
}

type RoomRepository interface {
	GetRoomsByHotel(hotelID string) []*Room
	GetRoomsByIDs(roomIDs []string) []*Room
}
```

---

## 🎯 Interview Presentation Tips

1. **Emphasize Date Validation**: "I validate check-in/check-out dates to prevent invalid bookings"
2. **Highlight Concurrency**: "I use per-hotel locks to prevent overbooking"
3. **Explain Availability Logic**: "I check for date overlaps with existing confirmed bookings"
4. **Modification Logic**: "Modification requires re-checking availability for new dates"

---

## 💡 Key Design Decisions

- **Date Range Overlap Check**: Bookings conflict if date ranges overlap
- **Per-Hotel Locking**: Prevents race conditions when multiple users book same hotel
- **Flexible Modification**: Allows date changes if rooms available
