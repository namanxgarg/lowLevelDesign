# 📡 IoT Sensor Data Collection System - LLD Interview Solution

## 📋 Problem Statement

Design an IoT sensor data collection system where:
- Collect data from sensors
- Store time-series data
- Query historical data
- Set alerts/thresholds
- Aggregate data

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Data frequency? (Real-time, batch)
2. Data retention?
3. Alert types?
4. Aggregation needs?
5. Sensor types?

**Functional Requirements:**
- Collect sensor data
- Store data
- Query data
- Set alerts
- Aggregate data

**Non-Functional:**
- Handle high volume
- Fast queries
- Efficient storage

---

### Step 2: Entity Design

**Entities:**

1. **Sensor**
   - ID, DeviceID, Type, Location, Status, CreatedAt

2. **SensorData**
   - ID, SensorID, Value, Timestamp, Metadata

3. **Alert**
   - ID, SensorID, Threshold, Condition, IsActive

4. **AlertTrigger**
   - ID, AlertID, SensorID, Value, TriggeredAt, Status

**Enums:**
- SensorType: TEMPERATURE, HUMIDITY, PRESSURE, MOTION
- SensorStatus: ACTIVE, INACTIVE, ERROR
- AlertCondition: GREATER_THAN, LESS_THAN, EQUALS
- AlertStatus: TRIGGERED, RESOLVED

---

### Step 3: Service & Pattern Design

**Main Service: SensorService**

**Key Methods:**
- `CollectData(sensorID, value, timestamp)` - Collect
- `QueryData(sensorID, startTime, endTime)` - Query
- `SetAlert(sensorID, threshold, condition)` - Set alert
- `GetAggregatedData(sensorID, startTime, endTime, aggregation)` - Aggregate
- `CheckAlerts(sensorID, value)` - Check alerts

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

type SensorType string

const (
	TEMPERATURE SensorType = "TEMPERATURE"
	HUMIDITY    SensorType = "HUMIDITY"
	PRESSURE    SensorType = "PRESSURE"
	MOTION      SensorType = "MOTION"
)

type SensorStatus string

const (
	ACTIVE   SensorStatus = "ACTIVE"
	INACTIVE SensorStatus = "INACTIVE"
	ERROR    SensorStatus = "ERROR"
)

type AlertCondition string

const (
	GREATER_THAN AlertCondition = "GREATER_THAN"
	LESS_THAN    AlertCondition = "LESS_THAN"
	EQUALS       AlertCondition = "EQUALS"
)

type AlertStatus string

const (
	TRIGGERED AlertStatus = "TRIGGERED"
	RESOLVED  AlertStatus = "RESOLVED"
)

type Sensor struct {
	ID        string
	DeviceID  string
	Type      SensorType
	Location  string
	Status    SensorStatus
	CreatedAt time.Time
}

type SensorData struct {
	ID        string
	SensorID  string
	Value     float64
	Timestamp time.Time
	Metadata  map[string]interface{}
}

type Alert struct {
	ID        string
	SensorID  string
	Threshold float64
	Condition AlertCondition
	IsActive  bool
	CreatedAt time.Time
}

type AlertTrigger struct {
	ID         string
	AlertID    string
	SensorID   string
	Value      float64
	TriggeredAt time.Time
	Status     AlertStatus
}

type SensorService struct {
	sensorRepo     SensorRepository
	dataRepo       DataRepository
	alertRepo      AlertRepository
	triggerRepo    TriggerRepository
	
	mu sync.Mutex
}

func NewSensorService(
	sensorRepo SensorRepository,
	dataRepo DataRepository,
	alertRepo AlertRepository,
	triggerRepo TriggerRepository,
) *SensorService {
	return &SensorService{
		sensorRepo:  sensorRepo,
		dataRepo:    dataRepo,
		alertRepo:   alertRepo,
		triggerRepo: triggerRepo,
	}
}

// CollectData collects sensor data
func (s *SensorService) CollectData(
	sensorID string,
	value float64,
	timestamp time.Time,
	metadata map[string]interface{},
) error {
	sensor, err := s.sensorRepo.GetByID(sensorID)
	if err != nil {
		return err
	}
	
	if sensor.Status != ACTIVE {
		return errors.New("sensor is not active")
	}
	
	data := &SensorData{
		ID:        generateID(),
		SensorID:  sensorID,
		Value:     value,
		Timestamp: timestamp,
		Metadata:  metadata,
	}
	
	if err := s.dataRepo.Create(data); err != nil {
		return err
	}
	
	// Check alerts
	s.checkAlerts(sensorID, value)
	
	return nil
}

// checkAlerts checks if value triggers any alerts
func (s *SensorService) checkAlerts(sensorID string, value float64) {
	alerts := s.alertRepo.GetActiveBySensorID(sensorID)
	
	for _, alert := range alerts {
		triggered := false
		
		switch alert.Condition {
		case GREATER_THAN:
			triggered = value > alert.Threshold
		case LESS_THAN:
			triggered = value < alert.Threshold
		case EQUALS:
			triggered = value == alert.Threshold
		}
		
		if triggered {
			// Check if already triggered recently
			recentTrigger := s.triggerRepo.GetRecentByAlert(alert.ID, 5*time.Minute)
			if recentTrigger == nil {
				trigger := &AlertTrigger{
					ID:         generateID(),
					AlertID:    alert.ID,
					SensorID:   sensorID,
					Value:      value,
					TriggeredAt: time.Now(),
					Status:     TRIGGERED,
				}
				s.triggerRepo.Create(trigger)
				
				// In production, send notification
				// sendAlertNotification(alert, value)
			}
		}
	}
}

// QueryData queries sensor data
func (s *SensorService) QueryData(
	sensorID string,
	startTime, endTime time.Time,
	limit int,
) ([]*SensorData, error) {
	return s.dataRepo.GetBySensorAndTimeRange(sensorID, startTime, endTime, limit), nil
}

// SetAlert sets an alert for sensor
func (s *SensorService) SetAlert(
	sensorID string,
	threshold float64,
	condition AlertCondition,
) (*Alert, error) {
	alert := &Alert{
		ID:        generateID(),
		SensorID:  sensorID,
		Threshold: threshold,
		Condition: condition,
		IsActive:  true,
		CreatedAt: time.Now(),
	}
	
	return alert, s.alertRepo.Create(alert)
}

// GetAggregatedData returns aggregated data
func (s *SensorService) GetAggregatedData(
	sensorID string,
	startTime, endTime time.Time,
	aggregation string, // "avg", "min", "max", "sum"
) (float64, error) {
	data := s.dataRepo.GetBySensorAndTimeRange(sensorID, startTime, endTime, 10000)
	
	if len(data) == 0 {
		return 0, errors.New("no data found")
	}
	
	switch aggregation {
	case "avg":
		sum := 0.0
		for _, d := range data {
			sum += d.Value
		}
		return sum / float64(len(data)), nil
	case "min":
		min := data[0].Value
		for _, d := range data {
			if d.Value < min {
				min = d.Value
			}
		}
		return min, nil
	case "max":
		max := data[0].Value
		for _, d := range data {
			if d.Value > max {
				max = d.Value
			}
		}
		return max, nil
	case "sum":
		sum := 0.0
		for _, d := range data {
			sum += d.Value
		}
		return sum, nil
	default:
		return 0, errors.New("invalid aggregation")
	}
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type SensorRepository interface {
	Create(sensor *Sensor) error
	GetByID(id string) (*Sensor, error)
	GetByDeviceID(deviceID string) []*Sensor
	Update(sensor *Sensor) error
}

type DataRepository interface {
	Create(data *SensorData) error
	GetBySensorAndTimeRange(sensorID string, start, end time.Time, limit int) []*SensorData
}

type AlertRepository interface {
	Create(alert *Alert) error
	GetActiveBySensorID(sensorID string) []*Alert
	Update(alert *Alert) error
}

type TriggerRepository interface {
	Create(trigger *AlertTrigger) error
	GetRecentByAlert(alertID string, duration time.Duration) *AlertTrigger
	GetBySensorID(sensorID string) []*AlertTrigger
}
```

---

## 🎯 Interview Presentation Tips

1. **Data Collection**: "I collect and store time-series data efficiently"
2. **Alert System**: "I check alerts on each data point and prevent duplicate triggers"
3. **Aggregation**: "I support multiple aggregation functions (avg, min, max, sum)"
4. **Time-Series Queries**: "I query data by time range"

---

## 💡 Key Design Decisions

- **Time-Series Storage**: Optimize for time-based queries
- **Alert Triggering**: Check on data collection
- **Duplicate Prevention**: Prevent duplicate alerts within time window
- **Aggregation Support**: Multiple aggregation functions
