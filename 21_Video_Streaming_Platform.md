# 🎬 Video Streaming Platform - LLD Interview Solution

## 📋 Problem Statement

Design a video streaming platform where users can:
- Upload videos
- Watch videos
- Like/comment on videos
- Subscribe to channels
- View recommendations

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Video formats supported?
2. Quality options? (360p, 720p, 1080p)
3. Live streaming?
4. Video processing pipeline?
5. Recommendation algorithm?

**Functional Requirements:**
- Upload video
- Watch video
- Like/comment
- Subscribe to channel
- Get recommendations
- Search videos

**Non-Functional:**
- Handle large video files
- Fast video delivery
- Real-time comments

---

### Step 2: Entity Design

**Entities:**

1. **Video**
   - ID, ChannelID, Title, Description, Duration, Views, Likes, UploadDate, Status

2. **Channel**
   - ID, UserID, Name, SubscriberCount, VideoCount

3. **Comment**
   - ID, VideoID, UserID, Text, CreatedAt, LikeCount

4. **Subscription**
   - ID, UserID, ChannelID, SubscribedAt

5. **VideoView**
   - ID, VideoID, UserID, WatchedAt, WatchDuration

**Enums:**
- VideoStatus: PROCESSING, PUBLISHED, PRIVATE, DELETED

---

### Step 3: Service & Pattern Design

**Main Service: VideoService**

**Key Methods:**
- `UploadVideo(channelID, title, description)` - Upload video
- `WatchVideo(videoID, userID)` - Watch video
- `LikeVideo(videoID, userID)` - Like video
- `CommentOnVideo(videoID, userID, text)` - Comment
- `SubscribeToChannel(userID, channelID)` - Subscribe
- `GetRecommendations(userID, limit)` - Get recommendations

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

type VideoStatus string

const (
	PROCESSING VideoStatus = "PROCESSING"
	PUBLISHED  VideoStatus = "PUBLISHED"
	PRIVATE    VideoStatus = "PRIVATE"
	DELETED    VideoStatus = "DELETED"
)

type Video struct {
	ID          string
	ChannelID   string
	Title       string
	Description string
	Duration    int // seconds
	Views       int
	Likes       int
	UploadDate  time.Time
	Status      VideoStatus
}

type Channel struct {
	ID             string
	UserID         string
	Name           string
	SubscriberCount int
	VideoCount     int
}

type Comment struct {
	ID        string
	VideoID   string
	UserID    string
	Text      string
	CreatedAt time.Time
	LikeCount int
}

type Subscription struct {
	ID          string
	UserID      string
	ChannelID   string
	SubscribedAt time.Time
}

type VideoView struct {
	ID            string
	VideoID       string
	UserID        string
	WatchedAt     time.Time
	WatchDuration int // seconds
}

type VideoService struct {
	videoRepo      VideoRepository
	channelRepo   ChannelRepository
	commentRepo   CommentRepository
	subscriptionRepo SubscriptionRepository
	viewRepo      ViewRepository
	
	mu sync.Mutex
}

func NewVideoService(
	videoRepo VideoRepository,
	channelRepo ChannelRepository,
	commentRepo CommentRepository,
	subscriptionRepo SubscriptionRepository,
	viewRepo ViewRepository,
) *VideoService {
	return &VideoService{
		videoRepo:       videoRepo,
		channelRepo:     channelRepo,
		commentRepo:     commentRepo,
		subscriptionRepo: subscriptionRepo,
		viewRepo:        viewRepo,
	}
}

// UploadVideo uploads a video
func (s *VideoService) UploadVideo(
	channelID, title, description string,
) (*Video, error) {
	video := &Video{
		ID:          generateID(),
		ChannelID:   channelID,
		Title:       title,
		Description: description,
		Status:      PROCESSING,
		UploadDate:  time.Now(),
		Views:       0,
		Likes:       0,
	}
	
	if err := s.videoRepo.Create(video); err != nil {
		return nil, err
	}
	
	// In production, trigger video processing pipeline
	// For now, mark as published after processing
	go func() {
		time.Sleep(5 * time.Second) // Simulate processing
		video.Status = PUBLISHED
		s.videoRepo.Update(video)
	}()
	
	return video, nil
}

// WatchVideo records a video view
func (s *VideoService) WatchVideo(videoID, userID string) error {
	video, err := s.videoRepo.GetByID(videoID)
	if err != nil {
		return err
	}
	
	if video.Status != PUBLISHED {
		return errors.New("video not available")
	}
	
	// Record view
	view := &VideoView{
		ID:        generateID(),
		VideoID:   videoID,
		UserID:    userID,
		WatchedAt: time.Now(),
	}
	
	if err := s.viewRepo.Create(view); err != nil {
		return err
	}
	
	// Increment view count
	s.mu.Lock()
	video.Views++
	s.mu.Unlock()
	
	return s.videoRepo.Update(video)
}

// LikeVideo likes a video
func (s *VideoService) LikeVideo(videoID, userID string) error {
	video, err := s.videoRepo.GetByID(videoID)
	if err != nil {
		return err
	}
	
	// Check if already liked (in production, maintain like table)
	s.mu.Lock()
	video.Likes++
	s.mu.Unlock()
	
	return s.videoRepo.Update(video)
}

// CommentOnVideo adds a comment
func (s *VideoService) CommentOnVideo(videoID, userID, text string) (*Comment, error) {
	comment := &Comment{
		ID:        generateID(),
		VideoID:   videoID,
		UserID:    userID,
		Text:      text,
		CreatedAt: time.Now(),
		LikeCount: 0,
	}
	
	return comment, s.commentRepo.Create(comment)
}

// SubscribeToChannel subscribes to a channel
func (s *VideoService) SubscribeToChannel(userID, channelID string) error {
	// Check if already subscribed
	if s.subscriptionRepo.IsSubscribed(userID, channelID) {
		return errors.New("already subscribed")
	}
	
	subscription := &Subscription{
		ID:          generateID(),
		UserID:      userID,
		ChannelID:   channelID,
		SubscribedAt: time.Now(),
	}
	
	if err := s.subscriptionRepo.Create(subscription); err != nil {
		return err
	}
	
	// Update subscriber count
	channel, _ := s.channelRepo.GetByID(channelID)
	if channel != nil {
		channel.SubscriberCount++
		s.channelRepo.Update(channel)
	}
	
	return nil
}

// GetRecommendations returns video recommendations
func (s *VideoService) GetRecommendations(userID string, limit int) ([]*Video, error) {
	// Simple recommendation: popular videos
	// In production, use ML-based recommendations
	videos := s.videoRepo.GetPopular(limit)
	return videos, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type VideoRepository interface {
	Create(video *Video) error
	GetByID(id string) (*Video, error)
	GetPopular(limit int) []*Video
	Update(video *Video) error
}

type ChannelRepository interface {
	Create(channel *Channel) error
	GetByID(id string) (*Channel, error)
	Update(channel *Channel) error
}

type CommentRepository interface {
	Create(comment *Comment) error
	GetByVideoID(videoID string) []*Comment
}

type SubscriptionRepository interface {
	Create(subscription *Subscription) error
	IsSubscribed(userID, channelID string) bool
	GetSubscriptionsByUser(userID string) []*Subscription
}

type ViewRepository interface {
	Create(view *VideoView) error
	GetByVideoID(videoID string) []*VideoView
}
```

---

## 🎯 Interview Presentation Tips

1. **Video Processing**: "I handle video processing asynchronously"
2. **View Tracking**: "I record views and increment counters"
3. **Recommendations**: "I use popularity-based (can be enhanced with ML)"
4. **Subscriptions**: "I track subscriptions and update counts"

---

## 💡 Key Design Decisions

- **Async Processing**: Handle video processing in background
- **View Tracking**: Record views for analytics
- **Like/Comment**: Support engagement features
- **Subscriptions**: Track channel subscriptions
