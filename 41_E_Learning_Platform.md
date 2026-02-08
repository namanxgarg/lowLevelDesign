# 🎓 E-Learning Course Platform - LLD Interview Solution

## 📋 Problem Statement

Design an e-learning platform where:
- Create courses
- Enroll in courses
- Track progress
- Take quizzes
- Issue certificates

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Course structure? (Modules → Lessons)
2. Progress tracking?
3. Quiz types?
4. Certificate requirements?
5. Instructor management?

**Functional Requirements:**
- Create course
- Enroll in course
- Track progress
- Complete lesson
- Take quiz
- Issue certificate

**Non-Functional:**
- Handle large courses
- Progress tracking

---

### Step 2: Entity Design

**Entities:**

1. **Course**
   - ID, InstructorID, Title, Description, Price, Status, CreatedAt

2. **Module**
   - ID, CourseID, Title, Order, CreatedAt

3. **Lesson**
   - ID, ModuleID, Title, Content, VideoURL, Order, Duration

4. **Enrollment**
   - ID, CourseID, StudentID, EnrolledAt, Progress, Status

5. **LessonProgress**
   - ID, EnrollmentID, LessonID, IsCompleted, CompletedAt

6. **Quiz**
   - ID, LessonID, Questions, PassingScore

7. **QuizAttempt**
   - ID, QuizID, StudentID, Score, Status, AttemptedAt

**Enums:**
- CourseStatus: DRAFT, PUBLISHED, ARCHIVED
- EnrollmentStatus: ACTIVE, COMPLETED, DROPPED
- QuizStatus: PASSED, FAILED, IN_PROGRESS

---

### Step 3: Service & Pattern Design

**Main Service: LearningService**

**Key Methods:**
- `CreateCourse(instructorID, title, description)` - Create
- `EnrollInCourse(courseID, studentID)` - Enroll
- `CompleteLesson(enrollmentID, lessonID)` - Complete
- `TakeQuiz(quizID, studentID, answers)` - Take quiz
- `GetProgress(enrollmentID)` - Get progress
- `IssueCertificate(enrollmentID)` - Issue certificate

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

type CourseStatus string

const (
	DRAFT     CourseStatus = "DRAFT"
	PUBLISHED CourseStatus = "PUBLISHED"
	ARCHIVED  CourseStatus = "ARCHIVED"
)

type EnrollmentStatus string

const (
	ACTIVE   EnrollmentStatus = "ACTIVE"
	COMPLETED EnrollmentStatus = "COMPLETED"
	DROPPED  EnrollmentStatus = "DROPPED"
)

type QuizStatus string

const (
	PASSED     QuizStatus = "PASSED"
	FAILED     QuizStatus = "FAILED"
	IN_PROGRESS QuizStatus = "IN_PROGRESS"
)

type Course struct {
	ID          string
	InstructorID string
	Title       string
	Description string
	Price       float64
	Status      CourseStatus
	CreatedAt   time.Time
}

type Module struct {
	ID        string
	CourseID  string
	Title     string
	Order     int
	CreatedAt time.Time
}

type Lesson struct {
	ID       string
	ModuleID string
	Title    string
	Content  string
	VideoURL string
	Order    int
	Duration int // minutes
}

type Enrollment struct {
	ID        string
	CourseID  string
	StudentID string
	EnrolledAt time.Time
	Progress  float64 // percentage
	Status    EnrollmentStatus
}

type LessonProgress struct {
	ID          string
	EnrollmentID string
	LessonID    string
	IsCompleted bool
	CompletedAt *time.Time
}

type Quiz struct {
	ID           string
	LessonID     string
	Questions    []Question
	PassingScore float64
}

type Question struct {
	ID      string
	Text    string
	Options []string
	CorrectAnswer int
	Points  int
}

type QuizAttempt struct {
	ID         string
	QuizID     string
	StudentID  string
	Answers    map[string]int // questionID -> answer
	Score      float64
	Status     QuizStatus
	AttemptedAt time.Time
}

type LearningService struct {
	courseRepo      CourseRepository
	moduleRepo      ModuleRepository
	lessonRepo      LessonRepository
	enrollmentRepo  EnrollmentRepository
	progressRepo    ProgressRepository
	quizRepo        QuizRepository
	attemptRepo     AttemptRepository
	
	mu sync.Mutex
}

func NewLearningService(
	courseRepo CourseRepository,
	moduleRepo ModuleRepository,
	lessonRepo LessonRepository,
	enrollmentRepo EnrollmentRepository,
	progressRepo ProgressRepository,
	quizRepo QuizRepository,
	attemptRepo AttemptRepository,
) *LearningService {
	return &LearningService{
		courseRepo:    courseRepo,
		moduleRepo:    moduleRepo,
		lessonRepo:    lessonRepo,
		enrollmentRepo: enrollmentRepo,
		progressRepo:  progressRepo,
		quizRepo:      quizRepo,
		attemptRepo:   attemptRepo,
	}
}

// CreateCourse creates a course
func (s *LearningService) CreateCourse(
	instructorID, title, description string,
	price float64,
) (*Course, error) {
	course := &Course{
		ID:          generateID(),
		InstructorID: instructorID,
		Title:       title,
		Description: description,
		Price:       price,
		Status:      DRAFT,
		CreatedAt:   time.Now(),
	}
	
	return course, s.courseRepo.Create(course)
}

// EnrollInCourse enrolls a student in course
func (s *LearningService) EnrollInCourse(courseID, studentID string) (*Enrollment, error) {
	// Check if already enrolled
	existing := s.enrollmentRepo.GetByCourseAndStudent(courseID, studentID)
	if existing != nil {
		return nil, errors.New("already enrolled")
	}
	
	course, err := s.courseRepo.GetByID(courseID)
	if err != nil {
		return nil, err
	}
	
	if course.Status != PUBLISHED {
		return nil, errors.New("course is not published")
	}
	
	enrollment := &Enrollment{
		ID:         generateID(),
		CourseID:   courseID,
		StudentID:  studentID,
		EnrolledAt: time.Now(),
		Progress:   0,
		Status:     ACTIVE,
	}
	
	return enrollment, s.enrollmentRepo.Create(enrollment)
}

// CompleteLesson marks lesson as completed
func (s *LearningService) CompleteLesson(enrollmentID, lessonID string) error {
	enrollment, err := s.enrollmentRepo.GetByID(enrollmentID)
	if err != nil {
		return err
	}
	
	// Check if already completed
	progress := s.progressRepo.GetByEnrollmentAndLesson(enrollmentID, lessonID)
	if progress != nil && progress.IsCompleted {
		return errors.New("lesson already completed")
	}
	
	if progress == nil {
		progress = &LessonProgress{
			ID:          generateID(),
			EnrollmentID: enrollmentID,
			LessonID:    lessonID,
			IsCompleted: true,
		}
		now := time.Now()
		progress.CompletedAt = &now
		s.progressRepo.Create(progress)
	} else {
		progress.IsCompleted = true
		now := time.Now()
		progress.CompletedAt = &now
		s.progressRepo.Update(progress)
	}
	
	// Update enrollment progress
	s.updateEnrollmentProgress(enrollmentID)
	
	return nil
}

// updateEnrollmentProgress updates enrollment progress
func (s *LearningService) updateEnrollmentProgress(enrollmentID string) {
	enrollment, _ := s.enrollmentRepo.GetByID(enrollmentID)
	if enrollment == nil {
		return
	}
	
	// Get all lessons in course
	course, _ := s.courseRepo.GetByID(enrollment.CourseID)
	if course == nil {
		return
	}
	
	modules := s.moduleRepo.GetByCourseID(course.ID)
	totalLessons := 0
	completedLessons := 0
	
	for _, module := range modules {
		lessons := s.lessonRepo.GetByModuleID(module.ID)
		totalLessons += len(lessons)
		
		for _, lesson := range lessons {
			progress := s.progressRepo.GetByEnrollmentAndLesson(enrollmentID, lesson.ID)
			if progress != nil && progress.IsCompleted {
				completedLessons++
			}
		}
	}
	
	if totalLessons > 0 {
		enrollment.Progress = (float64(completedLessons) / float64(totalLessons)) * 100
		
		if enrollment.Progress >= 100 {
			enrollment.Status = COMPLETED
		}
		
		s.enrollmentRepo.Update(enrollment)
	}
}

// TakeQuiz takes a quiz
func (s *LearningService) TakeQuiz(
	quizID, studentID string,
	answers map[string]int,
) (*QuizAttempt, error) {
	quiz, err := s.quizRepo.GetByID(quizID)
	if err != nil {
		return nil, err
	}
	
	// Calculate score
	totalPoints := 0
	earnedPoints := 0
	
	for _, question := range quiz.Questions {
		totalPoints += question.Points
		if answer, exists := answers[question.ID]; exists {
			if answer == question.CorrectAnswer {
				earnedPoints += question.Points
			}
		}
	}
	
	score := (float64(earnedPoints) / float64(totalPoints)) * 100
	status := FAILED
	if score >= quiz.PassingScore {
		status = PASSED
	}
	
	attempt := &QuizAttempt{
		ID:         generateID(),
		QuizID:     quizID,
		StudentID:  studentID,
		Answers:    answers,
		Score:      score,
		Status:     status,
		AttemptedAt: time.Now(),
	}
	
	return attempt, s.attemptRepo.Create(attempt)
}

// GetProgress returns enrollment progress
func (s *LearningService) GetProgress(enrollmentID string) (*Enrollment, error) {
	return s.enrollmentRepo.GetByID(enrollmentID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type CourseRepository interface {
	Create(course *Course) error
	GetByID(id string) (*Course, error)
	GetByInstructorID(instructorID string) []*Course
	Update(course *Course) error
}

type ModuleRepository interface {
	Create(module *Module) error
	GetByCourseID(courseID string) []*Module
}

type LessonRepository interface {
	Create(lesson *Lesson) error
	GetByModuleID(moduleID string) []*Lesson
	GetByID(id string) (*Lesson, error)
}

type EnrollmentRepository interface {
	Create(enrollment *Enrollment) error
	GetByID(id string) (*Enrollment, error)
	GetByCourseAndStudent(courseID, studentID string) *Enrollment
	Update(enrollment *Enrollment) error
}

type ProgressRepository interface {
	Create(progress *LessonProgress) error
	GetByEnrollmentAndLesson(enrollmentID, lessonID string) *LessonProgress
	Update(progress *LessonProgress) error
}

type QuizRepository interface {
	Create(quiz *Quiz) error
	GetByID(id string) (*Quiz, error)
	GetByLessonID(lessonID string) *Quiz
}

type AttemptRepository interface {
	Create(attempt *QuizAttempt) error
	GetByQuizAndStudent(quizID, studentID string) []*QuizAttempt
}
```

---

## 🎯 Interview Presentation Tips

1. **Progress Tracking**: "I calculate progress as percentage of completed lessons"
2. **Quiz Scoring**: "I calculate score based on points earned vs total points"
3. **Course Structure**: "I organize courses into modules and lessons"
4. **Completion Detection**: "I auto-update enrollment status when progress reaches 100%"

---

## 💡 Key Design Decisions

- **Hierarchical Structure**: Course → Module → Lesson
- **Progress Calculation**: Percentage based on completed lessons
- **Quiz Scoring**: Point-based scoring system
- **Auto Completion**: Update status when progress complete
