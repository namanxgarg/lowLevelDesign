# 🎥 Live Streaming & Chat Moderation System - LLD Interview Solution

## 📋 Problem Statement

Design a live streaming system with chat moderation where:
- Stream live video
- Real-time chat
- Moderate chat messages
- Ban users
- Handle high concurrency

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Streaming protocol? (HLS, WebRTC)
2. Chat moderation rules?
3. Ban duration?
4. Message rate limiting?
5. Real-time requirements?

**Functional Requirements:**
- Start stream
- Send chat message
- Moderate message
- Ban user
- View stream
- Get chat history

**Non-Functional:**
- Low latency
- Handle high concurrency
- Real-time moderation

---

### Step 2: Entity Design

**Entities:**

1. **Stream**
   - ID, StreamerID, Title, Status, StreamURL, ViewerCount, StartedAt

2. **ChatMessage**
   - ID, StreamID, UserID, Message, Status, CreatedAt

3. **ModerationRule**
   - ID, Keyword, Action, IsActive

4. **Ban**
   - ID, UserID, StreamID, Reason, BannedUntil, CreatedAt

**Enums:**
- StreamStatus: LIVE, ENDED, SCHEDULED
- MessageStatus: PENDING, APPROVED, REJECTED, DELETED
- ModerationAction: DELETE, WARN, BAN

---

### Step 3: Service & Pattern Design

**Main Service: StreamingService**

**Key Methods:**
- `StartStream(streamerID, title, streamURL)` - Start
- `SendMessage(streamID, userID, message)` - Send
- `ModerateMessage(messageID)` - Moderate
- `BanUser(streamID, userID, reason, duration)` - Ban
- `GetChatHistory(streamID, limit)` - Get history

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

type StreamStatus string

const (
	LIVE      StreamStatus = "LIVE"
	ENDED     StreamStatus = "ENDED"
	SCHEDULED StreamStatus = "SCHEDULED"
)

type MessageStatus string

const (
	PENDING  MessageStatus = "PENDING"
	APPROVED MessageStatus = "APPROVED"
	REJECTED MessageStatus = "REJECTED"
	DELETED  MessageStatus = "DELETED"
)

type ModerationAction string

const (
	DELETE ModerationAction = "DELETE"
	WARN   ModerationAction = "WARN"
	BAN    ModerationAction = "BAN"
)

type Stream struct {
	ID          string
	StreamerID  string
	Title       string
	Status      StreamStatus
	StreamURL   string
	ViewerCount int
	StartedAt   time.Time
}

type ChatMessage struct {
	ID        string
	StreamID  string
	UserID    string
	Message   string
	Status    MessageStatus
	CreatedAt time.Time
}

type ModerationRule struct {
	ID       string
	Keyword  string
	Action   ModerationAction
	IsActive bool
}

type Ban struct {
	ID         string
	UserID     string
	StreamID   string
	Reason     string
	BannedUntil time.Time
	CreatedAt  time.Time
}

type StreamingService struct {
	streamRepo    StreamRepository
	messageRepo   MessageRepository
	ruleRepo      RuleRepository
	banRepo       BanRepository
	
	// Active connections: streamID -> userID -> connection
	connections   map[string]map[string]chan *ChatMessage
	connMutex     sync.RWMutex
	
	// Rate limiting: userID -> message timestamps
	rateLimits    map[string][]time.Time
	rateMutex     sync.Mutex
}

func NewStreamingService(
	streamRepo StreamRepository,
	messageRepo MessageRepository,
	ruleRepo RuleRepository,
	banRepo BanRepository,
) *StreamingService {
	return &StreamingService{
		streamRepo:  streamRepo,
		messageRepo: messageRepo,
		ruleRepo:    ruleRepo,
		banRepo:     banRepo,
		connections: make(map[string]map[string]chan *ChatMessage),
		rateLimits:  make(map[string][]time.Time),
	}
}

// StartStream starts a live stream
func (s *StreamingService) StartStream(
	streamerID, title, streamURL string,
) (*Stream, error) {
	stream := &Stream{
		ID:         generateID(),
		StreamerID: streamerID,
		Title:      title,
		Status:     LIVE,
		StreamURL:  streamURL,
		ViewerCount: 0,
		StartedAt:  time.Now(),
	}
	
	return stream, s.streamRepo.Create(stream)
}

// SendMessage sends a chat message
func (s *StreamingService) SendMessage(
	streamID, userID, message string,
) (*ChatMessage, error) {
	// Check if user is banned
	if s.isUserBanned(streamID, userID) {
		return nil, errors.New("user is banned")
	}
	
	// Rate limiting
	if !s.checkRateLimit(userID) {
		return nil, errors.New("rate limit exceeded")
	}
	
	// Moderate message
	status, action := s.moderateMessage(message)
	
	chatMessage := &ChatMessage{
		ID:        generateID(),
		StreamID:  streamID,
		UserID:    userID,
		Message:   message,
		Status:    status,
		CreatedAt: time.Now(),
	}
	
	if err := s.messageRepo.Create(chatMessage); err != nil {
		return nil, err
	}
	
	// Handle moderation action
	if action == BAN {
		s.BanUser(streamID, userID, "Violated moderation rules", 24*time.Hour)
	}
	
	// Broadcast if approved
	if status == APPROVED {
		s.broadcastMessage(streamID, userID, chatMessage)
	}
	
	return chatMessage, nil
}

// moderateMessage moderates a message
func (s *StreamingService) moderateMessage(message string) (MessageStatus, ModerationAction) {
	rules := s.ruleRepo.GetActiveRules()
	messageLower := strings.ToLower(message)
	
	for _, rule := range rules {
		if strings.Contains(messageLower, strings.ToLower(rule.Keyword)) {
			switch rule.Action {
			case DELETE:
				return REJECTED, DELETE
			case BAN:
				return REJECTED, BAN
			case WARN:
				return APPROVED, WARN
			}
		}
	}
	
	return APPROVED, ""
}

// checkRateLimit checks rate limit
func (s *StreamingService) checkRateLimit(userID string) bool {
	s.rateMutex.Lock()
	defer s.rateMutex.Unlock()
	
	now := time.Now()
	cutoff := now.Add(-1 * time.Minute)
	
	timestamps, exists := s.rateLimits[userID]
	if !exists {
		s.rateLimits[userID] = []time.Time{now}
		return true
	}
	
	// Remove old timestamps
	validTimestamps := []time.Time{}
	for _, ts := range timestamps {
		if ts.After(cutoff) {
			validTimestamps = append(validTimestamps, ts)
		}
	}
	
	if len(validTimestamps) >= 10 { // Max 10 messages per minute
		return false
	}
	
	validTimestamps = append(validTimestamps, now)
	s.rateLimits[userID] = validTimestamps
	
	return true
}

// isUserBanned checks if user is banned
func (s *StreamingService) isUserBanned(streamID, userID string) bool {
	ban := s.banRepo.GetActiveByStreamAndUser(streamID, userID)
	if ban == nil {
		return false
	}
	
	if time.Now().After(ban.BannedUntil) {
		return false // Ban expired
	}
	
	return true
}

// BanUser bans a user
func (s *StreamingService) BanUser(
	streamID, userID, reason string,
	duration time.Duration,
) error {
	ban := &Ban{
		ID:         generateID(),
		UserID:     userID,
		StreamID:   streamID,
		Reason:     reason,
		BannedUntil: time.Now().Add(duration),
		CreatedAt:  time.Now(),
	}
	
	return s.banRepo.Create(ban)
}

// broadcastMessage broadcasts message to viewers
func (s *StreamingService) broadcastMessage(
	streamID, senderUserID string,
	message *ChatMessage,
) {
	s.connMutex.RLock()
	users, exists := s.connections[streamID]
	s.connMutex.RUnlock()
	
	if !exists {
		return
	}
	
	for userID, conn := range users {
		if userID != senderUserID {
			select {
			case conn <- message:
			default:
				// Buffer full
			}
		}
	}
}

// RegisterConnection registers WebSocket connection
func (s *StreamingService) RegisterConnection(
	streamID, userID string,
	messageChan chan *ChatMessage,
) {
	s.connMutex.Lock()
	defer s.connMutex.Unlock()
	
	if s.connections[streamID] == nil {
		s.connections[streamID] = make(map[string]chan *ChatMessage)
	}
	
	s.connections[streamID][userID] = messageChan
	
	// Update viewer count
	stream, _ := s.streamRepo.GetByID(streamID)
	if stream != nil {
		stream.ViewerCount = len(s.connections[streamID])
		s.streamRepo.Update(stream)
	}
}

// GetChatHistory returns chat history
func (s *StreamingService) GetChatHistory(streamID string, limit int) ([]*ChatMessage, error) {
	return s.messageRepo.GetByStreamID(streamID, limit), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type StreamRepository interface {
	Create(stream *Stream) error
	GetByID(id string) (*Stream, error)
	Update(stream *Stream) error
}

type MessageRepository interface {
	Create(message *ChatMessage) error
	GetByStreamID(streamID string, limit int) []*ChatMessage
	Update(message *ChatMessage) error
}

type RuleRepository interface {
	Create(rule *ModerationRule) error
	GetActiveRules() []*ModerationRule
}

type BanRepository interface {
	Create(ban *Ban) error
	GetActiveByStreamAndUser(streamID, userID string) *Ban
}
```

---

## 🎯 Interview Presentation Tips

1. **Real-time Moderation**: "I moderate messages in real-time using keyword rules"
2. **Rate Limiting**: "I limit messages to 10 per minute per user"
3. **Ban System**: "I support temporary bans with expiration"
4. **WebSocket Broadcasting**: "I use WebSocket for real-time chat delivery"

---

## 💡 Key Design Decisions

- **Keyword-Based Moderation**: Check messages against rules
- **Rate Limiting**: Prevent spam
- **Temporary Bans**: Support time-based bans
- **Real-time Broadcasting**: WebSocket for chat delivery
