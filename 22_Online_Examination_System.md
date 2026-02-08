# 📝 Online Examination & Proctoring System - LLD Interview Solution

## 📋 Problem Statement

Design an online examination system where:
- Students can take exams
- Questions can be multiple choice, coding, essay
- Auto-grading for MCQs
- Timer for exams
- Proctoring features

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Question types? (MCQ, coding, essay)
2. Auto-grading?
3. Timer per question or total?
4. Proctoring features?
5. Retake policy?

**Functional Requirements:**
- Create exam
- Add questions
- Start exam
- Submit answer
- Auto-grade
- View results

**Non-Functional:**
- Prevent cheating
- Timer management
- Concurrent exam taking

---

### Step 2: Entity Design

**Entities:**

1. **Exam**
   - ID, Title, Duration, StartTime, EndTime, Status

2. **Question**
   - ID, ExamID, Type, Text, Points, Options, CorrectAnswer

3. **ExamAttempt**
   - ID, ExamID, StudentID, StartTime, EndTime, Status, Score

4. **Answer**
   - ID, AttemptID, QuestionID, AnswerText, IsCorrect, Points

**Enums:**
- QuestionType: MCQ, CODING, ESSAY
- ExamStatus: DRAFT, ACTIVE, COMPLETED
- AttemptStatus: IN_PROGRESS, SUBMITTED, GRADED

---

### Step 3: Service & Pattern Design

**Main Service: ExamService**

**Key Methods:**
- `CreateExam(title, duration)` - Create exam
- `AddQuestion(examID, question)` - Add question
- `StartExam(examID, studentID)` - Start exam
- `SubmitAnswer(attemptID, questionID, answer)` - Submit answer
- `SubmitExam(attemptID)` - Submit exam
- `GradeExam(attemptID)` - Auto-grade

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

type QuestionType string

const (
	MCQ    QuestionType = "MCQ"
	CODING QuestionType = "CODING"
	ESSAY  QuestionType = "ESSAY"
)

type ExamStatus string

const (
	DRAFT     ExamStatus = "DRAFT"
	ACTIVE    ExamStatus = "ACTIVE"
	COMPLETED ExamStatus = "COMPLETED"
)

type AttemptStatus string

const (
	IN_PROGRESS AttemptStatus = "IN_PROGRESS"
	SUBMITTED   AttemptStatus = "SUBMITTED"
	GRADED      AttemptStatus = "GRADED"
)

type Exam struct {
	ID        string
	Title     string
	Duration  int // minutes
	StartTime time.Time
	EndTime   time.Time
	Status    ExamStatus
}

type Question struct {
	ID            string
	ExamID        string
	Type          QuestionType
	Text          string
	Points        int
	Options       []string // For MCQ
	CorrectAnswer string
}

type ExamAttempt struct {
	ID        string
	ExamID    string
	StudentID string
	StartTime time.Time
	EndTime   *time.Time
	Status    AttemptStatus
	Score     float64
}

type Answer struct {
	ID         string
	AttemptID  string
	QuestionID string
	AnswerText string
	IsCorrect  bool
	Points     int
}

type ExamService struct {
	examRepo    ExamRepository
	questionRepo QuestionRepository
	attemptRepo AttemptRepository
	answerRepo  AnswerRepository
	
	attemptLocks map[string]*sync.Mutex
	locksMutex   sync.Mutex
}

func NewExamService(
	examRepo ExamRepository,
	questionRepo QuestionRepository,
	attemptRepo AttemptRepository,
	answerRepo AnswerRepository,
) *ExamService {
	return &ExamService{
		examRepo:     examRepo,
		questionRepo: questionRepo,
		attemptRepo:  attemptRepo,
		answerRepo:   answerRepo,
		attemptLocks: make(map[string]*sync.Mutex),
	}
}

// StartExam starts an exam for a student
func (s *ExamService) StartExam(examID, studentID string) (*ExamAttempt, error) {
	exam, err := s.examRepo.GetByID(examID)
	if err != nil {
		return nil, err
	}
	
	if exam.Status != ACTIVE {
		return nil, errors.New("exam is not active")
	}
	
	// Check if already attempted
	existing := s.attemptRepo.GetByExamAndStudent(examID, studentID)
	if existing != nil {
		return nil, errors.New("exam already attempted")
	}
	
	attempt := &ExamAttempt{
		ID:        generateID(),
		ExamID:    examID,
		StudentID: studentID,
		StartTime: time.Now(),
		Status:    IN_PROGRESS,
		Score:     0,
	}
	
	if err := s.attemptRepo.Create(attempt); err != nil {
		return nil, err
	}
	
	// Auto-submit after duration (in production, use background job)
	go func() {
		time.Sleep(time.Duration(exam.Duration) * time.Minute)
		s.SubmitExam(attempt.ID)
	}()
	
	return attempt, nil
}

// SubmitAnswer submits an answer
func (s *ExamService) SubmitAnswer(
	attemptID, questionID, answerText string,
) error {
	attempt, err := s.attemptRepo.GetByID(attemptID)
	if err != nil {
		return err
	}
	
	if attempt.Status != IN_PROGRESS {
		return errors.New("exam is not in progress")
	}
	
	// Check time limit
	exam, _ := s.examRepo.GetByID(attempt.ExamID)
	elapsed := time.Since(attempt.StartTime)
	if elapsed > time.Duration(exam.Duration)*time.Minute {
		return errors.New("time limit exceeded")
	}
	
	// Get question
	question, err := s.questionRepo.GetByID(questionID)
	if err != nil {
		return err
	}
	
	// Check if answer already exists
	existing := s.answerRepo.GetByAttemptAndQuestion(attemptID, questionID)
	
	answer := &Answer{
		ID:         generateID(),
		AttemptID:  attemptID,
		QuestionID: questionID,
		AnswerText: answerText,
		IsCorrect:  false,
		Points:     0,
	}
	
	// Auto-grade MCQ
	if question.Type == MCQ {
		if answerText == question.CorrectAnswer {
			answer.IsCorrect = true
			answer.Points = question.Points
		}
	}
	
	if existing != nil {
		answer.ID = existing.ID
		return s.answerRepo.Update(answer)
	}
	
	return s.answerRepo.Create(answer)
}

// SubmitExam submits the exam
func (s *ExamService) SubmitExam(attemptID string) error {
	attempt, err := s.attemptRepo.GetByID(attemptID)
	if err != nil {
		return err
	}
	
	if attempt.Status != IN_PROGRESS {
		return errors.New("exam already submitted")
	}
	
	now := time.Now()
	attempt.EndTime = &now
	attempt.Status = SUBMITTED
	
	if err := s.attemptRepo.Update(attempt); err != nil {
		return err
	}
	
	// Auto-grade
	return s.GradeExam(attemptID)
}

// GradeExam grades the exam
func (s *ExamService) GradeExam(attemptID string) error {
	attempt, err := s.attemptRepo.GetByID(attemptID)
	if err != nil {
		return err
	}
	
	answers := s.answerRepo.GetByAttemptID(attemptID)
	
	totalScore := 0.0
	totalPoints := 0
	
	questions := s.questionRepo.GetByExamID(attempt.ExamID)
	for _, question := range questions {
		totalPoints += question.Points
		
		// Find answer
		for _, answer := range answers {
			if answer.QuestionID == question.ID {
				totalScore += float64(answer.Points)
				break
			}
		}
	}
	
	attempt.Score = (totalScore / float64(totalPoints)) * 100
	attempt.Status = GRADED
	
	return s.attemptRepo.Update(attempt)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ExamRepository interface {
	Create(exam *Exam) error
	GetByID(id string) (*Exam, error)
	Update(exam *Exam) error
}

type QuestionRepository interface {
	Create(question *Question) error
	GetByID(id string) (*Question, error)
	GetByExamID(examID string) []*Question
}

type AttemptRepository interface {
	Create(attempt *ExamAttempt) error
	GetByID(id string) (*ExamAttempt, error)
	GetByExamAndStudent(examID, studentID string) *ExamAttempt
	Update(attempt *ExamAttempt) error
}

type AnswerRepository interface {
	Create(answer *Answer) error
	GetByID(id string) (*Answer, error)
	GetByAttemptID(attemptID string) []*Answer
	GetByAttemptAndQuestion(attemptID, questionID string) *Answer
	Update(answer *Answer) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Timer Management**: "I track start time and auto-submit after duration"
2. **Auto-Grading**: "I auto-grade MCQ questions immediately"
3. **Answer Updates**: "I allow updating answers before submission"
4. **Time Validation**: "I check time limit on each answer submission"

---

## 💡 Key Design Decisions

- **Timer Tracking**: Track start time and enforce duration
- **Auto-Grading**: Grade MCQs automatically
- **Answer Management**: Allow updating answers
- **Status Management**: Track attempt status
