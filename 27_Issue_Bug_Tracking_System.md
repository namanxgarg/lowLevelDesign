# 🐛 Issue & Bug Tracking System - LLD Interview Solution

## 📋 Problem Statement

Design a bug tracking system where:
- Users can create issues/bugs
- Assign issues to developers
- Track issue status
- Add comments and attachments
- Link related issues

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Issue types? (Bug, feature, task)
2. Priority levels?
3. Status workflow?
4. Assignee management?
5. Issue linking?

**Functional Requirements:**
- Create issue
- Assign issue
- Update status
- Add comment
- Link issues
- Search issues

**Non-Functional:**
- Fast search
- Status tracking
- Notification system

---

### Step 2: Entity Design

**Entities:**

1. **Issue**
   - ID, Title, Description, Type, Priority, Status, ReporterID, AssigneeID, CreatedAt

2. **Comment**
   - ID, IssueID, UserID, Text, CreatedAt

3. **IssueLink**
   - ID, IssueID, LinkedIssueID, LinkType

**Enums:**
- IssueType: BUG, FEATURE, TASK
- Priority: LOW, MEDIUM, HIGH, CRITICAL
- IssueStatus: OPEN, IN_PROGRESS, RESOLVED, CLOSED
- LinkType: BLOCKS, BLOCKED_BY, DUPLICATE, RELATED

---

### Step 3: Service & Pattern Design

**Main Service: IssueService**

**Key Methods:**
- `CreateIssue(reporterID, title, description, type, priority)` - Create issue
- `AssignIssue(issueID, assigneeID)` - Assign
- `UpdateStatus(issueID, status)` - Update status
- `AddComment(issueID, userID, text)` - Add comment
- `LinkIssues(issueID1, issueID2, linkType)` - Link issues
- `SearchIssues(query, filters)` - Search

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

type IssueType string

const (
	BUG     IssueType = "BUG"
	FEATURE IssueType = "FEATURE"
	TASK    IssueType = "TASK"
)

type Priority string

const (
	LOW      Priority = "LOW"
	MEDIUM   Priority = "MEDIUM"
	HIGH     Priority = "HIGH"
	CRITICAL Priority = "CRITICAL"
)

type IssueStatus string

const (
	OPEN        IssueStatus = "OPEN"
	IN_PROGRESS IssueStatus = "IN_PROGRESS"
	RESOLVED    IssueStatus = "RESOLVED"
	CLOSED      IssueStatus = "CLOSED"
)

type LinkType string

const (
	BLOCKS     LinkType = "BLOCKS"
	BLOCKED_BY LinkType = "BLOCKED_BY"
	DUPLICATE  LinkType = "DUPLICATE"
	RELATED    LinkType = "RELATED"
)

type Issue struct {
	ID          string
	Title       string
	Description string
	Type        IssueType
	Priority    Priority
	Status      IssueStatus
	ReporterID  string
	AssigneeID  string
	CreatedAt   time.Time
	UpdatedAt   time.Time
}

type Comment struct {
	ID        string
	IssueID   string
	UserID    string
	Text      string
	CreatedAt time.Time
}

type IssueLink struct {
	ID            string
	IssueID       string
	LinkedIssueID string
	LinkType      LinkType
}

type IssueService struct {
	issueRepo IssueRepository
	commentRepo CommentRepository
	linkRepo   LinkRepository
	
	mu sync.Mutex
}

func NewIssueService(
	issueRepo IssueRepository,
	commentRepo CommentRepository,
	linkRepo LinkRepository,
) *IssueService {
	return &IssueService{
		issueRepo:  issueRepo,
		commentRepo: commentRepo,
		linkRepo:   linkRepo,
	}
}

// CreateIssue creates a new issue
func (s *IssueService) CreateIssue(
	reporterID, title, description string,
	issueType IssueType,
	priority Priority,
) (*Issue, error) {
	if len(title) == 0 {
		return nil, errors.New("title is required")
	}
	
	issue := &Issue{
		ID:          generateID(),
		Title:       title,
		Description: description,
		Type:        issueType,
		Priority:    priority,
		Status:      OPEN,
		ReporterID:  reporterID,
		CreatedAt:   time.Now(),
		UpdatedAt:   time.Now(),
	}
	
	return issue, s.issueRepo.Create(issue)
}

// AssignIssue assigns issue to a developer
func (s *IssueService) AssignIssue(issueID, assigneeID string) error {
	issue, err := s.issueRepo.GetByID(issueID)
	if err != nil {
		return err
	}
	
	issue.AssigneeID = assigneeID
	issue.Status = IN_PROGRESS
	issue.UpdatedAt = time.Now()
	
	return s.issueRepo.Update(issue)
}

// UpdateStatus updates issue status
func (s *IssueService) UpdateStatus(issueID string, status IssueStatus) error {
	issue, err := s.issueRepo.GetByID(issueID)
	if err != nil {
		return err
	}
	
	// Validate status transition
	if !s.isValidStatusTransition(issue.Status, status) {
		return errors.New("invalid status transition")
	}
	
	issue.Status = status
	issue.UpdatedAt = time.Now()
	
	return s.issueRepo.Update(issue)
}

// isValidStatusTransition validates status transition
func (s *IssueService) isValidStatusTransition(current, new IssueStatus) bool {
	validTransitions := map[IssueStatus][]IssueStatus{
		OPEN:        {IN_PROGRESS, CLOSED},
		IN_PROGRESS: {RESOLVED, OPEN},
		RESOLVED:    {CLOSED, IN_PROGRESS},
		CLOSED:      {OPEN},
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

// AddComment adds a comment to issue
func (s *IssueService) AddComment(issueID, userID, text string) (*Comment, error) {
	comment := &Comment{
		ID:        generateID(),
		IssueID:   issueID,
		UserID:    userID,
		Text:      text,
		CreatedAt: time.Now(),
	}
	
	return comment, s.commentRepo.Create(comment)
}

// LinkIssues links two issues
func (s *IssueService) LinkIssues(issueID1, issueID2 string, linkType LinkType) error {
	link := &IssueLink{
		ID:            generateID(),
		IssueID:       issueID1,
		LinkedIssueID: issueID2,
		LinkType:      linkType,
	}
	
	return s.linkRepo.Create(link)
}

// SearchIssues searches issues
func (s *IssueService) SearchIssues(query string, filters map[string]interface{}) ([]*Issue, error) {
	allIssues := s.issueRepo.GetAll()
	
	results := []*Issue{}
	queryLower := strings.ToLower(query)
	
	for _, issue := range allIssues {
		// Text search
		if query != "" {
			if !strings.Contains(strings.ToLower(issue.Title), queryLower) &&
				!strings.Contains(strings.ToLower(issue.Description), queryLower) {
				continue
			}
		}
		
		// Apply filters
		if status, ok := filters["status"].(IssueStatus); ok {
			if issue.Status != status {
				continue
			}
		}
		
		if priority, ok := filters["priority"].(Priority); ok {
			if issue.Priority != priority {
				continue
			}
		}
		
		if issueType, ok := filters["type"].(IssueType); ok {
			if issue.Type != issueType {
				continue
			}
		}
		
		results = append(results, issue)
	}
	
	return results, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type IssueRepository interface {
	Create(issue *Issue) error
	GetByID(id string) (*Issue, error)
	GetAll() []*Issue
	Update(issue *Issue) error
}

type CommentRepository interface {
	Create(comment *Comment) error
	GetByIssueID(issueID string) []*Comment
}

type LinkRepository interface {
	Create(link *IssueLink) error
	GetByIssueID(issueID string) []*IssueLink
}
```

---

## 🎯 Interview Presentation Tips

1. **Status Workflow**: "I enforce valid status transitions"
2. **Search**: "I support text search and filters"
3. **Issue Linking**: "I support multiple link types (blocks, duplicate, etc.)"
4. **Assignment**: "I track assignee and update status on assignment"

---

## 💡 Key Design Decisions

- **Status Machine**: Enforce valid transitions
- **Search & Filter**: Support multiple search criteria
- **Issue Linking**: Track relationships between issues
- **Comment System**: Track discussion on issues
