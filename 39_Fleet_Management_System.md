# 🚛 Fleet Management and Vehicle Tracking System - LLD Interview Solution

## 📋 Problem Statement

Design a fleet management system where:
- Track vehicle locations
- Monitor vehicle status
- Assign drivers
- Track trips
- Generate reports

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Real-time tracking?
2. Vehicle status types?
3. Trip tracking?
4. Driver assignment?
5. Reporting requirements?

**Functional Requirements:**
- Track vehicle location
- Update vehicle status
- Assign driver
- Start/end trip
- Get vehicle history
- Generate reports

**Non-Functional:**
- Real-time updates
- Handle multiple vehicles

---

### Step 2: Entity Design

**Entities:**

1. **Vehicle**
   - ID, LicensePlate, Make, Model, Year, Status, CurrentLocation

2. **Driver**
   - ID, Name, LicenseNumber, Status

3. **Trip**
   - ID, VehicleID, DriverID, StartLocation, EndLocation, StartTime, EndTime, Distance, Status

4. **LocationUpdate**
   - ID, VehicleID, Latitude, Longitude, Timestamp, Speed

**Enums:**
- VehicleStatus: AVAILABLE, IN_USE, MAINTENANCE, OUT_OF_SERVICE
- DriverStatus: AVAILABLE, ON_TRIP, OFF_DUTY
- TripStatus: STARTED, IN_PROGRESS, COMPLETED, CANCELLED

---

### Step 3: Service & Pattern Design

**Main Service: FleetService**

**Key Methods:**
- `UpdateLocation(vehicleID, latitude, longitude)` - Update location
- `AssignDriver(vehicleID, driverID)` - Assign driver
- `StartTrip(vehicleID, driverID, startLocation)` - Start trip
- `EndTrip(tripID, endLocation)` - End trip
- `GetVehicleStatus(vehicleID)` - Get status
- `GetTripHistory(vehicleID, startDate, endDate)` - Get history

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

type VehicleStatus string

const (
	AVAILABLE     VehicleStatus = "AVAILABLE"
	IN_USE        VehicleStatus = "IN_USE"
	MAINTENANCE   VehicleStatus = "MAINTENANCE"
	OUT_OF_SERVICE VehicleStatus = "OUT_OF_SERVICE"
)

type DriverStatus string

const (
	AVAILABLE_DRIVER DriverStatus = "AVAILABLE"
	ON_TRIP          DriverStatus = "ON_TRIP"
	OFF_DUTY         DriverStatus = "OFF_DUTY"
)

type TripStatus string

const (
	STARTED     TripStatus = "STARTED"
	IN_PROGRESS TripStatus = "IN_PROGRESS"
	COMPLETED   TripStatus = "COMPLETED"
	CANCELLED   TripStatus = "CANCELLED"
)

type Vehicle struct {
	ID             string
	LicensePlate   string
	Make           string
	Model          string
	Year           int
	Status         VehicleStatus
	CurrentLocation Location
	AssignedDriverID string
}

type Location struct {
	Latitude  float64
	Longitude float64
}

type Driver struct {
	ID            string
	Name          string
	LicenseNumber string
	Status        DriverStatus
}

type Trip struct {
	ID          string
	VehicleID   string
	DriverID    string
	StartLocation Location
	EndLocation   Location
	StartTime    time.Time
	EndTime      *time.Time
	Distance     float64 // km
	Status       TripStatus
}

type LocationUpdate struct {
	ID        string
	VehicleID string
	Location  Location
	Speed     float64 // km/h
	Timestamp time.Time
}

type FleetService struct {
	vehicleRepo VehicleRepository
	driverRepo  DriverRepository
	tripRepo    TripRepository
	locationRepo LocationRepository
	
	mu sync.Mutex
}

func NewFleetService(
	vehicleRepo VehicleRepository,
	driverRepo DriverRepository,
	tripRepo TripRepository,
	locationRepo LocationRepository,
) *FleetService {
	return &FleetService{
		vehicleRepo: vehicleRepo,
		driverRepo:  driverRepo,
		tripRepo:    tripRepo,
		locationRepo: locationRepo,
	}
}

// UpdateLocation updates vehicle location
func (s *FleetService) UpdateLocation(
	vehicleID string,
	latitude, longitude float64,
	speed float64,
) error {
	vehicle, err := s.vehicleRepo.GetByID(vehicleID)
	if err != nil {
		return err
	}
	
	location := Location{
		Latitude:  latitude,
		Longitude: longitude,
	}
	
	vehicle.CurrentLocation = location
	
	if err := s.vehicleRepo.Update(vehicle); err != nil {
		return err
	}
	
	// Log location update
	update := &LocationUpdate{
		ID:        generateID(),
		VehicleID: vehicleID,
		Location:  location,
		Speed:     speed,
		Timestamp: time.Now(),
	}
	
	return s.locationRepo.Create(update)
}

// AssignDriver assigns a driver to vehicle
func (s *FleetService) AssignDriver(vehicleID, driverID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	vehicle, err := s.vehicleRepo.GetByID(vehicleID)
	if err != nil {
		return err
	}
	
	if vehicle.Status != AVAILABLE {
		return errors.New("vehicle is not available")
	}
	
	driver, err := s.driverRepo.GetByID(driverID)
	if err != nil {
		return err
	}
	
	if driver.Status != AVAILABLE_DRIVER {
		return errors.New("driver is not available")
	}
	
	vehicle.AssignedDriverID = driverID
	vehicle.Status = IN_USE
	
	driver.Status = ON_TRIP
	
	if err := s.vehicleRepo.Update(vehicle); err != nil {
		return err
	}
	
	return s.driverRepo.Update(driver)
}

// StartTrip starts a trip
func (s *FleetService) StartTrip(
	vehicleID, driverID string,
	startLocation Location,
) (*Trip, error) {
	vehicle, err := s.vehicleRepo.GetByID(vehicleID)
	if err != nil {
		return nil, err
	}
	
	if vehicle.Status != IN_USE {
		return nil, errors.New("vehicle must be assigned first")
	}
	
	// Check for active trip
	activeTrip := s.tripRepo.GetActiveByVehicle(vehicleID)
	if activeTrip != nil {
		return nil, errors.New("vehicle already on trip")
	}
	
	trip := &Trip{
		ID:          generateID(),
		VehicleID:   vehicleID,
		DriverID:    driverID,
		StartLocation: startLocation,
		StartTime:    time.Now(),
		Status:       STARTED,
		Distance:     0,
	}
	
	return trip, s.tripRepo.Create(trip)
}

// EndTrip ends a trip
func (s *FleetService) EndTrip(tripID string, endLocation Location) error {
	trip, err := s.tripRepo.GetByID(tripID)
	if err != nil {
		return err
	}
	
	if trip.Status == COMPLETED {
		return errors.New("trip already completed")
	}
	
	now := time.Now()
	trip.EndTime = &now
	trip.EndLocation = endLocation
	trip.Status = COMPLETED
	
	// Calculate distance
	trip.Distance = s.calculateDistance(trip.StartLocation, endLocation)
	
	if err := s.tripRepo.Update(trip); err != nil {
		return err
	}
	
	// Update vehicle and driver status
	vehicle, _ := s.vehicleRepo.GetByID(trip.VehicleID)
	if vehicle != nil {
		vehicle.Status = AVAILABLE
		vehicle.AssignedDriverID = ""
		s.vehicleRepo.Update(vehicle)
	}
	
	driver, _ := s.driverRepo.GetByID(trip.DriverID)
	if driver != nil {
		driver.Status = AVAILABLE_DRIVER
		s.driverRepo.Update(driver)
	}
	
	return nil
}

// calculateDistance calculates distance between two locations
func (s *FleetService) calculateDistance(loc1, loc2 Location) float64 {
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

// GetVehicleStatus returns current vehicle status
func (s *FleetService) GetVehicleStatus(vehicleID string) (*Vehicle, *Trip, error) {
	vehicle, err := s.vehicleRepo.GetByID(vehicleID)
	if err != nil {
		return nil, nil, err
	}
	
	trip := s.tripRepo.GetActiveByVehicle(vehicleID)
	
	return vehicle, trip, nil
}

// GetTripHistory returns trip history
func (s *FleetService) GetTripHistory(
	vehicleID string,
	startDate, endDate time.Time,
) ([]*Trip, error) {
	return s.tripRepo.GetByVehicleAndDateRange(vehicleID, startDate, endDate), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type VehicleRepository interface {
	Create(vehicle *Vehicle) error
	GetByID(id string) (*Vehicle, error)
	GetAll() []*Vehicle
	Update(vehicle *Vehicle) error
}

type DriverRepository interface {
	Create(driver *Driver) error
	GetByID(id string) (*Driver, error)
	GetAll() []*Driver
	Update(driver *Driver) error
}

type TripRepository interface {
	Create(trip *Trip) error
	GetByID(id string) (*Trip, error)
	GetActiveByVehicle(vehicleID string) *Trip
	GetByVehicleAndDateRange(vehicleID string, start, end time.Time) []*Trip
	Update(trip *Trip) error
}

type LocationRepository interface {
	Create(update *LocationUpdate) error
	GetByVehicleID(vehicleID string, limit int) []*LocationUpdate
}
```

---

## 🎯 Interview Presentation Tips

1. **Real-time Tracking**: "I update vehicle locations and maintain history"
2. **Trip Management**: "I track trips from start to completion"
3. **Distance Calculation**: "I use Haversine formula for distance"
4. **Status Management**: "I track vehicle and driver status"

---

## 💡 Key Design Decisions

- **Location Updates**: Maintain location history
- **Trip Tracking**: Track complete trip lifecycle
- **Distance Calculation**: Use Haversine formula
- **Status Coordination**: Sync vehicle and driver status
