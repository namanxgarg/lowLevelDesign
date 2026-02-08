# 🏥 Doctor Appointment Booking System - LLD Interview Solution

## 📋 Problem Statement

Design a doctor appointment booking system where patients can:
- Search doctors by specialty, location
- View available time slots
- Book appointments
- Cancel/reschedule appointments

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. What's the appointment duration? (Fixed or variable?)
2. Can doctors set their own availability?
3. What about recurring appointments?
4. Cancellation policy? (24 hours notice?)
5. Can patients see multiple doctors in one visit?

**Functional Requirements:**
- Search doctors by specialty, location, name
- View doctor availability (time slots)
- Book appointment for a time slot
- Cancel appointment
- Reschedule appointment
- View appointment history

**Non-Functional:**
- Prevent double booking of time slots
- Handle timezone differences
- Fast availability check

---

### Step 2: Entity Design

**Entities:**

1. **Doctor**
   - ID, Name, Specialty, Location, Phone, Email, Experience

2. **Patient**
   - ID, Name, Phone, Email, DateOfBirth

3. **Appointment**
   - ID, DoctorID, PatientID, AppointmentDate, StartTime, EndTime, Status, Notes

4. **TimeSlot**
   - StartTime, EndTime, IsAvailable

5. **DoctorSchedule**
   - ID, DoctorID, DayOfWeek, StartTime, EndTime, IsAvailable

**Enums:**
- AppointmentStatus: SCHEDULED, COMPLETED, CANCELLED, NO_SHOW
- Specialty: CARDIOLOGY, DERMATOLOGY, ORTHOPEDICS, etc.
- DayOfWeek: MONDAY, TUESDAY, etc.

---

### Step 3: Service & Pattern Design

**Main Service: AppointmentService**

**Key Methods:**
- `SearchDoctors(specialty, location)` - Search doctors
- `GetAvailableSlots(doctorID, date)` - Get available time slots
- `BookAppointment(doctorID, patientID, date, time)` - Book appointment
- `CancelAppointment(appointmentID)` - Cancel appointment
- `RescheduleAppointment(appointmentID, newDate, newTime)` - Reschedule
- `GetAppointmentHistory(patientID)` - Get patient history

**Design Patterns:**
- **Repository Pattern**: Data access
- **Strategy Pattern**: Different scheduling strategies
- **Factory Pattern**: Time slot generation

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

type AppointmentStatus string

const (
	SCHEDULED AppointmentStatus = "SCHEDULED"
	COMPLETED AppointmentStatus = "COMPLETED"
	CANCELLED AppointmentStatus = "CANCELLED"
	NO_SHOW    AppointmentStatus = "NO_SHOW"
)

type Specialty string

const (
	CARDIOLOGY    Specialty = "CARDIOLOGY"
	DERMATOLOGY   Specialty = "DERMATOLOGY"
	ORTHOPEDICS   Specialty = "ORTHOPEDICS"
	PEDIATRICS    Specialty = "PEDIATRICS"
)

type DayOfWeek int

const (
	MONDAY DayOfWeek = iota
	TUESDAY
	WEDNESDAY
	THURSDAY
	FRIDAY
	SATURDAY
	SUNDAY
)

type Doctor struct {
	ID         string
	Name       string
	Specialty  Specialty
	Location   string
	Phone      string
	Email      string
	Experience int // years
}

type Patient struct {
	ID          string
	Name        string
	Phone       string
	Email       string
	DateOfBirth time.Time
}

type Appointment struct {
	ID             string
	DoctorID       string
	PatientID      string
	AppointmentDate time.Time
	StartTime      time.Time
	EndTime        time.Time
	Status         AppointmentStatus
	Notes          string
	CreatedAt      time.Time
}

type DoctorSchedule struct {
	ID         string
	DoctorID   string
	DayOfWeek  DayOfWeek
	StartTime  time.Time // Only time part used
	EndTime    time.Time // Only time part used
	IsAvailable bool
}

type AppointmentService struct {
	appointmentRepo AppointmentRepository
	doctorRepo      DoctorRepository
	patientRepo     PatientRepository
	scheduleRepo    ScheduleRepository
	
	// Lock per doctor per date for booking
	doctorDateLocks map[string]*sync.Mutex
	locksMutex      sync.Mutex
	
	// Default appointment duration
	appointmentDuration time.Duration
}

func NewAppointmentService(
	appointmentRepo AppointmentRepository,
	doctorRepo DoctorRepository,
	patientRepo PatientRepository,
	scheduleRepo ScheduleRepository,
) *AppointmentService {
	return &AppointmentService{
		appointmentRepo: appointmentRepo,
		doctorRepo:      doctorRepo,
		patientRepo:     patientRepo,
		scheduleRepo:    scheduleRepo,
		doctorDateLocks: make(map[string]*sync.Mutex),
		appointmentDuration: 30 * time.Minute, // Default 30 minutes
	}
}

func (s *AppointmentService) getDoctorDateLock(doctorID string, date time.Time) *sync.Mutex {
	key := fmt.Sprintf("%s-%s", doctorID, date.Format("2006-01-02"))
	
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.doctorDateLocks[key]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.doctorDateLocks[key] = lock
	return lock
}

// SearchDoctors searches doctors by specialty and location
func (s *AppointmentService) SearchDoctors(specialty Specialty, location string) []*Doctor {
	return s.doctorRepo.SearchBySpecialtyAndLocation(specialty, location)
}

// GetAvailableSlots returns available time slots for a doctor on a date
func (s *AppointmentService) GetAvailableSlots(doctorID string, date time.Time) ([]time.Time, error) {
	// Get doctor's schedule for the day of week
	dayOfWeek := DayOfWeek(date.Weekday())
	schedule := s.scheduleRepo.GetScheduleByDoctorAndDay(doctorID, dayOfWeek)
	
	if schedule == nil || !schedule.IsAvailable {
		return []time.Time{}, nil
	}
	
	// Get existing appointments for the date
	appointments := s.appointmentRepo.GetAppointmentsByDoctorAndDate(doctorID, date)
	
	// Generate time slots
	slots := s.generateTimeSlots(date, schedule.StartTime, schedule.EndTime)
	
	// Filter out booked slots
	availableSlots := []time.Time{}
	for _, slot := range slots {
		if s.isSlotAvailable(slot, appointments) {
			availableSlots = append(availableSlots, slot)
		}
	}
	
	return availableSlots, nil
}

// generateTimeSlots generates time slots for a day
func (s *AppointmentService) generateTimeSlots(
	date time.Time,
	startTime, endTime time.Time,
) []time.Time {
	slots := []time.Time{}
	
	// Combine date with start time
	start := time.Date(
		date.Year(), date.Month(), date.Day(),
		startTime.Hour(), startTime.Minute(), 0, 0,
		date.Location(),
	)
	
	end := time.Date(
		date.Year(), date.Month(), date.Day(),
		endTime.Hour(), endTime.Minute(), 0, 0,
		date.Location(),
	)
	
	current := start
	for current.Add(s.appointmentDuration).Before(end) || current.Add(s.appointmentDuration).Equal(end) {
		slots = append(slots, current)
		current = current.Add(s.appointmentDuration)
	}
	
	return slots
}

// isSlotAvailable checks if a time slot is available
func (s *AppointmentService) isSlotAvailable(
	slot time.Time,
	appointments []*Appointment,
) bool {
	slotEnd := slot.Add(s.appointmentDuration)
	
	for _, apt := range appointments {
		if apt.Status == SCHEDULED {
			// Check for overlap
			if (slot.Before(apt.EndTime) && slotEnd.After(apt.StartTime)) {
				return false
			}
		}
	}
	
	return true
}

// BookAppointment books an appointment
func (s *AppointmentService) BookAppointment(
	doctorID, patientID string,
	date time.Time,
	startTime time.Time,
) (*Appointment, error) {
	// Validate date is in future
	if date.Before(time.Now()) {
		return nil, errors.New("cannot book appointment in the past")
	}
	
	// Acquire lock
	lock := s.getDoctorDateLock(doctorID, date)
	lock.Lock()
	defer lock.Unlock()
	
	// Verify slot is available
	availableSlots, err := s.GetAvailableSlots(doctorID, date)
	if err != nil {
		return nil, err
	}
	
	// Check if requested time is in available slots
	isAvailable := false
	for _, slot := range availableSlots {
		if slot.Equal(startTime) {
			isAvailable = true
			break
		}
	}
	
	if !isAvailable {
		return nil, errors.New("time slot not available")
	}
	
	// Create appointment
	endTime := startTime.Add(s.appointmentDuration)
	appointment := &Appointment{
		ID:             generateID(),
		DoctorID:       doctorID,
		PatientID:      patientID,
		AppointmentDate: date,
		StartTime:      startTime,
		EndTime:        endTime,
		Status:         SCHEDULED,
		CreatedAt:      time.Now(),
	}
	
	if err := s.appointmentRepo.CreateAppointment(appointment); err != nil {
		return nil, err
	}
	
	return appointment, nil
}

// CancelAppointment cancels an appointment
func (s *AppointmentService) CancelAppointment(appointmentID string) error {
	appointment, err := s.appointmentRepo.GetAppointmentByID(appointmentID)
	if err != nil {
		return err
	}
	
	if appointment.Status != SCHEDULED {
		return errors.New("can only cancel scheduled appointments")
	}
	
	// Check cancellation policy (e.g., 24 hours notice)
	if time.Until(appointment.StartTime) < 24*time.Hour {
		return errors.New("cannot cancel within 24 hours")
	}
	
	appointment.Status = CANCELLED
	return s.appointmentRepo.UpdateAppointment(appointment)
}

// RescheduleAppointment reschedules an appointment
func (s *AppointmentService) RescheduleAppointment(
	appointmentID string,
	newDate time.Time,
	newTime time.Time,
) error {
	appointment, err := s.appointmentRepo.GetAppointmentByID(appointmentID)
	if err != nil {
		return err
	}
	
	if appointment.Status != SCHEDULED {
		return errors.New("can only reschedule scheduled appointments")
	}
	
	lock := s.getDoctorDateLock(appointment.DoctorID, newDate)
	lock.Lock()
	defer lock.Unlock()
	
	// Check if new slot is available
	availableSlots, err := s.GetAvailableSlots(appointment.DoctorID, newDate)
	if err != nil {
		return err
	}
	
	isAvailable := false
	for _, slot := range availableSlots {
		if slot.Equal(newTime) {
			isAvailable = true
			break
		}
	}
	
	if !isAvailable {
		return errors.New("new time slot not available")
	}
	
	// Update appointment
	appointment.AppointmentDate = newDate
	appointment.StartTime = newTime
	appointment.EndTime = newTime.Add(s.appointmentDuration)
	
	return s.appointmentRepo.UpdateAppointment(appointment)
}

// GetAppointmentHistory returns patient's appointment history
func (s *AppointmentService) GetAppointmentHistory(patientID string) []*Appointment {
	return s.appointmentRepo.GetAppointmentsByPatient(patientID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type AppointmentRepository interface {
	CreateAppointment(appointment *Appointment) error
	GetAppointmentByID(id string) (*Appointment, error)
	GetAppointmentsByPatient(patientID string) []*Appointment
	GetAppointmentsByDoctorAndDate(doctorID string, date time.Time) []*Appointment
	UpdateAppointment(appointment *Appointment) error
}

type DoctorRepository interface {
	SearchBySpecialtyAndLocation(specialty Specialty, location string) []*Doctor
	GetDoctorByID(id string) (*Doctor, error)
}

type PatientRepository interface {
	GetPatientByID(id string) (*Patient, error)
	CreatePatient(patient *Patient) error
}

type ScheduleRepository interface {
	GetScheduleByDoctorAndDay(doctorID string, day DayOfWeek) *DoctorSchedule
	CreateSchedule(schedule *DoctorSchedule) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Time Slot Generation**: "I generate slots based on doctor's schedule and appointment duration"
2. **Overlap Detection**: "I check for time overlaps when booking"
3. **Cancellation Policy**: "I enforce 24-hour cancellation policy"
4. **Locking Strategy**: "I use per-doctor-per-date locks to prevent double booking"

---

## 💡 Key Design Decisions

- **Fixed Duration Slots**: Generate slots based on fixed appointment duration
- **Schedule-Based Availability**: Doctor sets weekly schedule
- **Overlap Prevention**: Check existing appointments for time conflicts
- **Cancellation Window**: Enforce minimum notice period
