# 🎬 Movie Booking and Seat Reservation System - LLD Interview Solution

## 📋 Problem Statement

Design a movie booking system where users can:
- Browse movies and showtimes
- Select seats for a show
- Book tickets
- View booking history

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification (3 minutes)

**My thought process:**
"Let me start by asking clarifying questions to understand the scope better. I need to understand what features are in scope and what are the constraints."

**Questions I would ask:**
1. Can multiple users book the same seat simultaneously? (Concurrency)
2. What happens if payment fails after seat selection?
3. Is there a time limit for seat selection before booking?
4. Can users cancel bookings?
5. Do we need to handle different seat types (premium, regular)?
6. What's the scale? (Number of theaters, shows per day)

**Functional Requirements I identify:**
- Search movies by name, genre, language
- View showtimes for a movie
- View available seats for a show
- Select and reserve seats
- Book tickets (create booking)
- View booking history
- Cancel booking (if allowed)

**Non-Functional Requirements:**
- Handle concurrent seat bookings (thread-safe)
- Fast seat availability check
- Prevent double booking

---

### Step 2: Entity Design (5 minutes)

**My thought process:**
"Let me identify the core entities. I need Movie, Theater, Screen, Show, Seat, Booking, User. Let me think about their relationships and fields."

**Entities I identify:**

1. **Movie**
   - ID, Name, Genre, Language, Duration, Release Date

2. **Theater**
   - ID, Name, Location, City

3. **Screen**
   - ID, TheaterID, Name, Total Seats

4. **Seat**
   - ID, ScreenID, Row, Number, SeatType (Regular/Premium), IsAvailable

5. **Show**
   - ID, MovieID, ScreenID, ShowTime, Date, Price

6. **Booking**
   - ID, UserID, ShowID, BookingStatus (Confirmed/Cancelled), BookingTime, TotalAmount

7. **BookingSeat** (Many-to-Many relationship)
   - BookingID, SeatID

8. **User**
   - ID, Name, Email

**Enums:**
- BookingStatus: CONFIRMED, CANCELLED
- SeatType: REGULAR, PREMIUM
- SeatStatus: AVAILABLE, BOOKED, RESERVED

---

### Step 3: Service & Pattern Design (7 minutes)

**My thought process:**
"Now I need to think about the main service and what patterns would be useful. For seat booking, I need to handle concurrency - maybe a lock mechanism. I could use a BookingService as the main orchestrator."

**Main Service: BookingService**

**Key Methods:**
- `SearchMovies(criteria)` - Search movies
- `GetShowtimes(movieID, date)` - Get available shows
- `GetAvailableSeats(showID)` - Get available seats for a show
- `ReserveSeats(showID, seatIDs, userID)` - Reserve seats temporarily
- `ConfirmBooking(reservationID, paymentInfo)` - Confirm booking
- `CancelBooking(bookingID)` - Cancel a booking
- `GetBookingHistory(userID)` - Get user's bookings

**Design Patterns:**
- **Repository Pattern**: For data access abstraction
- **Strategy Pattern**: For different pricing strategies (if needed)
- **Observer Pattern**: For notifications (booking confirmation)
- **Lock/Concurrency Control**: For seat reservation

**Key Design Decisions:**
1. Two-phase booking: Reserve → Confirm (prevents long-held locks)
2. Use mutex/lock per show for seat booking
3. Reservation timeout (e.g., 5 minutes)

---

### Step 4: Code Implementation (20 minutes)

**My thought process:**
"I'll implement the core entities first, then the service with proper concurrency handling. I'll use Go's sync.Mutex for thread safety."

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

// Enums
type BookingStatus string

const (
	CONFIRMED BookingStatus = "CONFIRMED"
	CANCELLED BookingStatus = "CANCELLED"
	RESERVED  BookingStatus = "RESERVED"
)

type SeatType string

const (
	REGULAR SeatType = "REGULAR"
	PREMIUM SeatType = "PREMIUM"
)

// Entities
type Movie struct {
	ID          string
	Name        string
	Genre       string
	Language    string
	Duration    int // in minutes
	ReleaseDate time.Time
}

type Theater struct {
	ID       string
	Name     string
	Location string
	City     string
}

type Screen struct {
	ID         string
	TheaterID  string
	Name       string
	TotalSeats int
}

type Seat struct {
	ID         string
	ScreenID   string
	Row        string
	Number     int
	SeatType   SeatType
	IsAvailable bool
}

type Show struct {
	ID       string
	MovieID  string
	ScreenID string
	ShowTime time.Time
	Date     time.Time
	Price    float64
}

type Booking struct {
	ID            string
	UserID        string
	ShowID        string
	Status        BookingStatus
	BookingTime   time.Time
	TotalAmount   float64
	SeatIDs       []string
}

type User struct {
	ID    string
	Name  string
	Email string
}

// Repository Interfaces
type MovieRepository interface {
	SearchMovies(name, genre, language string) []*Movie
	GetMovieByID(id string) (*Movie, error)
}

type ShowRepository interface {
	GetShowsByMovieAndDate(movieID string, date time.Time) []*Show
	GetShowByID(id string) (*Show, error)
}

type SeatRepository interface {
	GetSeatsByScreen(screenID string) []*Seat
	GetSeatsByIDs(seatIDs []string) []*Seat
	UpdateSeatAvailability(seatID string, available bool) error
}

type BookingRepository interface {
	CreateBooking(booking *Booking) error
	GetBookingByID(id string) (*Booking, error)
	GetBookingsByUser(userID string) []*Booking
	UpdateBookingStatus(id string, status BookingStatus) error
}

// Service
type BookingService struct {
	movieRepo    MovieRepository
	showRepo     ShowRepository
	seatRepo     SeatRepository
	bookingRepo  BookingRepository
	
	// Concurrency control: one mutex per show
	showLocks    map[string]*sync.Mutex
	locksMutex   sync.Mutex
}

func NewBookingService(
	movieRepo MovieRepository,
	showRepo ShowRepository,
	seatRepo SeatRepository,
	bookingRepo BookingRepository,
) *BookingService {
	return &BookingService{
		movieRepo:   movieRepo,
		showRepo:    showRepo,
		seatRepo:    seatRepo,
		bookingRepo: bookingRepo,
		showLocks:   make(map[string]*sync.Mutex),
	}
}

// Get or create a lock for a show
func (bs *BookingService) getShowLock(showID string) *sync.Mutex {
	bs.locksMutex.Lock()
	defer bs.locksMutex.Unlock()
	
	if lock, exists := bs.showLocks[showID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	bs.showLocks[showID] = lock
	return lock
}

// SearchMovies searches for movies based on criteria
func (bs *BookingService) SearchMovies(name, genre, language string) []*Movie {
	return bs.movieRepo.SearchMovies(name, genre, language)
}

// GetShowtimes returns available shows for a movie on a given date
func (bs *BookingService) GetShowtimes(movieID string, date time.Time) []*Show {
	return bs.showRepo.GetShowsByMovieAndDate(movieID, date)
}

// GetAvailableSeats returns available seats for a show
func (bs *BookingService) GetAvailableSeats(showID string) ([]*Seat, error) {
	show, err := bs.showRepo.GetShowByID(showID)
	if err != nil {
		return nil, fmt.Errorf("show not found: %w", err)
	}
	
	seats := bs.seatRepo.GetSeatsByScreen(show.ScreenID)
	availableSeats := []*Seat{}
	
	for _, seat := range seats {
		if seat.IsAvailable {
			availableSeats = append(availableSeats, seat)
		}
	}
	
	return availableSeats, nil
}

// BookSeats books seats for a show (with concurrency control)
func (bs *BookingService) BookSeats(showID string, seatIDs []string, userID string) (*Booking, error) {
	// Validate show exists
	show, err := bs.showRepo.GetShowByID(showID)
	if err != nil {
		return nil, fmt.Errorf("show not found: %w", err)
	}
	
	// Acquire lock for this show
	lock := bs.getShowLock(showID)
	lock.Lock()
	defer lock.Unlock()
	
	// Validate seats exist and are available
	seats := bs.seatRepo.GetSeatsByIDs(seatIDs)
	if len(seats) != len(seatIDs) {
		return nil, errors.New("some seats not found")
	}
	
	// Check all seats are available
	for _, seat := range seats {
		if !seat.IsAvailable {
			return nil, fmt.Errorf("seat %s is already booked", seat.ID)
		}
		// Validate seat belongs to the show's screen
		if seat.ScreenID != show.ScreenID {
			return nil, fmt.Errorf("seat %s does not belong to this show", seat.ID)
		}
	}
	
	// Mark seats as unavailable
	for _, seatID := range seatIDs {
		if err := bs.seatRepo.UpdateSeatAvailability(seatID, false); err != nil {
			// Rollback: mark previously updated seats as available
			for _, id := range seatIDs {
				if id != seatID {
					bs.seatRepo.UpdateSeatAvailability(id, true)
				}
			}
			return nil, fmt.Errorf("failed to book seat: %w", err)
		}
	}
	
	// Calculate total amount
	totalAmount := float64(len(seatIDs)) * show.Price
	
	// Create booking
	booking := &Booking{
		ID:          generateID(),
		UserID:      userID,
		ShowID:      showID,
		Status:      CONFIRMED,
		BookingTime: time.Now(),
		TotalAmount: totalAmount,
		SeatIDs:     seatIDs,
	}
	
	if err := bs.bookingRepo.CreateBooking(booking); err != nil {
		// Rollback: mark seats as available
		for _, seatID := range seatIDs {
			bs.seatRepo.UpdateSeatAvailability(seatID, true)
		}
		return nil, fmt.Errorf("failed to create booking: %w", err)
	}
	
	return booking, nil
}

// CancelBooking cancels a booking and frees up seats
func (bs *BookingService) CancelBooking(bookingID string) error {
	booking, err := bs.bookingRepo.GetBookingByID(bookingID)
	if err != nil {
		return fmt.Errorf("booking not found: %w", err)
	}
	
	if booking.Status == CANCELLED {
		return errors.New("booking already cancelled")
	}
	
	// Acquire lock for the show
	lock := bs.getShowLock(booking.ShowID)
	lock.Lock()
	defer lock.Unlock()
	
	// Free up seats
	for _, seatID := range booking.SeatIDs {
		if err := bs.seatRepo.UpdateSeatAvailability(seatID, true); err != nil {
			return fmt.Errorf("failed to free seat: %w", err)
		}
	}
	
	// Update booking status
	return bs.bookingRepo.UpdateBookingStatus(bookingID, CANCELLED)
}

// GetBookingHistory returns all bookings for a user
func (bs *BookingService) GetBookingHistory(userID string) []*Booking {
	return bs.bookingRepo.GetBookingsByUser(userID)
}

// Helper function
func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Example usage
func main() {
	// Initialize repositories (mock implementations)
	movieRepo := &MockMovieRepository{}
	showRepo := &MockShowRepository{}
	seatRepo := &MockSeatRepository{}
	bookingRepo := &MockBookingRepository{}
	
	service := NewBookingService(movieRepo, showRepo, seatRepo, bookingRepo)
	
	// Example: Search movies
	movies := service.SearchMovies("Avengers", "", "")
	fmt.Printf("Found %d movies\n", len(movies))
	
	// Example: Book seats
	booking, err := service.BookSeats("show1", []string{"seat1", "seat2"}, "user1")
	if err != nil {
		fmt.Printf("Error: %v\n", err)
	} else {
		fmt.Printf("Booking created: %s, Amount: %.2f\n", booking.ID, booking.TotalAmount)
	}
}

// Mock implementations (for demonstration)
type MockMovieRepository struct{}

func (m *MockMovieRepository) SearchMovies(name, genre, language string) []*Movie {
	return []*Movie{
		{ID: "m1", Name: "Avengers", Genre: "Action", Language: "English"},
	}
}

func (m *MockMovieRepository) GetMovieByID(id string) (*Movie, error) {
	return &Movie{ID: id, Name: "Avengers"}, nil
}

type MockShowRepository struct{}

func (m *MockShowRepository) GetShowsByMovieAndDate(movieID string, date time.Time) []*Show {
	return []*Show{
		{ID: "show1", MovieID: movieID, ScreenID: "screen1", Price: 500.0},
	}
}

func (m *MockShowRepository) GetShowByID(id string) (*Show, error) {
	return &Show{ID: id, ScreenID: "screen1", Price: 500.0}, nil
}

type MockSeatRepository struct {
	seats map[string]*Seat
	mu    sync.Mutex
}

func NewMockSeatRepository() *MockSeatRepository {
	return &MockSeatRepository{
		seats: map[string]*Seat{
			"seat1": {ID: "seat1", ScreenID: "screen1", Row: "A", Number: 1, IsAvailable: true},
			"seat2": {ID: "seat2", ScreenID: "screen1", Row: "A", Number: 2, IsAvailable: true},
		},
	}
}

func (m *MockSeatRepository) GetSeatsByScreen(screenID string) []*Seat {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	seats := []*Seat{}
	for _, seat := range m.seats {
		if seat.ScreenID == screenID {
			seats = append(seats, seat)
		}
	}
	return seats
}

func (m *MockSeatRepository) GetSeatsByIDs(seatIDs []string) []*Seat {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	seats := []*Seat{}
	for _, id := range seatIDs {
		if seat, exists := m.seats[id]; exists {
			seats = append(seats, seat)
		}
	}
	return seats
}

func (m *MockSeatRepository) UpdateSeatAvailability(seatID string, available bool) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	if seat, exists := m.seats[seatID]; exists {
		seat.IsAvailable = available
		return nil
	}
	return errors.New("seat not found")
}

type MockBookingRepository struct {
	bookings map[string]*Booking
	mu       sync.Mutex
}

func NewMockBookingRepository() *MockBookingRepository {
	return &MockBookingRepository{
		bookings: make(map[string]*Booking),
	}
}

func (m *MockBookingRepository) CreateBooking(booking *Booking) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	m.bookings[booking.ID] = booking
	return nil
}

func (m *MockBookingRepository) GetBookingByID(id string) (*Booking, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	if booking, exists := m.bookings[id]; exists {
		return booking, nil
	}
	return nil, errors.New("booking not found")
}

func (m *MockBookingRepository) GetBookingsByUser(userID string) []*Booking {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	bookings := []*Booking{}
	for _, booking := range m.bookings {
		if booking.UserID == userID {
			bookings = append(bookings, booking)
		}
	}
	return bookings
}

func (m *MockBookingRepository) UpdateBookingStatus(id string, status BookingStatus) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	
	if booking, exists := m.bookings[id]; exists {
		booking.Status = status
		return nil
	}
	return errors.New("booking not found")
}
```

---

## 🎯 Interview Presentation Tips

### How to Present This Solution

1. **Start with Requirements (2 min)**
   - "Let me clarify the requirements first..."
   - Ask 2-3 key questions
   - List functional and non-functional requirements

2. **Present Entity Design (3 min)**
   - "Based on requirements, I identify these entities..."
   - Draw or explain relationships
   - Mention enums

3. **Explain Service Design (3 min)**
   - "The main service will be BookingService..."
   - Explain key methods
   - Highlight concurrency concerns

4. **Code Implementation (15 min)**
   - Start with entities and enums
   - Implement service with clear method signatures
   - **Emphasize concurrency handling** - this is critical!
   - Show error handling

5. **Discuss Tradeoffs (2 min)**
   - "For concurrency, I used per-show locks..."
   - "Alternative: Database-level locking or optimistic locking"
   - "For scale: Could use Redis for distributed locking"

### Key Points to Emphasize

✅ **Concurrency**: "I use per-show mutexes to prevent race conditions when multiple users book simultaneously"

✅ **Data Integrity**: "I validate seats belong to the show's screen before booking"

✅ **Rollback**: "If booking fails, I rollback seat availability changes"

✅ **Separation of Concerns**: "I use repository pattern to abstract data access"

---

## 💡 Follow-up Questions & Answers

**Q: How would you handle distributed systems?**
A: "I'd use Redis with distributed locks (Redlock algorithm) instead of in-memory mutexes. Each booking operation would acquire a lock with TTL."

**Q: What about seat reservation timeout?**
A: "I'd add a Reservation entity with expiry time. A background job would clean expired reservations and free seats."

**Q: How to handle payment integration?**
A: "I'd add a PaymentService. After seat booking, initiate payment. If payment fails, automatically cancel booking and free seats."

---

## 📊 Complexity Analysis

- **Time Complexity:**
  - BookSeats: O(n) where n = number of seats
  - GetAvailableSeats: O(m) where m = total seats in screen
  
- **Space Complexity:**
  - O(n) for storing bookings and seats

---

## 🔄 Alternative Approaches

1. **Optimistic Locking**: Use version numbers instead of mutexes
2. **Database Transactions**: Use DB transactions with row-level locks
3. **Event Sourcing**: Store all booking events, reconstruct state
4. **Two-Phase Commit**: Reserve → Confirm with timeout
