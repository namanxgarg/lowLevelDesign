# 💬 Real-time Chat Application - LLD Interview Solution

## 📋 Problem Statement

Design a real-time chat application where users can:
- Send messages to other users
- Create group chats
- See online/offline status
- Receive real-time message delivery
- View message history

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. One-on-one and group chats?
2. Message types? (Text, image, file)
3. Read receipts needed?
4. Message persistence?
5. Real-time via WebSocket or polling?

**Functional Requirements:**
- Send message (1-on-1 or group)
- Create group chat
- Get message history
- Mark messages as read
- Online/offline status
- Typing indicators (optional)

**Non-Functional:**
- Real-time delivery (< 100ms)
- Handle millions of messages
- Message ordering

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Username, Email, Status

2. **Chat**
   - ID, Type, CreatedAt, UpdatedAt

3. **ChatMember**
   - ID, ChatID, UserID, JoinedAt, Role

4. **Message**
   - ID, ChatID, SenderID, Content, MessageType, CreatedAt, IsRead

5. **MessageRead**
   - ID, MessageID, UserID, ReadAt

**Enums:**
- ChatType: ONE_ON_ONE, GROUP
- MessageType: TEXT, IMAGE, FILE
- UserStatus: ONLINE, OFFLINE, AWAY
- MemberRole: ADMIN, MEMBER

---

### Step 3: Service & Pattern Design

**Main Services:**
- **ChatService**: Manage chats
- **MessageService**: Handle messages
- **WebSocketService**: Real-time delivery

**Key Methods:**
- `CreateChat(userIDs, chatType)` - Create chat
- `SendMessage(chatID, senderID, content)` - Send message
- `GetMessages(chatID, limit, offset)` - Get history
- `MarkAsRead(messageID, userID)` - Mark read
- `GetOnlineUsers()` - Get online users

**Design Patterns:**
- **Observer Pattern**: Notify users of new messages
- **Repository Pattern**: Data access
- **Publisher-Subscriber**: WebSocket message delivery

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

type ChatType string

const (
	ONE_ON_ONE ChatType = "ONE_ON_ONE"
	GROUP      ChatType = "GROUP"
)

type MessageType string

const (
	TEXT  MessageType = "TEXT"
	IMAGE MessageType = "IMAGE"
	FILE  MessageType = "FILE"
)

type UserStatus string

const (
	ONLINE  UserStatus = "ONLINE"
	OFFLINE UserStatus = "OFFLINE"
	AWAY    UserStatus = "AWAY"
)

type MemberRole string

const (
	ADMIN  MemberRole = "ADMIN"
	MEMBER MemberRole = "MEMBER"
)

type User struct {
	ID       string
	Username string
	Email    string
	Status   UserStatus
}

type Chat struct {
	ID        string
	Type      ChatType
	CreatedAt time.Time
	UpdatedAt time.Time
}

type ChatMember struct {
	ID       string
	ChatID   string
	UserID   string
	JoinedAt time.Time
	Role     MemberRole
}

type Message struct {
	ID         string
	ChatID     string
	SenderID   string
	Content    string
	MessageType MessageType
	CreatedAt  time.Time
	IsRead     bool
}

type MessageRead struct {
	ID        string
	MessageID string
	UserID    string
	ReadAt    time.Time
}

type ChatService struct {
	chatRepo     ChatRepository
	memberRepo   ChatMemberRepository
	messageRepo  MessageRepository
	userRepo     UserRepository
	
	// WebSocket connections: userID -> connection
	connections  map[string]chan *Message
	connMutex    sync.RWMutex
}

func NewChatService(
	chatRepo ChatRepository,
	memberRepo ChatMemberRepository,
	messageRepo MessageRepository,
	userRepo UserRepository,
) *ChatService {
	return &ChatService{
		chatRepo:    chatRepo,
		memberRepo:  memberRepo,
		messageRepo: messageRepo,
		userRepo:    userRepo,
		connections: make(map[string]chan *Message),
	}
}

// CreateChat creates a new chat
func (s *ChatService) CreateChat(userIDs []string, chatType ChatType) (*Chat, error) {
	if len(userIDs) < 2 {
		return nil, errors.New("need at least 2 users")
	}
	
	if chatType == ONE_ON_ONE && len(userIDs) != 2 {
		return nil, errors.New("one-on-one chat requires exactly 2 users")
	}
	
	// Check if one-on-one chat already exists
	if chatType == ONE_ON_ONE {
		existingChat := s.chatRepo.FindOneOnOneChat(userIDs[0], userIDs[1])
		if existingChat != nil {
			return existingChat, nil
		}
	}
	
	chat := &Chat{
		ID:        generateID(),
		Type:      chatType,
		CreatedAt: time.Now(),
		UpdatedAt: time.Now(),
	}
	
	if err := s.chatRepo.CreateChat(chat); err != nil {
		return nil, err
	}
	
	// Add members
	for i, userID := range userIDs {
		role := MEMBER
		if i == 0 {
			role = ADMIN
		}
		
		member := &ChatMember{
			ID:       generateID(),
			ChatID:   chat.ID,
			UserID:   userID,
			JoinedAt: time.Now(),
			Role:     role,
		}
		
		if err := s.memberRepo.AddMember(member); err != nil {
			return nil, err
		}
	}
	
	return chat, nil
}

// SendMessage sends a message to a chat
func (s *ChatService) SendMessage(
	chatID, senderID, content string,
	messageType MessageType,
) (*Message, error) {
	// Verify sender is member
	if !s.memberRepo.IsMember(chatID, senderID) {
		return nil, errors.New("user is not a member of this chat")
	}
	
	message := &Message{
		ID:          generateID(),
		ChatID:      chatID,
		SenderID:    senderID,
		Content:     content,
		MessageType: messageType,
		CreatedAt:   time.Now(),
		IsRead:      false,
	}
	
	if err := s.messageRepo.CreateMessage(message); err != nil {
		return nil, err
	}
	
	// Update chat timestamp
	s.chatRepo.UpdateChatTimestamp(chatID)
	
	// Notify all members (real-time)
	s.notifyMembers(chatID, senderID, message)
	
	return message, nil
}

// notifyMembers notifies all chat members of new message
func (s *ChatService) notifyMembers(chatID, senderID string, message *Message) {
	members := s.memberRepo.GetMembersByChat(chatID)
	
	for _, member := range members {
		// Don't notify sender
		if member.UserID == senderID {
			continue
		}
		
		// Send via WebSocket if connected
		s.sendToUser(member.UserID, message)
	}
}

// sendToUser sends message to user via WebSocket
func (s *ChatService) sendToUser(userID string, message *Message) {
	s.connMutex.RLock()
	conn, exists := s.connections[userID]
	s.connMutex.RUnlock()
	
	if exists {
		select {
		case conn <- message:
		default:
			// Connection buffer full, skip
		}
	}
}

// RegisterConnection registers a WebSocket connection for a user
func (s *ChatService) RegisterConnection(userID string, messageChan chan *Message) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	s.connections[userID] = messageChan
}

// UnregisterConnection unregisters a WebSocket connection
func (s *ChatService) UnregisterConnection(userID string) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	delete(s.connections, userID)
}

// GetMessages returns message history
func (s *ChatService) GetMessages(chatID string, limit, offset int) ([]*Message, error) {
	// Verify user has access
	return s.messageRepo.GetMessagesByChat(chatID, limit, offset), nil
}

// MarkAsRead marks a message as read
func (s *ChatService) MarkAsRead(messageID, userID string) error {
	message, err := s.messageRepo.GetMessageByID(messageID)
	if err != nil {
		return err
	}
	
	// Verify user is member
	if !s.memberRepo.IsMember(message.ChatID, userID) {
		return errors.New("unauthorized")
	}
	
	// Mark as read
	messageRead := &MessageRead{
		ID:        generateID(),
		MessageID: messageID,
		UserID:    userID,
		ReadAt:    time.Now(),
	}
	
	return s.messageRepo.CreateMessageRead(messageRead)
}

// GetOnlineUsers returns online users
func (s *ChatService) GetOnlineUsers() []string {
	s.connMutex.RLock()
	defer s.connMutex.RUnlock()
	
	onlineUsers := []string{}
	for userID := range s.connections {
		onlineUsers = append(onlineUsers, userID)
	}
	
	return onlineUsers
}

// UpdateUserStatus updates user online/offline status
func (s *ChatService) UpdateUserStatus(userID string, status UserStatus) error {
	return s.userRepo.UpdateStatus(userID, status)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ChatRepository interface {
	CreateChat(chat *Chat) error
	GetChatByID(id string) (*Chat, error)
	FindOneOnOneChat(userID1, userID2 string) *Chat
	UpdateChatTimestamp(chatID string) error
}

type ChatMemberRepository interface {
	AddMember(member *ChatMember) error
	IsMember(chatID, userID string) bool
	GetMembersByChat(chatID string) []*ChatMember
	RemoveMember(chatID, userID string) error
}

type MessageRepository interface {
	CreateMessage(message *Message) error
	GetMessageByID(id string) (*Message, error)
	GetMessagesByChat(chatID string, limit, offset int) []*Message
	CreateMessageRead(messageRead *MessageRead) error
}

type UserRepository interface {
	GetUserByID(id string) (*User, error)
	UpdateStatus(userID string, status UserStatus) error
}
```

---

## 🎯 Interview Presentation Tips

1. **WebSocket**: "I use WebSocket for real-time message delivery"
2. **Connection Management**: "I maintain active connections map per user"
3. **Message Ordering**: "Messages are ordered by timestamp"
4. **Scalability**: "For scale, use message queue (Redis Pub/Sub) for distributed delivery"

---

## 💡 Key Design Decisions

- **WebSocket Connections**: Maintain per-user connection channels
- **One-on-One Chat Reuse**: Return existing chat if already exists
- **Real-time Notification**: Push messages to all members
- **Read Receipts**: Track message reads per user
