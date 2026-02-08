# 📊 Distributed Logging and Monitoring System - LLD Interview Solution

## 📋 Problem Statement

Design a distributed logging system where:
- Collect logs from multiple services
- Store logs efficiently
- Search logs
- Set up alerts
- Aggregate metrics

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Log levels? (INFO, WARN, ERROR)
2. Log retention?
3. Search capabilities?
4. Alert conditions?
5. Real-time vs batch?

**Functional Requirements:**
- Ingest logs
- Search logs
- Set alerts
- Aggregate metrics
- Get log statistics

**Non-Functional:**
- Handle high volume
- Fast search
- Efficient storage

---

### Step 2: Entity Design

**Entities:**

1. **LogEntry**
   - ID, ServiceID, Level, Message, Timestamp, Metadata

2. **AlertRule**
   - ID, ServiceID, Condition, Threshold, IsActive

3. **Metric**
   - ID, ServiceID, Name, Value, Timestamp

**Enums:**
- LogLevel: DEBUG, INFO, WARN, ERROR, FATAL

---

### Step 3: Service & Pattern Design

**Main Service: LoggingService**

**Key Methods:**
- `IngestLog(serviceID, level, message, metadata)` - Ingest
- `SearchLogs(query, filters, limit, offset)` - Search
- `SetAlertRule(serviceID, condition, threshold)` - Set alert
- `GetMetrics(serviceID, startTime, endTime)` - Get metrics
- `AggregateLogs(serviceID, startTime, endTime, aggregation)` - Aggregate

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"strings"
	"sync"
	"time"
)

type LogLevel string

const (
	DEBUG LogLevel = "DEBUG"
	INFO  LogLevel = "INFO"
	WARN  LogLevel = "WARN"
	ERROR LogLevel = "ERROR"
	FATAL LogLevel = "FATAL"
)

type LogEntry struct {
	ID        string
	ServiceID string
	Level     LogLevel
	Message   string
	Timestamp time.Time
	Metadata  map[string]interface{}
}

type AlertRule struct {
	ID        string
	ServiceID string
	Condition string // e.g., "error_count > 10"
	Threshold int
	IsActive  bool
	CreatedAt time.Time
}

type Metric struct {
	ID        string
	ServiceID string
	Name      string
	Value     float64
	Timestamp time.Time
}

type LoggingService struct {
	logRepo    LogRepository
	alertRepo  AlertRepository
	metricRepo MetricRepository
	
	// In-memory buffer for batching
	logBuffer  []*LogEntry
	bufferSize int
	mu         sync.Mutex
}

func NewLoggingService(
	logRepo LogRepository,
	alertRepo AlertRepository,
	metricRepo MetricRepository,
) *LoggingService {
	service := &LoggingService{
		logRepo:    logRepo,
		alertRepo:  alertRepo,
		metricRepo: metricRepo,
		logBuffer:  make([]*LogEntry, 0),
		bufferSize: 100,
	}
	
	// Start background flush
	go service.flushBuffer()
	
	return service
}

// IngestLog ingests a log entry
func (s *LoggingService) IngestLog(
	serviceID string,
	level LogLevel,
	message string,
	metadata map[string]interface{},
) error {
	logEntry := &LogEntry{
		ID:        generateID(),
		ServiceID: serviceID,
		Level:     level,
		Message:   message,
		Timestamp: time.Now(),
		Metadata:  metadata,
	}
	
	s.mu.Lock()
	s.logBuffer = append(s.logBuffer, logEntry)
	shouldFlush := len(s.logBuffer) >= s.bufferSize
	s.mu.Unlock()
	
	if shouldFlush {
		s.flushBuffer()
	}
	
	// Check alerts
	s.checkAlerts(serviceID, level)
	
	// Update metrics
	s.updateMetrics(serviceID, level)
	
	return nil
}

// flushBuffer flushes buffered logs
func (s *LoggingService) flushBuffer() {
	s.mu.Lock()
	if len(s.logBuffer) == 0 {
		s.mu.Unlock()
		return
	}
	
	logs := make([]*LogEntry, len(s.logBuffer))
	copy(logs, s.logBuffer)
	s.logBuffer = s.logBuffer[:0]
	s.mu.Unlock()
	
	// Batch insert
	for _, log := range logs {
		s.logRepo.Create(log)
	}
}

// checkAlerts checks if log triggers alerts
func (s *LoggingService) checkAlerts(serviceID string, level LogLevel) {
	if level != ERROR && level != FATAL {
		return
	}
	
	alerts := s.alertRepo.GetActiveByServiceID(serviceID)
	
	// Count errors in last minute
	errorCount := s.logRepo.CountByServiceAndLevel(
		serviceID,
		ERROR,
		time.Now().Add(-1*time.Minute),
		time.Now(),
	)
	
	for _, alert := range alerts {
		if errorCount >= alert.Threshold {
			// Trigger alert
			// In production, send notification
			// sendAlert(alert, errorCount)
		}
	}
}

// updateMetrics updates metrics
func (s *LoggingService) updateMetrics(serviceID string, level LogLevel) {
	metricName := fmt.Sprintf("log_count_%s", strings.ToLower(string(level)))
	
	metric := &Metric{
		ID:        generateID(),
		ServiceID: serviceID,
		Name:      metricName,
		Value:     1,
		Timestamp: time.Now(),
	}
	
	s.metricRepo.Create(metric)
}

// SearchLogs searches logs
func (s *LoggingService) SearchLogs(
	query string,
	filters map[string]interface{},
	limit, offset int,
) ([]*LogEntry, error) {
	// Flush buffer first
	s.flushBuffer()
	
	allLogs := s.logRepo.GetAll(limit * 2)
	
	results := []*LogEntry{}
	queryLower := strings.ToLower(query)
	
	for _, log := range allLogs {
		// Text search
		if query != "" {
			if !strings.Contains(strings.ToLower(log.Message), queryLower) {
				continue
			}
		}
		
		// Apply filters
		if serviceID, ok := filters["serviceID"].(string); ok {
			if log.ServiceID != serviceID {
				continue
			}
		}
		
		if level, ok := filters["level"].(LogLevel); ok {
			if log.Level != level {
				continue
			}
		}
		
		if startTime, ok := filters["startTime"].(time.Time); ok {
			if log.Timestamp.Before(startTime) {
				continue
			}
		}
		
		if endTime, ok := filters["endTime"].(time.Time); ok {
			if log.Timestamp.After(endTime) {
				continue
			}
		}
		
		results = append(results, log)
	}
	
	// Paginate
	start := offset
	end := offset + limit
	if start > len(results) {
		return []*LogEntry{}, nil
	}
	if end > len(results) {
		end = len(results)
	}
	
	return results[start:end], nil
}

// SetAlertRule sets an alert rule
func (s *LoggingService) SetAlertRule(
	serviceID string,
	condition string,
	threshold int,
) (*AlertRule, error) {
	alert := &AlertRule{
		ID:        generateID(),
		ServiceID: serviceID,
		Condition: condition,
		Threshold: threshold,
		IsActive:  true,
		CreatedAt: time.Now(),
	}
	
	return alert, s.alertRepo.Create(alert)
}

// GetMetrics returns metrics
func (s *LoggingService) GetMetrics(
	serviceID string,
	startTime, endTime time.Time,
) ([]*Metric, error) {
	return s.metricRepo.GetByServiceAndTimeRange(serviceID, startTime, endTime), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type LogRepository interface {
	Create(log *LogEntry) error
	GetAll(limit int) []*LogEntry
	CountByServiceAndLevel(serviceID string, level LogLevel, start, end time.Time) int
}

type AlertRepository interface {
	Create(alert *AlertRule) error
	GetActiveByServiceID(serviceID string) []*AlertRule
	Update(alert *AlertRule) error
}

type MetricRepository interface {
	Create(metric *Metric) error
	GetByServiceAndTimeRange(serviceID string, start, end time.Time) []*Metric
}
```

---

## 🎯 Interview Presentation Tips

1. **Batching**: "I buffer logs and batch insert for efficiency"
2. **Alert System**: "I check error counts and trigger alerts"
3. **Metrics**: "I track metrics for each log level"
4. **Search**: "I support text search and multiple filters"

---

## 💡 Key Design Decisions

- **Batching**: Buffer logs for batch insertion
- **Alert Monitoring**: Monitor error rates
- **Metrics Tracking**: Track log counts by level
- **Flexible Search**: Support multiple search criteria
