# 💬 In-App Chat Feature for Marketplace Application - LLD Interview Solution

## 📋 Problem Statement

Design an in-app chat system for a marketplace where:
- Buyers and sellers can chat
- Link chats to products/orders
- Send messages, images
- Read receipts
- Notification system

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Chat types? (Product inquiry, order support)
2. Message types? (Text, image, file)
3. Read receipts?
4. Typing indicators?
5. Message persistence?

**Functional Requirements:**
- Create chat (buyer-seller)
- Send message
- Send image/file
- Mark as read
- Get chat history
- Link to product/order

**Non-Functional:**
- Real-time delivery
- Handle high volume
- Message persistence

---

### Step 2: Entity Design

**Entities:**

1. **Chat**
   - ID, BuyerID, SellerID, ProductID, OrderID, Type, CreatedAt, UpdatedAt

2. **Message**
   - ID, ChatID, SenderID, Content, MessageType, IsRead, CreatedAt

3. **MessageRead**
   - ID, MessageID, UserID, ReadAt

4. **ChatParticipant**
   - ID, ChatID, UserID, LastReadAt, IsActive

**Enums:**
- ChatType: PRODUCT_INQUIRY, ORDER_SUPPORT, GENERAL
- MessageType: TEXT, IMAGE, FILE

---

### Step 3: Service & Pattern Design

**Main Service: MarketplaceChatService**

**Key Methods:**
- `CreateChat(buyerID, sellerID, productID, orderID, chatType)` - Create
- `SendMessage(chatID, senderID, content, messageType)` - Send
- `MarkAsRead(messageID, userID)` - Mark read
- `GetChatHistory(chatID, limit, offset)` - Get history
- `GetUserChats(userID)` - Get user chats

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
	PRODUCT_INQUIRY ChatType = "PRODUCT_INQUIRY"
	ORDER_SUPPORT   ChatType = "ORDER_SUPPORT"
	GENERAL         ChatType = "GENERAL"
)

type MessageType string

const (
	TEXT  MessageType = "TEXT"
	IMAGE MessageType = "IMAGE"
	FILE  MessageType = "FILE"
)

type Chat struct {
	ID        string
	BuyerID   string
	SellerID  string
	ProductID string
	OrderID   string
	Type      ChatType
	CreatedAt time.Time
	UpdatedAt time.Time
}

type Message struct {
	ID          string
	ChatID      string
	SenderID    string
	Content     string
	MessageType MessageType
	IsRead      bool
	CreatedAt   time.Time
}

type MessageRead struct {
	ID        string
	MessageID string
	UserID    string
	ReadAt    time.Time
}

type ChatParticipant struct {
	ID         string
	ChatID     string
	UserID     string
	LastReadAt time.Time
	IsActive   bool
}

type MarketplaceChatService struct {
	chatRepo      ChatRepository
	messageRepo   MessageRepository
	readRepo      ReadRepository
	participantRepo ParticipantRepository
	
	// WebSocket connections
	connections   map[string]map[string]chan *Message
	connMutex     sync.RWMutex
	
	chatLocks     map[string]*sync.Mutex
	locksMutex    sync.Mutex
}

func NewMarketplaceChatService(
	chatRepo ChatRepository,
	messageRepo MessageRepository,
	readRepo ReadRepository,
	participantRepo ParticipantRepository,
) *MarketplaceChatService {
	return &MarketplaceChatService{
		chatRepo:      chatRepo,
		messageRepo:   messageRepo,
		readRepo:      readRepo,
		participantRepo: participantRepo,
		connections:   make(map[string]map[string]chan *Message),
		chatLocks:     make(map[string]*sync.Mutex),
	}
}

func (s *MarketplaceChatService) getChatLock(chatID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.chatLocks[chatID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.chatLocks[chatID] = lock
	return lock
}

// CreateChat creates a chat between buyer and seller
func (s *MarketplaceChatService) CreateChat(
	buyerID, sellerID, productID, orderID string,
	chatType ChatType,
) (*Chat, error) {
	if buyerID == sellerID {
		return nil, errors.New("buyer and seller cannot be same")
	}
	
	// Check if chat already exists
	existing := s.chatRepo.FindByParticipants(buyerID, sellerID, productID, orderID)
	if existing != nil {
		return existing, nil
	}
	
	chat := &Chat{
		ID:        generateID(),
		BuyerID:   buyerID,
		SellerID:  sellerID,
		ProductID: productID,
		OrderID:   orderID,
		Type:      chatType,
		CreatedAt: time.Now(),
		UpdatedAt: time.Now(),
	}
	
	if err := s.chatRepo.Create(chat); err != nil {
		return nil, err
	}
	
	// Add participants
	buyerParticipant := &ChatParticipant{
		ID:         generateID(),
		ChatID:     chat.ID,
		UserID:     buyerID,
		IsActive:   true,
		LastReadAt: time.Now(),
	}
	s.participantRepo.Add(buyerParticipant)
	
	sellerParticipant := &ChatParticipant{
		ID:         generateID(),
		ChatID:     chat.ID,
		UserID:     sellerID,
		IsActive:   true,
		LastReadAt: time.Now(),
	}
	s.participantRepo.Add(sellerParticipant)
	
	return chat, nil
}

// SendMessage sends a message in chat
func (s *MarketplaceChatService) SendMessage(
	chatID, senderID, content string,
	messageType MessageType,
) (*Message, error) {
	lock := s.getChatLock(chatID)
	lock.Lock()
	defer lock.Unlock()
	
	chat, err := s.chatRepo.GetByID(chatID)
	if err != nil {
		return nil, err
	}
	
	// Verify sender is participant
	if chat.BuyerID != senderID && chat.SellerID != senderID {
		return nil, errors.New("user is not a participant")
	}
	
	message := &Message{
		ID:          generateID(),
		ChatID:      chatID,
		SenderID:    senderID,
		Content:     content,
		MessageType: messageType,
		IsRead:      false,
		CreatedAt:   time.Now(),
	}
	
	if err := s.messageRepo.Create(message); err != nil {
		return nil, err
	}
	
	// Update chat timestamp
	chat.UpdatedAt = time.Now()
	s.chatRepo.Update(chat)
	
	// Broadcast to other participant
	s.broadcastMessage(chatID, senderID, message)
	
	return message, nil
}

// broadcastMessage broadcasts message to other participant
func (s *MarketplaceChatService) broadcastMessage(
	chatID, senderID string,
	message *Message,
) {
	chat, _ := s.chatRepo.GetByID(chatID)
	if chat == nil {
		return
	}
	
	recipientID := chat.BuyerID
	if chat.BuyerID == senderID {
		recipientID = chat.SellerID
	}
	
	s.connMutex.RLock()
	users, exists := s.connections[chatID]
	s.connMutex.RUnlock()
	
	if exists {
		if conn, userExists := users[recipientID]; userExists {
			select {
			case conn <- message:
			default:
				// Buffer full
			}
		}
	}
}

// MarkAsRead marks a message as read
func (s *MarketplaceChatService) MarkAsRead(messageID, userID string) error {
	message, err := s.messageRepo.GetByID(messageID)
	if err != nil {
		return err
	}
	
	// Don't mark own messages as read
	if message.SenderID == userID {
		return nil
	}
	
	// Check if already read
	existing := s.readRepo.GetByMessageAndUser(messageID, userID)
	if existing != nil {
		return nil
	}
	
	messageRead := &MessageRead{
		ID:        generateID(),
		MessageID: messageID,
		UserID:    userID,
		ReadAt:    time.Now(),
	}
	
	if err := s.readRepo.Create(messageRead); err != nil {
		return err
	}
	
	// Update message read status
	message.IsRead = true
	s.messageRepo.Update(message)
	
	// Update participant last read
	chat, _ := s.chatRepo.GetByID(message.ChatID)
	if chat != nil {
		participant := s.participantRepo.GetByChatAndUser(message.ChatID, userID)
		if participant != nil {
			participant.LastReadAt = time.Now()
			s.participantRepo.Update(participant)
		}
	}
	
	return nil
}

// GetChatHistory returns chat message history
func (s *MarketplaceChatService) GetChatHistory(
	chatID string,
	limit, offset int,
) ([]*Message, error) {
	return s.messageRepo.GetByChatID(chatID, limit, offset), nil
}

// GetUserChats returns all chats for a user
func (s *MarketplaceChatService) GetUserChats(userID string) ([]*Chat, error) {
	return s.chatRepo.GetByUserID(userID), nil
}

// RegisterConnection registers WebSocket connection
func (s *MarketplaceChatService) RegisterConnection(
	chatID, userID string,
	messageChan chan *Message,
) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	
	if s.connections[chatID] == nil {
		s.connections[chatID] = make(map[string]chan *Message)
	}
	
	s.connections[chatID][userID] = messageChan
}

// UnregisterConnection unregisters connection
func (s *MarketplaceChatService) UnregisterConnection(chatID, userID string) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	
	if users, exists := s.connections[chatID]; exists {
		delete(users, userID)
		if len(users) == 0 {
			delete(s.connections, chatID)
		}
	}
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ChatRepository interface {
	Create(chat *Chat) error
	GetByID(id string) (*Chat, error)
	FindByParticipants(buyerID, sellerID, productID, orderID string) *Chat
	GetByUserID(userID string) []*Chat
	Update(chat *Chat) error
}

type MessageRepository interface {
	Create(message *Message) error
	GetByID(id string) (*Message, error)
	GetByChatID(chatID string, limit, offset int) []*Message
	Update(message *Message) error
}

type ReadRepository interface {
	Create(read *MessageRead) error
	GetByMessageAndUser(messageID, userID string) *MessageRead
}

type ParticipantRepository interface {
	Add(participant *ChatParticipant) error
	GetByChatAndUser(chatID, userID string) *ChatParticipant
	Update(participant *ChatParticipant) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Chat Linking**: "I link chats to products and orders for context"
2. **Read Receipts**: "I track read status per user"
3. **Real-time Delivery**: "I use WebSocket for real-time message delivery"
4. **Participant Management**: "I track participants and last read times"

---

## 💡 Key Design Decisions

- **Chat Context**: Link to products/orders
- **Read Tracking**: Track reads per user
- **WebSocket Broadcasting**: Real-time message delivery
- **Participant Management**: Track active participants
