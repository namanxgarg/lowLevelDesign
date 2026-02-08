# 📝 Real-time Collaborative Document Editing System - LLD Interview Solution

## 📋 Problem Statement

Design a collaborative document editor where:
- Multiple users edit simultaneously
- Real-time synchronization
- Conflict resolution
- Cursor position tracking
- Change history

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Conflict resolution? (Operational Transform, CRDT)
2. Real-time sync mechanism?
3. Cursor tracking?
4. Change history?
5. User presence?

**Functional Requirements:**
- Create document
- Edit document
- Real-time sync
- Track cursors
- Show user presence
- Get change history

**Non-Functional:**
- Low latency sync
- Handle concurrent edits

---

### Step 2: Entity Design

**Entities:**

1. **Document**
   - ID, OwnerID, Title, Content, Version, CreatedAt

2. **DocumentChange**
   - ID, DocumentID, UserID, ChangeType, Position, Text, Timestamp

3. **UserPresence**
   - UserID, DocumentID, CursorPosition, LastSeen

**Enums:**
- ChangeType: INSERT, DELETE, FORMAT

---

### Step 3: Service & Pattern Design

**Main Service: DocumentService**

**Key Methods:**
- `CreateDocument(ownerID, title)` - Create
- `ApplyChange(documentID, userID, change)` - Apply change
- `GetDocument(documentID)` - Get document
- `UpdateCursor(documentID, userID, position)` - Update cursor
- `GetPresence(documentID)` - Get active users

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

type ChangeType string

const (
	INSERT ChangeType = "INSERT"
	DELETE ChangeType = "DELETE"
	FORMAT ChangeType = "FORMAT"
)

type Document struct {
	ID        string
	OwnerID   string
	Title     string
	Content   string
	Version   int
	CreatedAt time.Time
}

type DocumentChange struct {
	ID        string
	DocumentID string
	UserID    string
	ChangeType ChangeType
	Position  int
	Text      string
	Length    int // For delete
	Timestamp time.Time
}

type UserPresence struct {
	UserID        string
	DocumentID    string
	CursorPosition int
	LastSeen      time.Time
}

type DocumentService struct {
	documentRepo DocumentRepository
	changeRepo   ChangeRepository
	presenceRepo PresenceRepository
	
	// Active connections: documentID -> userID -> connection
	connections  map[string]map[string]chan *DocumentChange
	connMutex    sync.RWMutex
	
	docLocks    map[string]*sync.Mutex
	locksMutex  sync.Mutex
}

func NewDocumentService(
	documentRepo DocumentRepository,
	changeRepo ChangeRepository,
	presenceRepo PresenceRepository,
) *DocumentService {
	return &DocumentService{
		documentRepo: documentRepo,
		changeRepo:   changeRepo,
		presenceRepo: presenceRepo,
		connections:  make(map[string]map[string]chan *DocumentChange),
		docLocks:    make(map[string]*sync.Mutex),
	}
}

func (s *DocumentService) getDocLock(documentID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.docLocks[documentID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.docLocks[documentID] = lock
	return lock
}

// CreateDocument creates a document
func (s *DocumentService) CreateDocument(ownerID, title string) (*Document, error) {
	document := &Document{
		ID:        generateID(),
		OwnerID:   ownerID,
		Title:     title,
		Content:   "",
		Version:   1,
		CreatedAt: time.Now(),
	}
	
	return document, s.documentRepo.Create(document)
}

// ApplyChange applies a change to document
func (s *DocumentService) ApplyChange(
	documentID, userID string,
	changeType ChangeType,
	position int,
	text string,
	length int,
) error {
	lock := s.getDocLock(documentID)
	lock.Lock()
	defer lock.Unlock()
	
	document, err := s.documentRepo.GetByID(documentID)
	if err != nil {
		return err
	}
	
	// Apply change to content
	newContent := s.applyChangeToContent(
		document.Content,
		changeType,
		position,
		text,
		length,
	)
	
	document.Content = newContent
	document.Version++
	
	if err := s.documentRepo.Update(document); err != nil {
		return err
	}
	
	// Record change
	change := &DocumentChange{
		ID:         generateID(),
		DocumentID: documentID,
		UserID:     userID,
		ChangeType: changeType,
		Position:   position,
		Text:       text,
		Length:     length,
		Timestamp:  time.Now(),
	}
	
	if err := s.changeRepo.Create(change); err != nil {
		return err
	}
	
	// Broadcast to other users
	s.broadcastChange(documentID, userID, change)
	
	return nil
}

// applyChangeToContent applies change to content string
func (s *DocumentService) applyChangeToContent(
	content string,
	changeType ChangeType,
	position int,
	text string,
	length int,
) string {
	if position > len(content) {
		position = len(content)
	}
	
	switch changeType {
	case INSERT:
		return content[:position] + text + content[position:]
	case DELETE:
		end := position + length
		if end > len(content) {
			end = len(content)
		}
		return content[:position] + content[end:]
	default:
		return content
	}
}

// broadcastChange broadcasts change to other users
func (s *DocumentService) broadcastChange(
	documentID, senderUserID string,
	change *DocumentChange,
) {
	s.connMutex.RLock()
	users, exists := s.connections[documentID]
	s.connMutex.RUnlock()
	
	if !exists {
		return
	}
	
	for userID, conn := range users {
		if userID != senderUserID {
			select {
			case conn <- change:
			default:
				// Connection buffer full
			}
		}
	}
}

// RegisterConnection registers WebSocket connection
func (s *DocumentService) RegisterConnection(
	documentID, userID string,
	changeChan chan *DocumentChange,
) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	
	if s.connections[documentID] == nil {
		s.connections[documentID] = make(map[string]chan *DocumentChange)
	}
	
	s.connections[documentID][userID] = changeChan
}

// UnregisterConnection unregisters connection
func (s *DocumentService) UnregisterConnection(documentID, userID string) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	
	if users, exists := s.connections[documentID]; exists {
		delete(users, userID)
		if len(users) == 0 {
			delete(s.connections, documentID)
		}
	}
}

// UpdateCursor updates user cursor position
func (s *DocumentService) UpdateCursor(
	documentID, userID string,
	position int,
) error {
	presence := &UserPresence{
		UserID:        userID,
		DocumentID:    documentID,
		CursorPosition: position,
		LastSeen:      time.Now(),
	}
	
	return s.presenceRepo.CreateOrUpdate(presence)
}

// GetPresence returns active users in document
func (s *DocumentService) GetPresence(documentID string) ([]*UserPresence, error) {
	return s.presenceRepo.GetByDocumentID(documentID), nil
}

// GetDocument returns document with current content
func (s *DocumentService) GetDocument(documentID string) (*Document, error) {
	return s.documentRepo.GetByID(documentID)
}

// GetChangeHistory returns change history
func (s *DocumentService) GetChangeHistory(
	documentID string,
	limit int,
) ([]*DocumentChange, error) {
	changes := s.changeRepo.GetByDocumentID(documentID, limit)
	
	// Sort by timestamp
	sort.Slice(changes, func(i, j int) bool {
		return changes[i].Timestamp.Before(changes[j].Timestamp)
	})
	
	return changes, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type DocumentRepository interface {
	Create(document *Document) error
	GetByID(id string) (*Document, error)
	Update(document *Document) error
}

type ChangeRepository interface {
	Create(change *DocumentChange) error
	GetByDocumentID(documentID string, limit int) []*DocumentChange
}

type PresenceRepository interface {
	CreateOrUpdate(presence *UserPresence) error
	GetByDocumentID(documentID string) []*UserPresence
}
```

---

## 🎯 Interview Presentation Tips

1. **Real-time Sync**: "I use WebSocket connections to broadcast changes"
2. **Change Application**: "I apply changes sequentially with locks"
3. **Cursor Tracking**: "I track cursor positions for all active users"
4. **Change History**: "I maintain complete change history"

---

## 💡 Key Design Decisions

- **WebSocket Broadcasting**: Real-time change propagation
- **Sequential Application**: Apply changes with locks
- **Presence Tracking**: Track active users and cursors
- **Change History**: Maintain audit trail
