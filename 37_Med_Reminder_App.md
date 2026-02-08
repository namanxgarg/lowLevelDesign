# 💊 Med Reminder App Plan - LLD Interview Solution

## 📋 Problem Statement

Design a medication reminder app where:
- Add medications
- Set reminder schedules
- Track medication intake
- Missed dose alerts
- Refill reminders

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Schedule types? (Daily, weekly, as needed)
2. Reminder frequency? (Once, multiple times per day)
3. Missed dose handling?
4. Refill tracking?
5. Multiple users?

**Functional Requirements:**
- Add medication
- Set schedule
- Log intake
- Get reminders
- Track missed doses
- Refill reminders

**Non-Functional:**
- Reliable reminders
- Timezone handling

---

### Step 2: Entity Design

**Entities:**

1. **Medication**
   - ID, UserID, Name, Dosage, Instructions, StockQuantity

2. **Schedule**
   - ID, MedicationID, Frequency, Times, Days, StartDate, EndDate

3. **Reminder**
   - ID, ScheduleID, ReminderTime, Status, CreatedAt

4. **IntakeLog**
   - ID, MedicationID, ScheduledTime, TakenTime, Status

**Enums:**
- Frequency: DAILY, WEEKLY, AS_NEEDED
- ReminderStatus: PENDING, SENT, ACKNOWLEDGED
- IntakeStatus: TAKEN, MISSED, SKIPPED

---

### Step 3: Service & Pattern Design

**Main Service: MedicationService**

**Key Methods:**
- `AddMedication(userID, name, dosage, instructions)` - Add
- `SetSchedule(medicationID, frequency, times, days)` - Set schedule
- `LogIntake(medicationID, scheduledTime)` - Log intake
- `GetReminders(userID, date)` - Get reminders
- `CheckMissedDoses(userID)` - Check missed
- `SetRefillReminder(medicationID, threshold)` - Refill reminder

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

type Frequency string

const (
	DAILY     Frequency = "DAILY"
	WEEKLY    Frequency = "WEEKLY"
	AS_NEEDED Frequency = "AS_NEEDED"
)

type ReminderStatus string

const (
	PENDING     ReminderStatus = "PENDING"
	SENT        ReminderStatus = "SENT"
	ACKNOWLEDGED ReminderStatus = "ACKNOWLEDGED"
)

type IntakeStatus string

const (
	TAKEN   IntakeStatus = "TAKEN"
	MISSED  IntakeStatus = "MISSED"
	SKIPPED IntakeStatus = "SKIPPED"
)

type Medication struct {
	ID            string
	UserID       string
	Name         string
	Dosage       string
	Instructions string
	StockQuantity int
}

type Schedule struct {
	ID          string
	MedicationID string
	Frequency   Frequency
	Times       []string // ["09:00", "21:00"]
	Days        []int    // [1,2,3,4,5,6,7] for days of week
	StartDate   time.Time
	EndDate     *time.Time
}

type Reminder struct {
	ID          string
	ScheduleID  string
	ReminderTime time.Time
	Status      ReminderStatus
	CreatedAt   time.Time
}

type IntakeLog struct {
	ID            string
	MedicationID string
	ScheduledTime time.Time
	TakenTime     *time.Time
	Status        IntakeStatus
}

type MedicationService struct {
	medicationRepo MedicationRepository
	scheduleRepo   ScheduleRepository
	reminderRepo  ReminderRepository
	logRepo       IntakeLogRepository
	
	mu sync.Mutex
}

func NewMedicationService(
	medicationRepo MedicationRepository,
	scheduleRepo ScheduleRepository,
	reminderRepo ReminderRepository,
	logRepo IntakeLogRepository,
) *MedicationService {
	return &MedicationService{
		medicationRepo: medicationRepo,
		scheduleRepo:   scheduleRepo,
		reminderRepo:  reminderRepo,
		logRepo:       logRepo,
	}
}

// AddMedication adds a medication
func (s *MedicationService) AddMedication(
	userID, name, dosage, instructions string,
	stockQuantity int,
) (*Medication, error) {
	medication := &Medication{
		ID:            generateID(),
		UserID:        userID,
		Name:          name,
		Dosage:        dosage,
		Instructions:  instructions,
		StockQuantity: stockQuantity,
	}
	
	return medication, s.medicationRepo.Create(medication)
}

// SetSchedule sets medication schedule
func (s *MedicationService) SetSchedule(
	medicationID string,
	frequency Frequency,
	times []string,
	days []int,
	startDate time.Time,
	endDate *time.Time,
) (*Schedule, error) {
	schedule := &Schedule{
		ID:          generateID(),
		MedicationID: medicationID,
		Frequency:   frequency,
		Times:       times,
		Days:        days,
		StartDate:   startDate,
		EndDate:     endDate,
	}
	
	if err := s.scheduleRepo.Create(schedule); err != nil {
		return nil, err
	}
	
	// Generate reminders
	s.generateReminders(schedule)
	
	return schedule, nil
}

// generateReminders generates reminders for schedule
func (s *MedicationService) generateReminders(schedule *Schedule) {
	now := time.Now()
	endDate := time.Now().AddDate(0, 0, 30) // Generate for next 30 days
	if schedule.EndDate != nil && schedule.EndDate.Before(endDate) {
		endDate = *schedule.EndDate
	}
	
	currentDate := schedule.StartDate
	if currentDate.Before(now) {
		currentDate = now
	}
	
	for currentDate.Before(endDate) {
		dayOfWeek := int(currentDate.Weekday())
		
		// Check if day is in schedule
		if s.isDayInSchedule(dayOfWeek, schedule.Days) {
			for _, timeStr := range schedule.Times {
				reminderTime := s.parseTime(currentDate, timeStr)
				
				if reminderTime.After(now) {
					reminder := &Reminder{
						ID:          generateID(),
						ScheduleID:  schedule.ID,
						ReminderTime: reminderTime,
						Status:      PENDING,
						CreatedAt:   time.Now(),
					}
					s.reminderRepo.Create(reminder)
				}
			}
		}
		
		currentDate = currentDate.AddDate(0, 0, 1)
	}
}

// isDayInSchedule checks if day is in schedule
func (s *MedicationService) isDayInSchedule(dayOfWeek int, days []int) bool {
	if len(days) == 0 {
		return true // All days
	}
	
	for _, day := range days {
		if day == dayOfWeek {
			return true
		}
	}
	
	return false
}

// parseTime parses time string and combines with date
func (s *MedicationService) parseTime(date time.Time, timeStr string) time.Time {
	// Parse "HH:MM" format
	hour := 0
	minute := 0
	fmt.Sscanf(timeStr, "%d:%d", &hour, &minute)
	
	return time.Date(
		date.Year(), date.Month(), date.Day(),
		hour, minute, 0, 0,
		date.Location(),
	)
}

// LogIntake logs medication intake
func (s *MedicationService) LogIntake(
	medicationID string,
	scheduledTime time.Time,
) (*IntakeLog, error) {
	now := time.Now()
	
	log := &IntakeLog{
		ID:            generateID(),
		MedicationID:  medicationID,
		ScheduledTime: scheduledTime,
		TakenTime:     &now,
		Status:        TAKEN,
	}
	
	if err := s.logRepo.Create(log); err != nil {
		return nil, err
	}
	
	// Mark reminder as acknowledged
	reminders := s.reminderRepo.GetByScheduleAndTime(scheduledTime)
	for _, reminder := range reminders {
		if reminder.ScheduleID == medicationID {
			reminder.Status = ACKNOWLEDGED
			s.reminderRepo.Update(reminder)
		}
	}
	
	return log, nil
}

// GetReminders returns reminders for a date
func (s *MedicationService) GetReminders(userID string, date time.Time) ([]*Reminder, error) {
	medications := s.medicationRepo.GetByUserID(userID)
	
	reminders := []*Reminder{}
	for _, med := range medications {
		schedules := s.scheduleRepo.GetByMedicationID(med.ID)
		for _, schedule := range schedules {
			dayReminders := s.reminderRepo.GetByScheduleAndDate(schedule.ID, date)
			reminders = append(reminders, dayReminders...)
		}
	}
	
	return reminders, nil
}

// CheckMissedDoses checks for missed doses
func (s *MedicationService) CheckMissedDoses(userID string) ([]*IntakeLog, error) {
	medications := s.medicationRepo.GetByUserID(userID)
	missed := []*IntakeLog{}
	
	now := time.Now()
	cutoff := now.Add(-24 * time.Hour)
	
	for _, med := range medications {
		schedules := s.scheduleRepo.GetByMedicationID(med.ID)
		for _, schedule := range schedules {
			reminders := s.reminderRepo.GetPendingBySchedule(schedule.ID)
			
			for _, reminder := range reminders {
				if reminder.ReminderTime.Before(cutoff) {
					// Check if logged
					log := s.logRepo.GetByMedicationAndTime(med.ID, reminder.ReminderTime)
					if log == nil {
						// Create missed log
						missedLog := &IntakeLog{
							ID:            generateID(),
							MedicationID:  med.ID,
							ScheduledTime: reminder.ReminderTime,
							Status:        MISSED,
						}
						s.logRepo.Create(missedLog)
						missed = append(missed, missedLog)
					}
				}
			}
		}
	}
	
	return missed, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type MedicationRepository interface {
	Create(medication *Medication) error
	GetByID(id string) (*Medication, error)
	GetByUserID(userID string) []*Medication
	Update(medication *Medication) error
}

type ScheduleRepository interface {
	Create(schedule *Schedule) error
	GetByMedicationID(medicationID string) []*Schedule
}

type ReminderRepository interface {
	Create(reminder *Reminder) error
	GetByScheduleAndTime(time time.Time) []*Reminder
	GetByScheduleAndDate(scheduleID string, date time.Time) []*Reminder
	GetPendingBySchedule(scheduleID string) []*Reminder
	Update(reminder *Reminder) error
}

type IntakeLogRepository interface {
	Create(log *IntakeLog) error
	GetByMedicationAndTime(medicationID string, time time.Time) *IntakeLog
	GetByMedicationID(medicationID string) []*IntakeLog
}
```

---

## 🎯 Interview Presentation Tips

1. **Schedule Generation**: "I generate reminders for next 30 days based on schedule"
2. **Missed Dose Detection**: "I check for unacknowledged reminders after 24 hours"
3. **Time Parsing**: "I parse time strings and combine with dates"
4. **Day Filtering**: "I filter reminders by days of week"

---

## 💡 Key Design Decisions

- **Reminder Generation**: Pre-generate reminders for efficiency
- **Missed Dose Detection**: Check for unacknowledged reminders
- **Schedule Flexibility**: Support multiple times per day and specific days
- **Intake Logging**: Track all medication intakes
