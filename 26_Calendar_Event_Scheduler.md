# 📅 Calendar and Event Scheduler System - LLD Interview Solution

## 📋 Problem Statement

Design a calendar and event scheduler where users can:
- Create events
- Invite participants
- Handle conflicts
- Set reminders
- Recurring events

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Event types? (Meeting, reminder, task)
2. Recurring events? (Daily, weekly, monthly)
3. Timezone handling?
4. Conflict detection?
5. Reminder notifications?

**Functional Requirements:**
- Create event
- Invite participants
- Check conflicts
- Set reminders
- Create recurring events
- View calendar

**Non-Functional:**
- Fast conflict detection
- Handle timezones
- Real-time updates

---

### Step 2: Entity Design

**Entities:**

1. **Event**
   - ID, UserID, Title, Description, StartTime, EndTime, Location, RecurrenceRule

2. **EventParticipant**
   - ID, EventID, UserID, Status

3. **Reminder**
   - ID, EventID, ReminderTime, IsSent

**Enums:**
- ParticipantStatus: ACCEPTED, DECLINED, TENTATIVE, PENDING
- RecurrenceType: DAILY, WEEKLY, MONTHLY, YEARLY, NONE

---

### Step 3: Service & Pattern Design

**Main Service: CalendarService**

**Key Methods:**
- `CreateEvent(userID, title, startTime, endTime)` - Create event
- `InviteParticipants(eventID, userIDs)` - Invite
- `CheckConflicts(userID, startTime, endTime)` - Check conflicts
- `SetReminder(eventID, reminderTime)` - Set reminder
- `CreateRecurringEvent(event, recurrenceRule)` - Create recurring
- `GetCalendar(userID, startDate, endDate)` - Get calendar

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

type ParticipantStatus string

const (
	ACCEPTED  ParticipantStatus = "ACCEPTED"
	DECLINED  ParticipantStatus = "DECLINED"
	TENTATIVE ParticipantStatus = "TENTATIVE"
	PENDING   ParticipantStatus = "PENDING"
)

type RecurrenceType string

const (
	DAILY   RecurrenceType = "DAILY"
	WEEKLY  RecurrenceType = "WEEKLY"
	MONTHLY RecurrenceType = "MONTHLY"
	YEARLY  RecurrenceType = "YEARLY"
	NONE    RecurrenceType = "NONE"
)

type Event struct {
	ID            string
	UserID        string
	Title         string
	Description   string
	StartTime     time.Time
	EndTime       time.Time
	Location      string
	RecurrenceType RecurrenceType
	RecurrenceEnd  *time.Time
}

type EventParticipant struct {
	ID       string
	EventID  string
	UserID   string
	Status   ParticipantStatus
}

type Reminder struct {
	ID          string
	EventID     string
	ReminderTime time.Time
	IsSent      bool
}

type CalendarService struct {
	eventRepo      EventRepository
	participantRepo ParticipantRepository
	reminderRepo   ReminderRepository
	
	mu sync.Mutex
}

func NewCalendarService(
	eventRepo EventRepository,
	participantRepo ParticipantRepository,
	reminderRepo ReminderRepository,
) *CalendarService {
	return &CalendarService{
		eventRepo:      eventRepo,
		participantRepo: participantRepo,
		reminderRepo:   reminderRepo,
	}
}

// CreateEvent creates a new event
func (s *CalendarService) CreateEvent(
	userID, title, description string,
	startTime, endTime time.Time,
	location string,
) (*Event, error) {
	if startTime.After(endTime) {
		return nil, errors.New("start time must be before end time")
	}
	
	event := &Event{
		ID:          generateID(),
		UserID:      userID,
		Title:       title,
		Description: description,
		StartTime:   startTime,
		EndTime:     endTime,
		Location:    location,
		RecurrenceType: NONE,
	}
	
	if err := s.eventRepo.Create(event); err != nil {
		return nil, err
	}
	
	// Add creator as participant
	participant := &EventParticipant{
		ID:      generateID(),
		EventID: event.ID,
		UserID:  userID,
		Status:  ACCEPTED,
	}
	s.participantRepo.Create(participant)
	
	return event, nil
}

// CheckConflicts checks for time conflicts
func (s *CalendarService) CheckConflicts(
	userID string,
	startTime, endTime time.Time,
) ([]*Event, error) {
	events := s.eventRepo.GetByUserAndTimeRange(userID, startTime, endTime)
	
	conflicts := []*Event{}
	for _, event := range events {
		if s.isTimeOverlap(startTime, endTime, event.StartTime, event.EndTime) {
			conflicts = append(conflicts, event)
		}
	}
	
	return conflicts, nil
}

// isTimeOverlap checks if two time ranges overlap
func (s *CalendarService) isTimeOverlap(
	start1, end1, start2, end2 time.Time,
) bool {
	return start1.Before(end2) && end1.After(start2)
}

// InviteParticipants invites users to event
func (s *CalendarService) InviteParticipants(eventID string, userIDs []string) error {
	for _, userID := range userIDs {
		participant := &EventParticipant{
			ID:      generateID(),
			EventID: eventID,
			UserID:  userID,
			Status:  PENDING,
		}
		
		if err := s.participantRepo.Create(participant); err != nil {
			return err
		}
	}
	
	return nil
}

// SetReminder sets a reminder for event
func (s *CalendarService) SetReminder(eventID string, reminderTime time.Time) error {
	event, err := s.eventRepo.GetByID(eventID)
	if err != nil {
		return err
	}
	
	if reminderTime.After(event.StartTime) {
		return errors.New("reminder time must be before event start")
	}
	
	reminder := &Reminder{
		ID:          generateID(),
		EventID:     eventID,
		ReminderTime: reminderTime,
		IsSent:      false,
	}
	
	return s.reminderRepo.Create(reminder)
}

// CreateRecurringEvent creates recurring events
func (s *CalendarService) CreateRecurringEvent(
	event *Event,
	recurrenceType RecurrenceType,
	recurrenceEnd *time.Time,
) error {
	event.RecurrenceType = recurrenceType
	event.RecurrenceEnd = recurrenceEnd
	
	if err := s.eventRepo.Create(event); err != nil {
		return err
	}
	
	// Generate recurring instances
	instances := s.generateRecurringInstances(event, recurrenceType, recurrenceEnd)
	
	for _, instance := range instances {
		s.eventRepo.Create(instance)
	}
	
	return nil
}

// generateRecurringInstances generates recurring event instances
func (s *CalendarService) generateRecurringInstances(
	event *Event,
	recurrenceType RecurrenceType,
	endDate *time.Time,
) []*Event {
	instances := []*Event{}
	current := event.StartTime
	
	if endDate == nil {
		// Default: 1 year
		yearEnd := event.StartTime.AddDate(1, 0, 0)
		endDate = &yearEnd
	}
	
	for current.Before(*endDate) {
		var next time.Time
		
		switch recurrenceType {
		case DAILY:
			next = current.AddDate(0, 0, 1)
		case WEEKLY:
			next = current.AddDate(0, 0, 7)
		case MONTHLY:
			next = current.AddDate(0, 1, 0)
		case YEARLY:
			next = current.AddDate(1, 0, 0)
		default:
			return instances
		}
		
		if next.After(*endDate) {
			break
		}
		
		duration := event.EndTime.Sub(event.StartTime)
		instance := &Event{
			ID:            generateID(),
			UserID:        event.UserID,
			Title:         event.Title,
			Description:   event.Description,
			StartTime:     next,
			EndTime:       next.Add(duration),
			Location:      event.Location,
			RecurrenceType: recurrenceType,
		}
		
		instances = append(instances, instance)
		current = next
	}
	
	return instances
}

// GetCalendar returns events for a date range
func (s *CalendarService) GetCalendar(
	userID string,
	startDate, endDate time.Time,
) ([]*Event, error) {
	return s.eventRepo.GetByUserAndTimeRange(userID, startDate, endDate), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type EventRepository interface {
	Create(event *Event) error
	GetByID(id string) (*Event, error)
	GetByUserAndTimeRange(userID string, start, end time.Time) []*Event
	Update(event *Event) error
}

type ParticipantRepository interface {
	Create(participant *EventParticipant) error
	GetByEventID(eventID string) []*EventParticipant
	Update(participant *EventParticipant) error
}

type ReminderRepository interface {
	Create(reminder *Reminder) error
	GetPendingReminders() []*Reminder
	Update(reminder *Reminder) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Conflict Detection**: "I check for time overlaps when creating events"
2. **Recurring Events**: "I generate instances based on recurrence type"
3. **Timezone Handling**: "I store times in UTC and convert for display"
4. **Reminders**: "I track reminder status and send notifications"

---

## 💡 Key Design Decisions

- **Time Overlap Detection**: Check if time ranges overlap
- **Recurring Events**: Generate instances based on pattern
- **Participant Management**: Track invitation status
- **Reminder System**: Schedule reminders before events
