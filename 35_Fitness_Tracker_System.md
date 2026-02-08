# 💪 Fitness Tracker & Analytics System - LLD Interview Solution

## 📋 Problem Statement

Design a fitness tracker system where:
- Track workouts
- Log activities (steps, calories, distance)
- Set goals
- View analytics
- Social features (leaderboards)

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Activity types? (Running, cycling, gym)
2. Goal types? (Daily, weekly, monthly)
3. Metrics tracked?
4. Social features?
5. Device integration?

**Functional Requirements:**
- Log workout
- Track activity
- Set goal
- View progress
- Get analytics
- View leaderboard

**Non-Functional:**
- Real-time updates
- Data aggregation

---

### Step 2: Entity Design

**Entities:**

1. **Workout**
   - ID, UserID, Type, Duration, Calories, Distance, Date

2. **Activity**
   - ID, UserID, Type, Steps, Calories, Distance, Date

3. **Goal**
   - ID, UserID, Type, Target, Period, Current, Status

4. **UserStats**
   - UserID, TotalSteps, TotalCalories, TotalDistance, LastUpdated

**Enums:**
- WorkoutType: RUNNING, CYCLING, GYM, WALKING, SWIMMING
- GoalType: STEPS, CALORIES, DISTANCE, WORKOUTS
- GoalPeriod: DAILY, WEEKLY, MONTHLY
- GoalStatus: ACTIVE, COMPLETED, FAILED

---

### Step 3: Service & Pattern Design

**Main Service: FitnessService**

**Key Methods:**
- `LogWorkout(userID, type, duration, calories, distance)` - Log workout
- `TrackActivity(userID, type, steps, calories, distance)` - Track
- `SetGoal(userID, type, target, period)` - Set goal
- `GetProgress(userID, goalID)` - Get progress
- `GetAnalytics(userID, startDate, endDate)` - Analytics
- `GetLeaderboard(metric, period)` - Leaderboard

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sort"
	"sync"
	"time"
)

type WorkoutType string

const (
	RUNNING  WorkoutType = "RUNNING"
	CYCLING  WorkoutType = "CYCLING"
	GYM      WorkoutType = "GYM"
	WALKING  WorkoutType = "WALKING"
	SWIMMING WorkoutType = "SWIMMING"
)

type GoalType string

const (
	STEPS     GoalType = "STEPS"
	CALORIES  GoalType = "CALORIES"
	DISTANCE  GoalType = "DISTANCE"
	WORKOUTS  GoalType = "WORKOUTS"
)

type GoalPeriod string

const (
	DAILY   GoalPeriod = "DAILY"
	WEEKLY  GoalPeriod = "WEEKLY"
	MONTHLY GoalPeriod = "MONTHLY"
)

type GoalStatus string

const (
	ACTIVE   GoalStatus = "ACTIVE"
	COMPLETED GoalStatus = "COMPLETED"
	FAILED   GoalStatus = "FAILED"
)

type Workout struct {
	ID        string
	UserID    string
	Type      WorkoutType
	Duration  int // minutes
	Calories  int
	Distance  float64 // km
	Date      time.Time
}

type Activity struct {
	ID       string
	UserID   string
	Type     string
	Steps    int
	Calories int
	Distance float64
	Date     time.Time
}

type Goal struct {
	ID       string
	UserID   string
	Type     GoalType
	Target   float64
	Period   GoalPeriod
	Current  float64
	Status   GoalStatus
	StartDate time.Time
	EndDate   time.Time
}

type UserStats struct {
	UserID       string
	TotalSteps   int
	TotalCalories int
	TotalDistance float64
	LastUpdated  time.Time
}

type FitnessService struct {
	workoutRepo WorkoutRepository
	activityRepo ActivityRepository
	goalRepo    GoalRepository
	statsRepo   StatsRepository
	
	mu sync.Mutex
}

func NewFitnessService(
	workoutRepo WorkoutRepository,
	activityRepo ActivityRepository,
	goalRepo GoalRepository,
	statsRepo StatsRepository,
) *FitnessService {
	return &FitnessService{
		workoutRepo: workoutRepo,
		activityRepo: activityRepo,
		goalRepo:    goalRepo,
		statsRepo:   statsRepo,
	}
}

// LogWorkout logs a workout
func (s *FitnessService) LogWorkout(
	userID string,
	workoutType WorkoutType,
	duration int,
	calories int,
	distance float64,
) (*Workout, error) {
	workout := &Workout{
		ID:       generateID(),
		UserID:   userID,
		Type:     workoutType,
		Duration: duration,
		Calories: calories,
		Distance: distance,
		Date:     time.Now(),
	}
	
	if err := s.workoutRepo.Create(workout); err != nil {
		return nil, err
	}
	
	// Update user stats
	s.updateUserStats(userID, 0, calories, distance)
	
	// Update goals
	s.updateGoals(userID, WORKOUTS, 1)
	
	return workout, nil
}

// TrackActivity tracks daily activity
func (s *FitnessService) TrackActivity(
	userID string,
	steps int,
	calories int,
	distance float64,
) (*Activity, error) {
	activity := &Activity{
		ID:       generateID(),
		UserID:   userID,
		Type:     "DAILY",
		Steps:    steps,
		Calories: calories,
		Distance: distance,
		Date:     time.Now(),
	}
	
	if err := s.activityRepo.Create(activity); err != nil {
		return nil, err
	}
	
	// Update user stats
	s.updateUserStats(userID, steps, calories, distance)
	
	// Update goals
	s.updateGoals(userID, STEPS, float64(steps))
	s.updateGoals(userID, CALORIES, float64(calories))
	s.updateGoals(userID, DISTANCE, distance)
	
	return activity, nil
}

// SetGoal sets a fitness goal
func (s *FitnessService) SetGoal(
	userID string,
	goalType GoalType,
	target float64,
	period GoalPeriod,
) (*Goal, error) {
	now := time.Now()
	var endDate time.Time
	
	switch period {
	case DAILY:
		endDate = now.AddDate(0, 0, 1)
	case WEEKLY:
		endDate = now.AddDate(0, 0, 7)
	case MONTHLY:
		endDate = now.AddDate(0, 1, 0)
	}
	
	goal := &Goal{
		ID:        generateID(),
		UserID:    userID,
		Type:      goalType,
		Target:    target,
		Period:    period,
		Current:   0,
		Status:    ACTIVE,
		StartDate: now,
		EndDate:   endDate,
	}
	
	return goal, s.goalRepo.Create(goal)
}

// updateUserStats updates user statistics
func (s *FitnessService) updateUserStats(
	userID string,
	steps, calories int,
	distance float64,
) {
	stats := s.statsRepo.GetByUserID(userID)
	if stats == nil {
		stats = &UserStats{
			UserID: userID,
		}
	}
	
	stats.TotalSteps += steps
	stats.TotalCalories += calories
	stats.TotalDistance += distance
	stats.LastUpdated = time.Now()
	
	s.statsRepo.CreateOrUpdate(stats)
}

// updateGoals updates goals based on activity
func (s *FitnessService) updateGoals(userID string, goalType GoalType, value float64) {
	goals := s.goalRepo.GetActiveByUserAndType(userID, goalType)
	
	for _, goal := range goals {
		if time.Now().After(goal.EndDate) {
			if goal.Current >= goal.Target {
				goal.Status = COMPLETED
			} else {
				goal.Status = FAILED
			}
		} else {
			goal.Current += value
			if goal.Current >= goal.Target {
				goal.Status = COMPLETED
			}
		}
		
		s.goalRepo.Update(goal)
	}
}

// GetProgress returns goal progress
func (s *FitnessService) GetProgress(userID, goalID string) (*Goal, error) {
	return s.goalRepo.GetByID(goalID)
}

// GetAnalytics returns fitness analytics
func (s *FitnessService) GetAnalytics(
	userID string,
	startDate, endDate time.Time,
) (map[string]interface{}, error) {
	workouts := s.workoutRepo.GetByUserAndDateRange(userID, startDate, endDate)
	activities := s.activityRepo.GetByUserAndDateRange(userID, startDate, endDate)
	
	totalWorkouts := len(workouts)
	totalCalories := 0
	totalDistance := 0.0
	totalSteps := 0
	
	for _, workout := range workouts {
		totalCalories += workout.Calories
		totalDistance += workout.Distance
	}
	
	for _, activity := range activities {
		totalCalories += activity.Calories
		totalDistance += activity.Distance
		totalSteps += activity.Steps
	}
	
	return map[string]interface{}{
		"totalWorkouts": totalWorkouts,
		"totalCalories": totalCalories,
		"totalDistance": totalDistance,
		"totalSteps":    totalSteps,
	}, nil
}

// GetLeaderboard returns leaderboard for a metric
func (s *FitnessService) GetLeaderboard(metric string, period GoalPeriod) ([]*UserStats, error) {
	allStats := s.statsRepo.GetAll()
	
	// Sort by metric
	sort.Slice(allStats, func(i, j int) bool {
		switch metric {
		case "steps":
			return allStats[i].TotalSteps > allStats[j].TotalSteps
		case "calories":
			return allStats[i].TotalCalories > allStats[j].TotalCalories
		case "distance":
			return allStats[i].TotalDistance > allStats[j].TotalDistance
		default:
			return false
		}
	})
	
	return allStats, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type WorkoutRepository interface {
	Create(workout *Workout) error
	GetByUserAndDateRange(userID string, start, end time.Time) []*Workout
}

type ActivityRepository interface {
	Create(activity *Activity) error
	GetByUserAndDateRange(userID string, start, end time.Time) []*Activity
}

type GoalRepository interface {
	Create(goal *Goal) error
	GetByID(id string) (*Goal, error)
	GetActiveByUserAndType(userID string, goalType GoalType) []*Goal
	Update(goal *Goal) error
}

type StatsRepository interface {
	CreateOrUpdate(stats *UserStats) error
	GetByUserID(userID string) *UserStats
	GetAll() []*UserStats
}
```

---

## 🎯 Interview Presentation Tips

1. **Goal Tracking**: "I track goals and update progress automatically"
2. **Stats Aggregation**: "I maintain aggregated user statistics"
3. **Analytics**: "I provide analytics over date ranges"
4. **Leaderboards**: "I support leaderboards for different metrics"

---

## 💡 Key Design Decisions

- **Automatic Goal Updates**: Update goals when activities logged
- **Stats Aggregation**: Maintain denormalized stats for performance
- **Date Range Analytics**: Support time-based analytics
- **Leaderboard Sorting**: Sort by different metrics
