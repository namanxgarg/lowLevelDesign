# ❓ Online Q&A Platform - LLD Interview Solution

## 📋 Problem Statement

Design a Q&A platform (like Stack Overflow) where:
- Users can ask questions
- Answer questions
- Upvote/downvote questions and answers
- Accept best answer
- Tag questions

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Question categories/tags?
2. Voting system?
3. Best answer selection?
4. Reputation system?
5. Question closing?

**Functional Requirements:**
- Ask question
- Answer question
- Vote on question/answer
- Accept answer
- Tag question
- Search questions

**Non-Functional:**
- Fast search
- Ranking algorithm
- Handle high traffic

---

### Step 2: Entity Design

**Entities:**

1. **Question**
   - ID, UserID, Title, Body, Views, Votes, AcceptedAnswerID, CreatedAt

2. **Answer**
   - ID, QuestionID, UserID, Body, Votes, IsAccepted, CreatedAt

3. **Vote**
   - ID, QuestionID/AnswerID, UserID, Type, CreatedAt

4. **Tag**
   - ID, Name, QuestionCount

5. **QuestionTag**
   - ID, QuestionID, TagID

**Enums:**
- VoteType: UPVOTE, DOWNVOTE
- VoteTarget: QUESTION, ANSWER

---

### Step 3: Service & Pattern Design

**Main Service: QAService**

**Key Methods:**
- `AskQuestion(userID, title, body, tags)` - Ask
- `AnswerQuestion(questionID, userID, body)` - Answer
- `Vote(targetID, userID, voteType, target)` - Vote
- `AcceptAnswer(answerID, questionID, userID)` - Accept
- `SearchQuestions(query, tags, sortBy)` - Search

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sort"
	"strings"
	"sync"
	"time"
)

type VoteType string

const (
	UPVOTE   VoteType = "UPVOTE"
	DOWNVOTE VoteType = "DOWNVOTE"
)

type VoteTarget string

const (
	QUESTION VoteTarget = "QUESTION"
	ANSWER   VoteTarget = "ANSWER"
)

type Question struct {
	ID              string
	UserID          string
	Title           string
	Body            string
	Views           int
	Votes           int
	AcceptedAnswerID string
	CreatedAt       time.Time
}

type Answer struct {
	ID          string
	QuestionID  string
	UserID      string
	Body        string
	Votes       int
	IsAccepted  bool
	CreatedAt   time.Time
}

type Vote struct {
	ID        string
	TargetID  string
	Target    VoteTarget
	UserID    string
	VoteType  VoteType
	CreatedAt time.Time
}

type Tag struct {
	ID           string
	Name         string
	QuestionCount int
}

type QuestionTag struct {
	ID        string
	QuestionID string
	TagID     string
}

type QAService struct {
	questionRepo QuestionRepository
	answerRepo   AnswerRepository
	voteRepo     VoteRepository
	tagRepo      TagRepository
	questionTagRepo QuestionTagRepository
	
	mu sync.Mutex
}

func NewQAService(
	questionRepo QuestionRepository,
	answerRepo AnswerRepository,
	voteRepo VoteRepository,
	tagRepo TagRepository,
	questionTagRepo QuestionTagRepository,
) *QAService {
	return &QAService{
		questionRepo:  questionRepo,
		answerRepo:    answerRepo,
		voteRepo:      voteRepo,
		tagRepo:       tagRepo,
		questionTagRepo: questionTagRepo,
	}
}

// AskQuestion asks a new question
func (s *QAService) AskQuestion(
	userID, title, body string,
	tagNames []string,
) (*Question, error) {
	if len(title) == 0 || len(body) == 0 {
		return nil, errors.New("title and body are required")
	}
	
	question := &Question{
		ID:        generateID(),
		UserID:    userID,
		Title:     title,
		Body:      body,
		Views:     0,
		Votes:     0,
		CreatedAt: time.Now(),
	}
	
	if err := s.questionRepo.Create(question); err != nil {
		return nil, err
	}
	
	// Add tags
	for _, tagName := range tagNames {
		tag := s.tagRepo.GetOrCreateByName(tagName)
		questionTag := &QuestionTag{
			ID:         generateID(),
			QuestionID: question.ID,
			TagID:      tag.ID,
		}
		s.questionTagRepo.Create(questionTag)
		
		// Update tag count
		tag.QuestionCount++
		s.tagRepo.Update(tag)
	}
	
	return question, nil
}

// AnswerQuestion answers a question
func (s *QAService) AnswerQuestion(questionID, userID, body string) (*Answer, error) {
	if len(body) == 0 {
		return nil, errors.New("answer body is required")
	}
	
	answer := &Answer{
		ID:         generateID(),
		QuestionID: questionID,
		UserID:     userID,
		Body:       body,
		Votes:      0,
		IsAccepted: false,
		CreatedAt:  time.Now(),
	}
	
	return answer, s.answerRepo.Create(answer)
}

// Vote votes on a question or answer
func (s *QAService) Vote(
	targetID string,
	userID string,
	voteType VoteType,
	target VoteTarget,
) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Check if already voted
	existing := s.voteRepo.GetByTargetAndUser(targetID, userID)
	if existing != nil {
		if existing.VoteType == voteType {
			return errors.New("already voted")
		}
		// Change vote
		existing.VoteType = voteType
		s.voteRepo.Update(existing)
	} else {
		vote := &Vote{
			ID:        generateID(),
			TargetID:  targetID,
			Target:    target,
			UserID:    userID,
			VoteType:  voteType,
			CreatedAt: time.Now(),
		}
		s.voteRepo.Create(vote)
	}
	
	// Update vote count
	if target == QUESTION {
		question, _ := s.questionRepo.GetByID(targetID)
		if question != nil {
			question.Votes = s.calculateVotes(targetID, QUESTION)
			s.questionRepo.Update(question)
		}
	} else {
		answer, _ := s.answerRepo.GetByID(targetID)
		if answer != nil {
			answer.Votes = s.calculateVotes(targetID, ANSWER)
			s.answerRepo.Update(answer)
		}
	}
	
	return nil
}

// calculateVotes calculates net votes
func (s *QAService) calculateVotes(targetID string, target VoteTarget) int {
	votes := s.voteRepo.GetByTargetID(targetID)
	
	score := 0
	for _, vote := range votes {
		if vote.VoteType == UPVOTE {
			score++
		} else {
			score--
		}
	}
	
	return score
}

// AcceptAnswer accepts an answer as best answer
func (s *QAService) AcceptAnswer(answerID, questionID, userID string) error {
	question, err := s.questionRepo.GetByID(questionID)
	if err != nil {
		return err
	}
	
	if question.UserID != userID {
		return errors.New("only question owner can accept answer")
	}
	
	answer, err := s.answerRepo.GetByID(answerID)
	if err != nil {
		return err
	}
	
	if answer.QuestionID != questionID {
		return errors.New("answer does not belong to question")
	}
	
	// Unaccept previous answer if any
	if question.AcceptedAnswerID != "" {
		prevAnswer, _ := s.answerRepo.GetByID(question.AcceptedAnswerID)
		if prevAnswer != nil {
			prevAnswer.IsAccepted = false
			s.answerRepo.Update(prevAnswer)
		}
	}
	
	// Accept new answer
	answer.IsAccepted = true
	question.AcceptedAnswerID = answerID
	
	if err := s.answerRepo.Update(answer); err != nil {
		return err
	}
	
	return s.questionRepo.Update(question)
}

// SearchQuestions searches questions
func (s *QAService) SearchQuestions(
	query string,
	tags []string,
	sortBy string,
) ([]*Question, error) {
	questions := s.questionRepo.GetAll()
	
	results := []*Question{}
	queryLower := strings.ToLower(query)
	
	for _, question := range questions {
		// Text search
		if query != "" {
			if !strings.Contains(strings.ToLower(question.Title), queryLower) &&
				!strings.Contains(strings.ToLower(question.Body), queryLower) {
				continue
			}
		}
		
		// Tag filter
		if len(tags) > 0 {
			questionTags := s.questionTagRepo.GetByQuestionID(question.ID)
			hasTag := false
			for _, qt := range questionTags {
				tag, _ := s.tagRepo.GetByID(qt.TagID)
				for _, filterTag := range tags {
					if tag.Name == filterTag {
						hasTag = true
						break
					}
				}
			}
			if !hasTag {
				continue
			}
		}
		
		results = append(results, question)
	}
	
	// Sort
	switch sortBy {
	case "votes":
		sort.Slice(results, func(i, j int) bool {
			return results[i].Votes > results[j].Votes
		})
	case "recent":
		sort.Slice(results, func(i, j int) bool {
			return results[i].CreatedAt.After(results[j].CreatedAt)
		})
	case "views":
		sort.Slice(results, func(i, j int) bool {
			return results[i].Views > results[j].Views
		})
	}
	
	return results, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type QuestionRepository interface {
	Create(question *Question) error
	GetByID(id string) (*Question, error)
	GetAll() []*Question
	Update(question *Question) error
}

type AnswerRepository interface {
	Create(answer *Answer) error
	GetByID(id string) (*Answer, error)
	GetByQuestionID(questionID string) []*Answer
	Update(answer *Answer) error
}

type VoteRepository interface {
	Create(vote *Vote) error
	GetByTargetID(targetID string) []*Vote
	GetByTargetAndUser(targetID, userID string) *Vote
	Update(vote *Vote) error
}

type TagRepository interface {
	Create(tag *Tag) error
	GetByID(id string) (*Tag, error)
	GetOrCreateByName(name string) *Tag
	Update(tag *Tag) error
}

type QuestionTagRepository interface {
	Create(questionTag *QuestionTag) error
	GetByQuestionID(questionID string) []*QuestionTag
}
```

---

## 🎯 Interview Presentation Tips

1. **Voting System**: "I calculate net votes (upvotes - downvotes)"
2. **Best Answer**: "Only question owner can accept answer"
3. **Tagging**: "I support multiple tags per question"
4. **Search**: "I support text search and tag filtering"

---

## 💡 Key Design Decisions

- **Vote Calculation**: Net votes (upvotes - downvotes)
- **Answer Acceptance**: Only question owner can accept
- **Tag System**: Many-to-many relationship
- **Search & Sort**: Multiple search and sort options
