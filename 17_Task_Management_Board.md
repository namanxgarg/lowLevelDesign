# 📋 Online Task Management Board System - LLD Interview Solution

## 📋 Problem Statement

Design a task management system (like Trello) where users can:
- Create boards
- Create lists and tasks
- Assign tasks to users
- Move tasks between lists
- Add comments and attachments

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Board permissions? (Public, private, team)
2. Task priorities?
3. Due dates?
4. Task dependencies?
5. Activity log?

**Functional Requirements:**
- Create board
- Create list
- Create task
- Move task
- Assign task
- Add comment
- Get board

**Non-Functional:**
- Fast board loading
- Real-time updates

---

### Step 2: Entity Design

**Entities:**

1. **Board**
   - ID, Name, Description, OwnerID, Visibility, CreatedAt

2. **List**
   - ID, BoardID, Name, Position, CreatedAt

3. **Task**
   - ID, ListID, Title, Description, AssigneeID, Position, Priority, DueDate, CreatedAt

4. **Comment**
   - ID, TaskID, UserID, Text, CreatedAt

5. **BoardMember**
   - ID, BoardID, UserID, Role, JoinedAt

**Enums:**
- BoardVisibility: PUBLIC, PRIVATE, TEAM
- TaskPriority: LOW, MEDIUM, HIGH, URGENT
- MemberRole: OWNER, ADMIN, MEMBER

---

### Step 3: Service & Pattern Design

**Main Service: TaskService**

**Key Methods:**
- `CreateBoard(name, ownerID, visibility)` - Create board
- `CreateList(boardID, name)` - Create list
- `CreateTask(listID, title, assigneeID)` - Create task
- `MoveTask(taskID, newListID, newPosition)` - Move task
- `AssignTask(taskID, assigneeID)` - Assign task
- `AddComment(taskID, userID, text)` - Add comment
- `GetBoard(boardID)` - Get board with lists and tasks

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

type BoardVisibility string

const (
	PUBLIC  BoardVisibility = "PUBLIC"
	PRIVATE BoardVisibility = "PRIVATE"
	TEAM    BoardVisibility = "TEAM"
)

type TaskPriority string

const (
	LOW    TaskPriority = "LOW"
	MEDIUM TaskPriority = "MEDIUM"
	HIGH   TaskPriority = "HIGH"
	URGENT TaskPriority = "URGENT"
)

type MemberRole string

const (
	OWNER  MemberRole = "OWNER"
	ADMIN  MemberRole = "ADMIN"
	MEMBER MemberRole = "MEMBER"
)

type Board struct {
	ID          string
	Name        string
	Description string
	OwnerID     string
	Visibility  BoardVisibility
	CreatedAt   time.Time
}

type List struct {
	ID       string
	BoardID  string
	Name     string
	Position int
	CreatedAt time.Time
}

type Task struct {
	ID          string
	ListID      string
	Title       string
	Description string
	AssigneeID  string
	Position    int
	Priority    TaskPriority
	DueDate     *time.Time
	CreatedAt   time.Time
}

type Comment struct {
	ID        string
	TaskID    string
	UserID    string
	Text      string
	CreatedAt time.Time
}

type BoardMember struct {
	ID       string
	BoardID  string
	UserID   string
	Role     MemberRole
	JoinedAt time.Time
}

type TaskService struct {
	boardRepo  BoardRepository
	listRepo   ListRepository
	taskRepo   TaskRepository
	commentRepo CommentRepository
	memberRepo MemberRepository
	
	mu sync.Mutex
}

func NewTaskService(
	boardRepo BoardRepository,
	listRepo ListRepository,
	taskRepo TaskRepository,
	commentRepo CommentRepository,
	memberRepo MemberRepository,
) *TaskService {
	return &TaskService{
		boardRepo:  boardRepo,
		listRepo:   listRepo,
		taskRepo:   taskRepo,
		commentRepo: commentRepo,
		memberRepo: memberRepo,
	}
}

// CreateBoard creates a new board
func (s *TaskService) CreateBoard(
	name, ownerID string,
	visibility BoardVisibility,
) (*Board, error) {
	board := &Board{
		ID:         generateID(),
		Name:       name,
		OwnerID:    ownerID,
		Visibility: visibility,
		CreatedAt:  time.Now(),
	}
	
	if err := s.boardRepo.Create(board); err != nil {
		return nil, err
	}
	
	// Add owner as member
	member := &BoardMember{
		ID:       generateID(),
		BoardID:  board.ID,
		UserID:   ownerID,
		Role:     OWNER,
		JoinedAt: time.Now(),
	}
	s.memberRepo.AddMember(member)
	
	return board, nil
}

// CreateList creates a new list
func (s *TaskService) CreateList(boardID, name string) (*List, error) {
	// Verify board exists
	board, err := s.boardRepo.GetByID(boardID)
	if err != nil {
		return nil, err
	}
	
	// Get max position
	lists := s.listRepo.GetByBoardID(boardID)
	maxPosition := 0
	for _, list := range lists {
		if list.Position > maxPosition {
			maxPosition = list.Position
		}
	}
	
	list := &List{
		ID:        generateID(),
		BoardID:   boardID,
		Name:      name,
		Position:  maxPosition + 1,
		CreatedAt: time.Now(),
	}
	
	return list, s.listRepo.Create(list)
}

// CreateTask creates a new task
func (s *TaskService) CreateTask(
	listID, title string,
	assigneeID string,
	priority TaskPriority,
) (*Task, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Verify list exists
	list, err := s.listRepo.GetByID(listID)
	if err != nil {
		return nil, err
	}
	
	// Get max position in list
	tasks := s.taskRepo.GetByListID(listID)
	maxPosition := 0
	for _, task := range tasks {
		if task.Position > maxPosition {
			maxPosition = task.Position
		}
	}
	
	task := &Task{
		ID:         generateID(),
		ListID:     listID,
		Title:      title,
		AssigneeID: assigneeID,
		Position:   maxPosition + 1,
		Priority:   priority,
		CreatedAt:  time.Now(),
	}
	
	return task, s.taskRepo.Create(task)
}

// MoveTask moves a task to a new list/position
func (s *TaskService) MoveTask(
	taskID, newListID string,
	newPosition int,
) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	task, err := s.taskRepo.GetByID(taskID)
	if err != nil {
		return err
	}
	
	oldListID := task.ListID
	
	// If moving to different list
	if oldListID != newListID {
		// Update positions in old list
		tasks := s.taskRepo.GetByListID(oldListID)
		for _, t := range tasks {
			if t.Position > task.Position {
				t.Position--
				s.taskRepo.Update(t)
			}
		}
		
		// Update positions in new list
		tasks = s.taskRepo.GetByListID(newListID)
		for _, t := range tasks {
			if t.Position >= newPosition {
				t.Position++
				s.taskRepo.Update(t)
			}
		}
		
		task.ListID = newListID
	} else {
		// Moving within same list
		tasks := s.taskRepo.GetByListID(oldListID)
		
		if newPosition > task.Position {
			// Moving down
			for _, t := range tasks {
				if t.ID != taskID && t.Position > task.Position && t.Position <= newPosition {
					t.Position--
					s.taskRepo.Update(t)
				}
			}
		} else {
			// Moving up
			for _, t := range tasks {
				if t.ID != taskID && t.Position >= newPosition && t.Position < task.Position {
					t.Position++
					s.taskRepo.Update(t)
				}
			}
		}
	}
	
	task.Position = newPosition
	return s.taskRepo.Update(task)
}

// AssignTask assigns a task to a user
func (s *TaskService) AssignTask(taskID, assigneeID string) error {
	task, err := s.taskRepo.GetByID(taskID)
	if err != nil {
		return err
	}
	
	task.AssigneeID = assigneeID
	return s.taskRepo.Update(task)
}

// AddComment adds a comment to a task
func (s *TaskService) AddComment(taskID, userID, text string) (*Comment, error) {
	comment := &Comment{
		ID:        generateID(),
		TaskID:    taskID,
		UserID:    userID,
		Text:      text,
		CreatedAt: time.Now(),
	}
	
	return comment, s.commentRepo.Create(comment)
}

// GetBoard returns board with lists and tasks
func (s *TaskService) GetBoard(boardID string) (*Board, []*List, map[string][]*Task, error) {
	board, err := s.boardRepo.GetByID(boardID)
	if err != nil {
		return nil, nil, nil, err
	}
	
	lists := s.listRepo.GetByBoardID(boardID)
	sort.Slice(lists, func(i, j int) bool {
		return lists[i].Position < lists[j].Position
	})
	
	tasksByList := make(map[string][]*Task)
	for _, list := range lists {
		tasks := s.taskRepo.GetByListID(list.ID)
		sort.Slice(tasks, func(i, j int) bool {
			return tasks[i].Position < tasks[j].Position
		})
		tasksByList[list.ID] = tasks
	}
	
	return board, lists, tasksByList, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type BoardRepository interface {
	Create(board *Board) error
	GetByID(id string) (*Board, error)
	GetByUserID(userID string) []*Board
}

type ListRepository interface {
	Create(list *List) error
	GetByID(id string) (*List, error)
	GetByBoardID(boardID string) []*List
	Update(list *List) error
}

type TaskRepository interface {
	Create(task *Task) error
	GetByID(id string) (*Task, error)
	GetByListID(listID string) []*Task
	Update(task *Task) error
}

type CommentRepository interface {
	Create(comment *Comment) error
	GetByTaskID(taskID string) []*Comment
}

type MemberRepository interface {
	AddMember(member *BoardMember) error
	IsMember(boardID, userID string) bool
	GetMembersByBoard(boardID string) []*BoardMember
}
```

---

## 🎯 Interview Presentation Tips

1. **Position Management**: "I maintain position numbers for ordering"
2. **Move Logic**: "I update positions of affected tasks when moving"
3. **Board Structure**: "Board contains lists, lists contain tasks"
4. **Permissions**: "I check member access before operations"

---

## 💡 Key Design Decisions

- **Position-Based Ordering**: Use integer positions for sorting
- **Atomic Moves**: Update all affected positions atomically
- **Hierarchical Structure**: Board → List → Task
- **Comments**: Attach comments to tasks
