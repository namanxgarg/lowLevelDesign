# 🚕 Cab Booking System - LLD Interview Solution

## 📋 Problem Statement

Design a cab booking system where users can:
- Book a cab from source to destination
- Track cab location in real-time
- Cancel bookings
- Rate drivers

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. How do we match drivers to riders? (Nearest driver?)
2. What happens if no driver accepts?
3. Can users cancel after driver accepts?
4. Do we need to handle different cab types?
5. Is there surge pricing?
6. Real-time tracking requirement?

**Functional Requirements:**
- Book a cab (source, destination)
- Find nearest available driver
- Assign driver to ride
- Track ride in real-time
- Complete ride and calculate fare
- Cancel ride
- Rate driver

**Non-Functional:**
- Low latency for driver matching
- Real-time location updates
- Handle concurrent bookings

---

### Step 2: Entity Design

**Entities:**

1. **User/Rider**
   - ID, Name, Phone, Location

2. **Driver**
   - ID, Name, Phone, LicenseNumber, VehicleNumber, Status, CurrentLocation

3. **Vehicle**
   - ID, DriverID, VehicleType, Model, LicensePlate

4. **Ride**
   - ID, RiderID, DriverID, Source, Destination, Status, StartTime, EndTime, Fare, Distance

5. **Location**
   - Latitude, Longitude

**Enums:**
- DriverStatus: AVAILABLE, BUSY, OFFLINE
- RideStatus: REQUESTED, ACCEPTED, IN_PROGRESS, COMPLETED, CANCELLED
- VehicleType: SEDAN, SUV, HATCHBACK

---

### Step 3: Service & Pattern Design

**Main Service: RideBookingService**

**Key Methods:**
- `BookRide(riderID, source, destination)` - Request a ride
- `FindNearestDriver(source)` - Find nearest available driver
- `AcceptRide(rideID, driverID)` - Driver accepts ride
- `StartRide(rideID)` - Start the ride
- `CompleteRide(rideID)` - Complete ride and calculate fare
- `CancelRide(rideID, userID)` - Cancel ride
- `UpdateDriverLocation(driverID, location)` - Update driver location
- `RateRide(rideID, rating)` - Rate the ride

**Design Patterns:**
- **Strategy Pattern**: Pricing strategies (surge pricing)
- **Observer Pattern**: Notify rider when driver accepts
- **Factory Pattern**: Different vehicle types

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"math"
	"sync"
	"time"
)

type DriverStatus string

const (
	AVAILABLE DriverStatus = "AVAILABLE"
	BUSY      DriverStatus = "BUSY"
	OFFLINE   DriverStatus = "OFFLINE"
)

type RideStatus string

const (
	REQUESTED    RideStatus = "REQUESTED"
	ACCEPTED     RideStatus = "ACCEPTED"
	IN_PROGRESS  RideStatus = "IN_PROGRESS"
	COMPLETED    RideStatus = "COMPLETED"
	CANCELLED    RideStatus = "CANCELLED"
)

type VehicleType string

const (
	SEDAN     VehicleType = "SEDAN"
	SUV       VehicleType = "SUV"
	HATCHBACK VehicleType = "HATCHBACK"
)

type Location struct {
	Latitude  float64
	Longitude float64
}

type Rider struct {
	ID       string
	Name     string
	Phone    string
	Location Location
}

type Driver struct {
	ID             string
	Name           string
	Phone          string
	LicenseNumber  string
	Status         DriverStatus
	CurrentLocation Location
	VehicleID      string
}

type Vehicle struct {
	ID          string
	DriverID    string
	VehicleType VehicleType
	Model       string
	LicensePlate string
}

type Ride struct {
	ID          string
	RiderID     string
	DriverID    string
	Source      Location
	Destination Location
	Status      RideStatus
	StartTime   time.Time
	EndTime     time.Time
	Fare        float64
	Distance    float64
	CreatedAt   time.Time
}

type RideBookingService struct {
	rideRepo   RideRepository
	driverRepo DriverRepository
	riderRepo  RiderRepository
	
	// Active ride requests waiting for driver acceptance
	pendingRides map[string]*Ride
	ridesMutex  sync.Mutex
}

func NewRideBookingService(
	rideRepo RideRepository,
	driverRepo DriverRepository,
	riderRepo RiderRepository,
) *RideBookingService {
	return &RideBookingService{
		rideRepo:     rideRepo,
		driverRepo:   driverRepo,
		riderRepo:    riderRepo,
		pendingRides: make(map[string]*Ride),
	}
}

// Calculate distance between two locations (Haversine formula)
func calculateDistance(loc1, loc2 Location) float64 {
	const earthRadius = 6371 // km
	
	lat1 := loc1.Latitude * math.Pi / 180
	lat2 := loc2.Latitude * math.Pi / 180
	deltaLat := (loc2.Latitude - loc1.Latitude) * math.Pi / 180
	deltaLon := (loc2.Longitude - loc1.Longitude) * math.Pi / 180
	
	a := math.Sin(deltaLat/2)*math.Sin(deltaLat/2) +
		math.Cos(lat1)*math.Cos(lat2)*
			math.Sin(deltaLon/2)*math.Sin(deltaLon/2)
	c := 2 * math.Atan2(math.Sqrt(a), math.Sqrt(1-a))
	
	return earthRadius * c
}

// FindNearestDriver finds the nearest available driver
func (s *RideBookingService) FindNearestDriver(source Location) (*Driver, error) {
	drivers := s.driverRepo.GetAvailableDrivers()
	
	if len(drivers) == 0 {
		return nil, errors.New("no drivers available")
	}
	
	var nearestDriver *Driver
	minDistance := math.MaxFloat64
	
	for _, driver := range drivers {
		distance := calculateDistance(source, driver.CurrentLocation)
		if distance < minDistance {
			minDistance = distance
			nearestDriver = driver
		}
	}
	
	return nearestDriver, nil
}

// BookRide creates a ride request
func (s *RideBookingService) BookRide(
	riderID string,
	source, destination Location,
) (*Ride, error) {
	// Find nearest driver
	driver, err := s.FindNearestDriver(source)
	if err != nil {
		return nil, fmt.Errorf("no driver available: %w", err)
	}
	
	// Calculate distance
	distance := calculateDistance(source, destination)
	
	// Create ride
	ride := &Ride{
		ID:          generateID(),
		RiderID:     riderID,
		DriverID:    driver.ID,
		Source:      source,
		Destination: destination,
		Status:      REQUESTED,
		Distance:    distance,
		CreatedAt:   time.Now(),
	}
	
	// Store in pending rides (waiting for driver acceptance)
	s.ridesMutex.Lock()
	s.pendingRides[ride.ID] = ride
	s.ridesMutex.Unlock()
	
	// Create ride in repository
	if err := s.rideRepo.CreateRide(ride); err != nil {
		return nil, err
	}
	
	// Notify driver (in real system, push notification)
	// For now, we'll auto-assign (in real system, driver accepts)
	
	return ride, nil
}

// AcceptRide driver accepts the ride
func (s *RideBookingService) AcceptRide(rideID, driverID string) error {
	s.ridesMutex.Lock()
	ride, exists := s.pendingRides[rideID]
	s.ridesMutex.Unlock()
	
	if !exists {
		ride, _ = s.rideRepo.GetRideByID(rideID)
		if ride == nil {
			return errors.New("ride not found")
		}
	}
	
	if ride.Status != REQUESTED {
		return errors.New("ride cannot be accepted")
	}
	
	if ride.DriverID != driverID {
		return errors.New("driver not assigned to this ride")
	}
	
	// Update driver status
	driver, _ := s.driverRepo.GetDriverByID(driverID)
	if driver.Status != AVAILABLE {
		return errors.New("driver not available")
	}
	
	// Update ride status
	ride.Status = ACCEPTED
	if err := s.rideRepo.UpdateRide(ride); err != nil {
		return err
	}
	
	// Update driver status
	if err := s.driverRepo.UpdateDriverStatus(driverID, BUSY); err != nil {
		return err
	}
	
	// Remove from pending
	s.ridesMutex.Lock()
	delete(s.pendingRides, rideID)
	s.ridesMutex.Unlock()
	
	return nil
}

// StartRide starts the ride
func (s *RideBookingService) StartRide(rideID string) error {
	ride, err := s.rideRepo.GetRideByID(rideID)
	if err != nil {
		return err
	}
	
	if ride.Status != ACCEPTED {
		return errors.New("ride must be accepted first")
	}
	
	ride.Status = IN_PROGRESS
	ride.StartTime = time.Now()
	
	return s.rideRepo.UpdateRide(ride)
}

// CompleteRide completes the ride and calculates fare
func (s *RideBookingService) CompleteRide(rideID string) error {
	ride, err := s.rideRepo.GetRideByID(rideID)
	if err != nil {
		return err
	}
	
	if ride.Status != IN_PROGRESS {
		return errors.New("ride must be in progress")
	}
	
	ride.Status = COMPLETED
	ride.EndTime = time.Now()
	
	// Calculate fare: base fare + (distance * rate per km) + (time * rate per minute)
	baseFare := 50.0
	ratePerKm := 10.0
	duration := ride.EndTime.Sub(ride.StartTime).Minutes()
	ratePerMinute := 1.0
	
	ride.Fare = baseFare + (ride.Distance * ratePerKm) + (duration * ratePerMinute)
	
	if err := s.rideRepo.UpdateRide(ride); err != nil {
		return err
	}
	
	// Free up driver
	return s.driverRepo.UpdateDriverStatus(ride.DriverID, AVAILABLE)
}

// CancelRide cancels a ride
func (s *RideBookingService) CancelRide(rideID, userID string) error {
	ride, err := s.rideRepo.GetRideByID(rideID)
	if err != nil {
		return err
	}
	
	if ride.RiderID != userID {
		return errors.New("unauthorized")
	}
	
	if ride.Status == COMPLETED || ride.Status == CANCELLED {
		return errors.New("cannot cancel this ride")
	}
	
	ride.Status = CANCELLED
	
	if err := s.rideRepo.UpdateRide(ride); err != nil {
		return err
	}
	
	// If driver was assigned, free them up
	if ride.DriverID != "" && ride.Status == ACCEPTED {
		s.driverRepo.UpdateDriverStatus(ride.DriverID, AVAILABLE)
	}
	
	// Remove from pending
	s.ridesMutex.Lock()
	delete(s.pendingRides, rideID)
	s.ridesMutex.Unlock()
	
	return nil
}

// UpdateDriverLocation updates driver's current location
func (s *RideBookingService) UpdateDriverLocation(
	driverID string,
	location Location,
) error {
	driver, err := s.driverRepo.GetDriverByID(driverID)
	if err != nil {
		return err
	}
	
	driver.CurrentLocation = location
	return s.driverRepo.UpdateDriver(driver)
}

// GetRideStatus returns current ride status
func (s *RideBookingService) GetRideStatus(rideID string) (*Ride, error) {
	return s.rideRepo.GetRideByID(rideID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type RideRepository interface {
	CreateRide(ride *Ride) error
	GetRideByID(id string) (*Ride, error)
	UpdateRide(ride *Ride) error
	GetRidesByRider(riderID string) []*Ride
}

type DriverRepository interface {
	GetAvailableDrivers() []*Driver
	GetDriverByID(id string) (*Driver, error)
	UpdateDriverStatus(id string, status DriverStatus) error
	UpdateDriver(driver *Driver) error
}

type RiderRepository interface {
	GetRiderByID(id string) (*Rider, error)
	CreateRider(rider *Rider) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Emphasize Driver Matching**: "I use Haversine formula to find nearest driver"
2. **State Management**: "Ride goes through states: REQUESTED → ACCEPTED → IN_PROGRESS → COMPLETED"
3. **Concurrency**: "I use mutex to protect pending rides map"
4. **Fare Calculation**: "Fare = base + (distance × rate) + (time × rate)"

---

## 💡 Key Design Decisions

- **Nearest Driver Algorithm**: Calculate distance using Haversine formula
- **Two-Phase Assignment**: Request → Driver Accepts (gives driver control)
- **Real-time Tracking**: Update driver location periodically
- **Fare Calculation**: Dynamic based on distance and time
