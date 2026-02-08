# 🔔 Scalable Notification System - LLD Interview Solution

## 📋 Problem Statement

Design a notification system that:
- Sends notifications via multiple channels (Email, SMS, Push)
- Supports different notification types
- Handles high volume
- Tracks delivery status
- Supports user preferences

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. What channels? (Email, SMS, Push, In-app)
2. Notification types? (Order, Payment, Social)
3. User preferences? (Opt-in/opt-out)
4. Delivery guarantees? (At-least-once, exactly-once)
5. Retry mechanism?

**Functional Requirements:**
- Send notification (multi-channel)
- Get notification history
- Update user preferences
- Track delivery status
- Retry failed notifications

**Non-Functional:**
- High throughput
- Low latency
- Reliable delivery

---

### Step 2: Entity Design

**Entities:**

1. **Notification**
   - ID, UserID, Type, Title, Body, Channel, Status, CreatedAt, SentAt

2. **UserPreference**
   - ID, UserID, Channel, NotificationType, IsEnabled

3. **NotificationTemplate**
   - ID, Type, Channel, Subject, Body

**Enums:**
- NotificationType: ORDER, PAYMENT, SOCIAL, SYSTEM
- Channel: EMAIL, SMS, PUSH, IN_APP
- NotificationStatus: PENDING, SENT, FAILED, DELIVERED

---

### Step 3: Service & Pattern Design

**Main Service: NotificationService**

**Key Methods:**
- `SendNotification(userID, type, data)` - Send notification
- `SendBulkNotification(userIDs, type, data)` - Bulk send
- `GetNotifications(userID, limit, offset)` - Get history
- `UpdatePreference(userID, channel, type, enabled)` - Update preference
- `RetryFailedNotifications()` - Retry failed

**Design Patterns:**
- **Strategy Pattern**: Different channel handlers
- **Template Pattern**: Notification templates
- **Queue Pattern**: Async processing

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

type NotificationType string

const (
	ORDER   NotificationType = "ORDER"
	PAYMENT NotificationType = "PAYMENT"
	SOCIAL  NotificationType = "SOCIAL"
	SYSTEM  NotificationType = "SYSTEM"
)

type Channel string

const (
	EMAIL  Channel = "EMAIL"
	SMS    Channel = "SMS"
	PUSH   Channel = "PUSH"
	IN_APP Channel = "IN_APP"
)

type NotificationStatus string

const (
	PENDING   NotificationStatus = "PENDING"
	SENT      NotificationStatus = "SENT"
	FAILED    NotificationStatus = "FAILED"
	DELIVERED NotificationStatus = "DELIVERED"
)

type Notification struct {
	ID        string
	UserID    string
	Type      NotificationType
	Title     string
	Body      string
	Channel   Channel
	Status    NotificationStatus
	CreatedAt time.Time
	SentAt    *time.Time
	RetryCount int
}

type UserPreference struct {
	ID             string
	UserID         string
	Channel        Channel
	NotificationType NotificationType
	IsEnabled      bool
}

type NotificationTemplate struct {
	ID      string
	Type    NotificationType
	Channel Channel
	Subject string
	Body    string
}

type NotificationService struct {
	notificationRepo NotificationRepository
	preferenceRepo   PreferenceRepository
	templateRepo    TemplateRepository
	
	// Channel handlers
	emailHandler EmailHandler
	smsHandler   SMSHandler
	pushHandler  PushHandler
	
	// Queue for async processing
	notificationQueue chan *Notification
	workers          int
	wg               sync.WaitGroup
}

func NewNotificationService(
	notificationRepo NotificationRepository,
	preferenceRepo PreferenceRepository,
	templateRepo TemplateRepository,
	emailHandler EmailHandler,
	smsHandler SMSHandler,
	pushHandler PushHandler,
) *NotificationService {
	service := &NotificationService{
		notificationRepo: notificationRepo,
		preferenceRepo:   preferenceRepo,
		templateRepo:     templateRepo,
		emailHandler:     emailHandler,
		smsHandler:       smsHandler,
		pushHandler:      pushHandler,
		notificationQueue: make(chan *Notification, 1000),
		workers:          10,
	}
	
	// Start workers
	service.startWorkers()
	
	return service
}

// SendNotification sends a notification
func (s *NotificationService) SendNotification(
	userID string,
	notificationType NotificationType,
	data map[string]interface{},
	channels []Channel,
) error {
	// Get user preferences
	preferences := s.preferenceRepo.GetByUserID(userID)
	
	// Filter channels based on preferences
	allowedChannels := s.filterChannelsByPreference(channels, preferences, notificationType)
	
	if len(allowedChannels) == 0 {
		return errors.New("no enabled channels")
	}
	
	// Get template
	template := s.templateRepo.GetByTypeAndChannel(notificationType, allowedChannels[0])
	if template == nil {
		return errors.New("template not found")
	}
	
	// Create notifications for each channel
	for _, channel := range allowedChannels {
		notification := &Notification{
			ID:         generateID(),
			UserID:     userID,
			Type:       notificationType,
			Title:      s.renderTemplate(template.Subject, data),
			Body:       s.renderTemplate(template.Body, data),
			Channel:    channel,
			Status:     PENDING,
			CreatedAt:  time.Now(),
			RetryCount: 0,
		}
		
		// Save notification
		if err := s.notificationRepo.Create(notification); err != nil {
			continue
		}
		
		// Queue for processing
		select {
		case s.notificationQueue <- notification:
		default:
			// Queue full, handle error
		}
	}
	
	return nil
}

// startWorkers starts worker goroutines
func (s *NotificationService) startWorkers() {
	for i := 0; i < s.workers; i++ {
		s.wg.Add(1)
		go s.worker()
	}
}

// worker processes notifications from queue
func (s *NotificationService) worker() {
	defer s.wg.Done()
	
	for notification := range s.notificationQueue {
		s.processNotification(notification)
	}
}

// processNotification processes a single notification
func (s *NotificationService) processNotification(notification *Notification) {
	var err error
	
	switch notification.Channel {
	case EMAIL:
		err = s.emailHandler.Send(notification.UserID, notification.Title, notification.Body)
	case SMS:
		err = s.smsHandler.Send(notification.UserID, notification.Body)
	case PUSH:
		err = s.pushHandler.Send(notification.UserID, notification.Title, notification.Body)
	case IN_APP:
		// In-app notifications are always successful
		err = nil
	}
	
	if err != nil {
		notification.Status = FAILED
		notification.RetryCount++
		
		// Retry if retry count < max
		if notification.RetryCount < 3 {
			// Schedule retry (exponential backoff)
			go func(n *Notification) {
				time.Sleep(time.Duration(n.RetryCount) * time.Minute)
				s.notificationQueue <- n
			}(notification)
		}
	} else {
		now := time.Now()
		notification.Status = SENT
		notification.SentAt = &now
	}
	
	s.notificationRepo.Update(notification)
}

// filterChannelsByPreference filters channels based on user preferences
func (s *NotificationService) filterChannelsByPreference(
	channels []Channel,
	preferences []*UserPreference,
	notificationType NotificationType,
) []Channel {
	allowedChannels := []Channel{}
	
	preferenceMap := make(map[string]bool)
	for _, pref := range preferences {
		key := fmt.Sprintf("%s:%s", pref.Channel, pref.NotificationType)
		preferenceMap[key] = pref.IsEnabled
	}
	
	for _, channel := range channels {
		key := fmt.Sprintf("%s:%s", channel, notificationType)
		if enabled, exists := preferenceMap[key]; !exists || enabled {
			allowedChannels = append(allowedChannels, channel)
		}
	}
	
	return allowedChannels
}

// renderTemplate renders template with data (simplified)
func (s *NotificationService) renderTemplate(template string, data map[string]interface{}) string {
	// In production, use proper templating engine
	return template
}

// GetNotifications returns notification history
func (s *NotificationService) GetNotifications(userID string, limit, offset int) ([]*Notification, error) {
	return s.notificationRepo.GetByUserID(userID, limit, offset), nil
}

// UpdatePreference updates user preference
func (s *NotificationService) UpdatePreference(
	userID string,
	channel Channel,
	notificationType NotificationType,
	enabled bool,
) error {
	preference := &UserPreference{
		ID:              generateID(),
		UserID:          userID,
		Channel:         channel,
		NotificationType: notificationType,
		IsEnabled:       enabled,
	}
	
	return s.preferenceRepo.CreateOrUpdate(preference)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Handler interfaces
type EmailHandler interface {
	Send(userID, subject, body string) error
}

type SMSHandler interface {
	Send(userID, message string) error
}

type PushHandler interface {
	Send(userID, title, body string) error
}

// Repository interfaces
type NotificationRepository interface {
	Create(notification *Notification) error
	Update(notification *Notification) error
	GetByUserID(userID string, limit, offset int) []*Notification
}

type PreferenceRepository interface {
	CreateOrUpdate(preference *UserPreference) error
	GetByUserID(userID string) []*UserPreference
}

type TemplateRepository interface {
	GetByTypeAndChannel(notificationType NotificationType, channel Channel) *NotificationTemplate
}
```

---

## 🎯 Interview Presentation Tips

1. **Async Processing**: "I use worker pool pattern for async notification processing"
2. **Channel Strategy**: "I support multiple channels via strategy pattern"
3. **User Preferences**: "I filter channels based on user preferences"
4. **Retry Logic**: "I implement exponential backoff for failed notifications"

---

## 💡 Key Design Decisions

- **Worker Pool**: Process notifications asynchronously
- **Channel Handlers**: Strategy pattern for different channels
- **User Preferences**: Opt-in/opt-out per channel and type
- **Retry Mechanism**: Exponential backoff for failed notifications
