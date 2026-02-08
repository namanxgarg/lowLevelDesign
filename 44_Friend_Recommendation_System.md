# 👥 Social Network Friend Recommendation System - LLD Interview Solution

## 📋 Problem Statement

Design a friend recommendation system where:
- Recommend friends based on mutual connections
- Recommend based on interests
- Recommend based on location
- Rank recommendations
- Handle privacy settings

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Recommendation factors? (Mutual friends, interests, location)
2. Ranking algorithm?
3. Privacy considerations?
4. Real-time vs batch?
5. Recommendation freshness?

**Functional Requirements:**
- Get recommendations
- Rank recommendations
- Filter by privacy
- Update recommendations

**Non-Functional:**
- Fast recommendation generation
- Handle large user base

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Name, Location, Interests, PrivacySettings

2. **Friendship**
   - ID, UserID1, UserID2, CreatedAt

3. **Recommendation**
   - ID, UserID, RecommendedUserID, Score, Reason, CreatedAt

**Enums:**
- RecommendationReason: MUTUAL_FRIENDS, COMMON_INTERESTS, SAME_LOCATION

---

### Step 3: Service & Pattern Design

**Main Service: RecommendationService**

**Key Methods:**
- `GetRecommendations(userID, limit)` - Get recommendations
- `CalculateScore(userID, candidateID)` - Calculate score
- `RankRecommendations(recommendations)` - Rank
- `UpdateRecommendations(userID)` - Update (background job)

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

type RecommendationReason string

const (
	MUTUAL_FRIENDS   RecommendationReason = "MUTUAL_FRIENDS"
	COMMON_INTERESTS RecommendationReason = "COMMON_INTERESTS"
	SAME_LOCATION    RecommendationReason = "SAME_LOCATION"
)

type User struct {
	ID              string
	Name            string
	Location        string
	Interests       []string
	PrivacySettings PrivacySettings
}

type PrivacySettings struct {
	ShowLocation    bool
	ShowInterests   bool
	AllowRecommendations bool
}

type Friendship struct {
	ID        string
	UserID1   string
	UserID2   string
	CreatedAt time.Time
}

type Recommendation struct {
	ID               string
	UserID           string
	RecommendedUserID string
	Score            float64
	Reason           RecommendationReason
	CreatedAt        time.Time
}

type RecommendationService struct {
	userRepo        UserRepository
	friendshipRepo  FriendshipRepository
	recommendationRepo RecommendationRepository
	
	mu sync.Mutex
}

func NewRecommendationService(
	userRepo UserRepository,
	friendshipRepo FriendshipRepository,
	recommendationRepo RecommendationRepository,
) *RecommendationService {
	return &RecommendationService{
		userRepo:        userRepo,
		friendshipRepo:  friendshipRepo,
		recommendationRepo: recommendationRepo,
	}
}

// GetRecommendations returns friend recommendations
func (s *RecommendationService) GetRecommendations(
	userID string,
	limit int,
) ([]*Recommendation, error) {
	// Get cached recommendations
	recommendations := s.recommendationRepo.GetByUserID(userID, limit*2)
	
	if len(recommendations) == 0 {
		// Generate recommendations
		recommendations = s.generateRecommendations(userID)
	}
	
	// Rank and filter
	ranked := s.rankRecommendations(recommendations)
	
	if limit > len(ranked) {
		limit = len(ranked)
	}
	
	return ranked[:limit], nil
}

// generateRecommendations generates recommendations
func (s *RecommendationService) generateRecommendations(userID string) []*Recommendation {
	user, _ := s.userRepo.GetByID(userID)
	if user == nil {
		return []*Recommendation{}
	}
	
	// Get existing friends
	friends := s.friendshipRepo.GetFriends(userID)
	friendMap := make(map[string]bool)
	for _, friend := range friends {
		friendMap[friend] = true
	}
	
	// Get all users (excluding self and friends)
	allUsers := s.userRepo.GetAll()
	candidates := []*User{}
	
	for _, candidate := range allUsers {
		if candidate.ID != userID && !friendMap[candidate.ID] {
			// Check privacy
			if candidate.PrivacySettings.AllowRecommendations {
				candidates = append(candidates, candidate)
			}
		}
	}
	
	recommendations := []*Recommendation{}
	for _, candidate := range candidates {
		score, reason := s.calculateScore(user, candidate, friendMap)
		
		if score > 0 {
			recommendation := &Recommendation{
				ID:               generateID(),
				UserID:           userID,
				RecommendedUserID: candidate.ID,
				Score:            score,
				Reason:           reason,
				CreatedAt:        time.Now(),
			}
			recommendations = append(recommendations, recommendation)
		}
	}
	
	// Cache recommendations
	for _, rec := range recommendations {
		s.recommendationRepo.Create(rec)
	}
	
	return recommendations
}

// calculateScore calculates recommendation score
func (s *RecommendationService) calculateScore(
	user, candidate *User,
	friendMap map[string]bool,
) (float64, RecommendationReason) {
	score := 0.0
	reason := MUTUAL_FRIENDS
	
	// Mutual friends score
	candidateFriends := s.friendshipRepo.GetFriends(candidate.ID)
	mutualCount := 0
	for _, friendID := range candidateFriends {
		if friendMap[friendID] {
			mutualCount++
		}
	}
	
	if mutualCount > 0 {
		score += float64(mutualCount) * 10.0
		reason = MUTUAL_FRIENDS
	}
	
	// Common interests score
	if user.PrivacySettings.ShowInterests && candidate.PrivacySettings.ShowInterests {
		commonInterests := s.countCommonInterests(user.Interests, candidate.Interests)
		if commonInterests > 0 {
			score += float64(commonInterests) * 5.0
			if score == 0 {
				reason = COMMON_INTERESTS
			}
		}
	}
	
	// Same location score
	if user.PrivacySettings.ShowLocation && candidate.PrivacySettings.ShowLocation {
		if user.Location == candidate.Location {
			score += 3.0
			if score == 0 {
				reason = SAME_LOCATION
			}
		}
	}
	
	return score, reason
}

// countCommonInterests counts common interests
func (s *RecommendationService) countCommonInterests(
	interests1, interests2 []string,
) int {
	interestMap := make(map[string]bool)
	for _, interest := range interests1 {
		interestMap[interest] = true
	}
	
	count := 0
	for _, interest := range interests2 {
		if interestMap[interest] {
			count++
		}
	}
	
	return count
}

// rankRecommendations ranks recommendations by score
func (s *RecommendationService) rankRecommendations(
	recommendations []*Recommendation,
) []*Recommendation {
	sort.Slice(recommendations, func(i, j int) bool {
		return recommendations[i].Score > recommendations[j].Score
	})
	
	return recommendations
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type UserRepository interface {
	GetByID(id string) (*User, error)
	GetAll() []*User
}

type FriendshipRepository interface {
	Create(friendship *Friendship) error
	GetFriends(userID string) []string
	AreFriends(userID1, userID2 string) bool
}

type RecommendationRepository interface {
	Create(recommendation *Recommendation) error
	GetByUserID(userID string, limit int) []*Recommendation
	DeleteByUserID(userID string) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Scoring Algorithm**: "I calculate score based on mutual friends, interests, and location"
2. **Privacy Respect**: "I respect user privacy settings"
3. **Caching**: "I cache recommendations for performance"
4. **Ranking**: "I rank by score (highest first)"

---

## 💡 Key Design Decisions

- **Multi-Factor Scoring**: Combine multiple signals
- **Privacy Awareness**: Respect privacy settings
- **Recommendation Caching**: Cache for performance
- **Score-Based Ranking**: Sort by calculated score
