# 🎙️ Podcast Streaming & Recommendation Platform - LLD Interview Solution

## 📋 Problem Statement

Design a podcast platform where:
- Browse and search podcasts
- Subscribe to podcasts
- Play episodes
- Download for offline
- Get recommendations

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Podcast structure? (Show → Episodes)
2. Subscription model?
3. Offline downloads?
4. Playback position tracking?
5. Recommendation algorithm?

**Functional Requirements:**
- Search podcasts
- Subscribe to podcast
- Play episode
- Track playback position
- Download episode
- Get recommendations

**Non-Functional:**
- Fast search
- Handle large audio files

---

### Step 2: Entity Design

**Entities:**

1. **Podcast**
   - ID, Title, Author, Description, Category, SubscriberCount, EpisodeCount

2. **Episode**
   - ID, PodcastID, Title, Description, Duration, ReleaseDate, AudioURL

3. **Subscription**
   - ID, UserID, PodcastID, SubscribedAt

4. **Playback**
   - ID, UserID, EpisodeID, Position, LastPlayedAt

**Enums:**
- Category: TECHNOLOGY, BUSINESS, ENTERTAINMENT, EDUCATION, etc.

---

### Step 3: Service & Pattern Design

**Main Service: PodcastService**

**Key Methods:**
- `SearchPodcasts(query, category)` - Search
- `SubscribeToPodcast(userID, podcastID)` - Subscribe
- `GetEpisodes(podcastID, limit, offset)` - Get episodes
- `PlayEpisode(userID, episodeID)` - Play
- `UpdatePlaybackPosition(userID, episodeID, position)` - Update position
- `DownloadEpisode(episodeID)` - Download
- `GetRecommendations(userID)` - Recommendations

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

type Category string

const (
	TECHNOLOGY   Category = "TECHNOLOGY"
	BUSINESS     Category = "BUSINESS"
	ENTERTAINMENT Category = "ENTERTAINMENT"
	EDUCATION    Category = "EDUCATION"
)

type Podcast struct {
	ID             string
	Title          string
	Author         string
	Description    string
	Category       Category
	SubscriberCount int
	EpisodeCount   int
}

type Episode struct {
	ID          string
	PodcastID   string
	Title       string
	Description string
	Duration    int // seconds
	ReleaseDate time.Time
	AudioURL    string
}

type Subscription struct {
	ID          string
	UserID      string
	PodcastID   string
	SubscribedAt time.Time
}

type Playback struct {
	ID          string
	UserID      string
	EpisodeID   string
	Position    int // seconds
	LastPlayedAt time.Time
}

type PodcastService struct {
	podcastRepo     PodcastRepository
	episodeRepo     EpisodeRepository
	subscriptionRepo SubscriptionRepository
	playbackRepo    PlaybackRepository
	
	mu sync.Mutex
}

func NewPodcastService(
	podcastRepo PodcastRepository,
	episodeRepo EpisodeRepository,
	subscriptionRepo SubscriptionRepository,
	playbackRepo PlaybackRepository,
) *PodcastService {
	return &PodcastService{
		podcastRepo:     podcastRepo,
		episodeRepo:     episodeRepo,
		subscriptionRepo: subscriptionRepo,
		playbackRepo:    playbackRepo,
	}
}

// SearchPodcasts searches for podcasts
func (s *PodcastService) SearchPodcasts(query string, category Category) ([]*Podcast, error) {
	allPodcasts := s.podcastRepo.GetAll()
	
	results := []*Podcast{}
	queryLower := strings.ToLower(query)
	
	for _, podcast := range allPodcasts {
		// Category filter
		if category != "" && podcast.Category != category {
			continue
		}
		
		// Text search
		if query != "" {
			if !strings.Contains(strings.ToLower(podcast.Title), queryLower) &&
				!strings.Contains(strings.ToLower(podcast.Description), queryLower) {
				continue
			}
		}
		
		results = append(results, podcast)
	}
	
	return results, nil
}

// SubscribeToPodcast subscribes to a podcast
func (s *PodcastService) SubscribeToPodcast(userID, podcastID string) error {
	// Check if already subscribed
	if s.subscriptionRepo.IsSubscribed(userID, podcastID) {
		return errors.New("already subscribed")
	}
	
	subscription := &Subscription{
		ID:          generateID(),
		UserID:      userID,
		PodcastID:   podcastID,
		SubscribedAt: time.Now(),
	}
	
	if err := s.subscriptionRepo.Create(subscription); err != nil {
		return err
	}
	
	// Update subscriber count
	podcast, _ := s.podcastRepo.GetByID(podcastID)
	if podcast != nil {
		podcast.SubscriberCount++
		s.podcastRepo.Update(podcast)
	}
	
	return nil
}

// GetEpisodes returns episodes for a podcast
func (s *PodcastService) GetEpisodes(podcastID string, limit, offset int) ([]*Episode, error) {
	return s.episodeRepo.GetByPodcastID(podcastID, limit, offset), nil
}

// PlayEpisode plays an episode and tracks position
func (s *PodcastService) PlayEpisode(userID, episodeID string) (*Episode, error) {
	episode, err := s.episodeRepo.GetByID(episodeID)
	if err != nil {
		return nil, err
	}
	
	// Get or create playback record
	playback := s.playbackRepo.GetByUserAndEpisode(userID, episodeID)
	if playback == nil {
		playback = &Playback{
			ID:          generateID(),
			UserID:      userID,
			EpisodeID:   episodeID,
			Position:   0,
			LastPlayedAt: time.Now(),
		}
		s.playbackRepo.Create(playback)
	} else {
		playback.LastPlayedAt = time.Now()
		s.playbackRepo.Update(playback)
	}
	
	return episode, nil
}

// UpdatePlaybackPosition updates playback position
func (s *PodcastService) UpdatePlaybackPosition(
	userID, episodeID string,
	position int,
) error {
	playback := s.playbackRepo.GetByUserAndEpisode(userID, episodeID)
	if playback == nil {
		playback = &Playback{
			ID:          generateID(),
			UserID:      userID,
			EpisodeID:   episodeID,
			Position:    position,
			LastPlayedAt: time.Now(),
		}
		return s.playbackRepo.Create(playback)
	}
	
	playback.Position = position
	playback.LastPlayedAt = time.Now()
	
	return s.playbackRepo.Update(playback)
}

// GetSubscriptions returns user's subscribed podcasts
func (s *PodcastService) GetSubscriptions(userID string) ([]*Podcast, error) {
	subscriptions := s.subscriptionRepo.GetByUserID(userID)
	
	podcasts := []*Podcast{}
	for _, sub := range subscriptions {
		podcast, _ := s.podcastRepo.GetByID(sub.PodcastID)
		if podcast != nil {
			podcasts = append(podcasts, podcast)
		}
	}
	
	return podcasts, nil
}

// GetRecommendations returns podcast recommendations
func (s *PodcastService) GetRecommendations(userID string) ([]*Podcast, error) {
	// Simple recommendation: popular podcasts in subscribed categories
	subscriptions := s.subscriptionRepo.GetByUserID(userID)
	
	categories := make(map[Category]bool)
	for _, sub := range subscriptions {
		podcast, _ := s.podcastRepo.GetByID(sub.PodcastID)
		if podcast != nil {
			categories[podcast.Category] = true
		}
	}
	
	// Get popular podcasts in those categories
	allPodcasts := s.podcastRepo.GetAll()
	recommendations := []*Podcast{}
	
	for _, podcast := range allPodcasts {
		if categories[podcast.Category] && !s.subscriptionRepo.IsSubscribed(userID, podcast.ID) {
			recommendations = append(recommendations, podcast)
		}
	}
	
	return recommendations, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type PodcastRepository interface {
	Create(podcast *Podcast) error
	GetByID(id string) (*Podcast, error)
	GetAll() []*Podcast
	Update(podcast *Podcast) error
}

type EpisodeRepository interface {
	Create(episode *Episode) error
	GetByID(id string) (*Episode, error)
	GetByPodcastID(podcastID string, limit, offset int) []*Episode
}

type SubscriptionRepository interface {
	Create(subscription *Subscription) error
	IsSubscribed(userID, podcastID string) bool
	GetByUserID(userID string) []*Subscription
}

type PlaybackRepository interface {
	Create(playback *Playback) error
	GetByUserAndEpisode(userID, episodeID string) *Playback
	Update(playback *Playback) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Subscription Model**: "I track subscriptions and update subscriber counts"
2. **Playback Tracking**: "I maintain playback position for resume functionality"
3. **Recommendations**: "I recommend based on subscribed categories"
4. **Episode Management**: "I organize episodes by podcast"

---

## 💡 Key Design Decisions

- **Subscription Tracking**: Maintain user subscriptions
- **Playback Position**: Track position for resume
- **Category-Based Recommendations**: Recommend by category
- **Subscriber Count**: Maintain denormalized count
