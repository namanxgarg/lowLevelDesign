# 📦 Courier Package Tracking System - LLD Interview Solution

## 📋 Problem Statement

Design a courier package tracking system where:
- Create shipments
- Track package location
- Update delivery status
- Estimate delivery time
- Handle multiple carriers

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Tracking granularity? (City, facility, in-transit)
2. Real-time updates?
3. Multiple carriers?
4. Delivery estimates?
5. Proof of delivery?

**Functional Requirements:**
- Create shipment
- Track package
- Update location
- Update status
- Estimate delivery
- Get tracking history

**Non-Functional:**
- Real-time tracking
- Handle high volume

---

### Step 2: Entity Design

**Entities:**

1. **Shipment**
   - ID, TrackingNumber, SenderID, ReceiverID, Origin, Destination, Status, CreatedAt

2. **TrackingEvent**
   - ID, ShipmentID, Location, Status, Timestamp, Description

3. **Carrier**
   - ID, Name, APIEndpoint

**Enums:**
- ShipmentStatus: CREATED, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, EXCEPTION

---

### Step 3: Service & Pattern Design

**Main Service: TrackingService**

**Key Methods:**
- `CreateShipment(senderID, receiverID, origin, destination)` - Create
- `TrackPackage(trackingNumber)` - Track
- `UpdateLocation(shipmentID, location, status)` - Update
- `GetTrackingHistory(trackingNumber)` - Get history
- `EstimateDelivery(shipmentID)` - Estimate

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

type ShipmentStatus string

const (
	CREATED         ShipmentStatus = "CREATED"
	IN_TRANSIT      ShipmentStatus = "IN_TRANSIT"
	OUT_FOR_DELIVERY ShipmentStatus = "OUT_FOR_DELIVERY"
	DELIVERED       ShipmentStatus = "DELIVERED"
	EXCEPTION       ShipmentStatus = "EXCEPTION"
)

type Shipment struct {
	ID             string
	TrackingNumber string
	SenderID       string
	ReceiverID     string
	Origin         string
	Destination    string
	Status         ShipmentStatus
	CarrierID      string
	CreatedAt      time.Time
}

type TrackingEvent struct {
	ID          string
	ShipmentID  string
	Location    string
	Status      ShipmentStatus
	Timestamp   time.Time
	Description string
}

type Carrier struct {
	ID          string
	Name        string
	APIEndpoint string
}

type TrackingService struct {
	shipmentRepo    ShipmentRepository
	trackingRepo   TrackingRepository
	carrierRepo    CarrierRepository
	
	trackingNumberCounter int
	mu                    sync.Mutex
}

func NewTrackingService(
	shipmentRepo ShipmentRepository,
	trackingRepo TrackingRepository,
	carrierRepo CarrierRepository,
) *TrackingService {
	return &TrackingService{
		shipmentRepo:          shipmentRepo,
		trackingRepo:          trackingRepo,
		carrierRepo:           carrierRepo,
		trackingNumberCounter: 1000000,
	}
}

// CreateShipment creates a new shipment
func (s *TrackingService) CreateShipment(
	senderID, receiverID, origin, destination, carrierID string,
) (*Shipment, error) {
	s.mu.Lock()
	trackingNumber := fmt.Sprintf("TRK%d", s.trackingNumberCounter)
	s.trackingNumberCounter++
	s.mu.Unlock()
	
	shipment := &Shipment{
		ID:             generateID(),
		TrackingNumber: trackingNumber,
		SenderID:       senderID,
		ReceiverID:     receiverID,
		Origin:         origin,
		Destination:    destination,
		Status:         CREATED,
		CarrierID:      carrierID,
		CreatedAt:      time.Now(),
	}
	
	if err := s.shipmentRepo.Create(shipment); err != nil {
		return nil, err
	}
	
	// Create initial tracking event
	event := &TrackingEvent{
		ID:          generateID(),
		ShipmentID:  shipment.ID,
		Location:    origin,
		Status:      CREATED,
		Timestamp:   time.Now(),
		Description: "Shipment created",
	}
	
	s.trackingRepo.Create(event)
	
	return shipment, nil
}

// TrackPackage tracks a package by tracking number
func (s *TrackingService) TrackPackage(trackingNumber string) (*Shipment, []*TrackingEvent, error) {
	shipment := s.shipmentRepo.GetByTrackingNumber(trackingNumber)
	if shipment == nil {
		return nil, nil, errors.New("shipment not found")
	}
	
	events := s.trackingRepo.GetByShipmentID(shipment.ID)
	
	return shipment, events, nil
}

// UpdateLocation updates package location and status
func (s *TrackingService) UpdateLocation(
	shipmentID, location string,
	status ShipmentStatus,
	description string,
) error {
	shipment, err := s.shipmentRepo.GetByID(shipmentID)
	if err != nil {
		return err
	}
	
	// Validate status transition
	if !s.isValidStatusTransition(shipment.Status, status) {
		return errors.New("invalid status transition")
	}
	
	shipment.Status = status
	if err := s.shipmentRepo.Update(shipment); err != nil {
		return err
	}
	
	// Create tracking event
	event := &TrackingEvent{
		ID:          generateID(),
		ShipmentID:  shipmentID,
		Location:    location,
		Status:      status,
		Timestamp:   time.Now(),
		Description: description,
	}
	
	return s.trackingRepo.Create(event)
}

// isValidStatusTransition validates status transition
func (s *TrackingService) isValidStatusTransition(current, new ShipmentStatus) bool {
	validTransitions := map[ShipmentStatus][]ShipmentStatus{
		CREATED:          {IN_TRANSIT, EXCEPTION},
		IN_TRANSIT:       {OUT_FOR_DELIVERY, EXCEPTION},
		OUT_FOR_DELIVERY: {DELIVERED, EXCEPTION},
		DELIVERED:        {},
		EXCEPTION:        {IN_TRANSIT},
	}
	
	allowed, exists := validTransitions[current]
	if !exists {
		return false
	}
	
	for _, status := range allowed {
		if status == new {
			return true
		}
	}
	
	return false
}

// GetTrackingHistory returns tracking history
func (s *TrackingService) GetTrackingHistory(trackingNumber string) ([]*TrackingEvent, error) {
	shipment := s.shipmentRepo.GetByTrackingNumber(trackingNumber)
	if shipment == nil {
		return nil, errors.New("shipment not found")
	}
	
	return s.trackingRepo.GetByShipmentID(shipment.ID), nil
}

// EstimateDelivery estimates delivery time
func (s *TrackingService) EstimateDelivery(shipmentID string) (*time.Time, error) {
	shipment, err := s.shipmentRepo.GetByID(shipmentID)
	if err != nil {
		return nil, err
	}
	
	events := s.trackingRepo.GetByShipmentID(shipmentID)
	if len(events) == 0 {
		return nil, errors.New("no tracking events")
	}
	
	// Simple estimation: average time between events
	if len(events) < 2 {
		// Default: 3-5 days
		estimated := time.Now().Add(4 * 24 * time.Hour)
		return &estimated, nil
	}
	
	// Calculate average time between events
	totalDuration := events[len(events)-1].Timestamp.Sub(events[0].Timestamp)
	avgDuration := totalDuration / time.Duration(len(events)-1)
	
	estimated := time.Now().Add(avgDuration * 2) // Estimate remaining time
	return &estimated, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ShipmentRepository interface {
	Create(shipment *Shipment) error
	GetByID(id string) (*Shipment, error)
	GetByTrackingNumber(trackingNumber string) *Shipment
	Update(shipment *Shipment) error
}

type TrackingRepository interface {
	Create(event *TrackingEvent) error
	GetByShipmentID(shipmentID string) []*TrackingEvent
}

type CarrierRepository interface {
	GetByID(id string) (*Carrier, error)
	GetAll() []*Carrier
}
```

---

## 🎯 Interview Presentation Tips

1. **Tracking Number**: "I generate unique sequential tracking numbers"
2. **Status Machine**: "I enforce valid status transitions"
3. **Event History**: "I maintain complete tracking event history"
4. **Delivery Estimation**: "I estimate based on historical event timing"

---

## 💡 Key Design Decisions

- **Unique Tracking Numbers**: Sequential generation
- **Status Transitions**: Enforce valid state changes
- **Event History**: Complete audit trail
- **Delivery Estimation**: Time-based estimation algorithm
