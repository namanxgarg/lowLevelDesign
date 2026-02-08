# 🏆 Online Gaming Leaderboard System - LLD Interview Solution

## 📋 Problem Statement

Design a leaderboard system for online games where:
- Players can submit scores
- View top players
- Get player rank
- Support multiple game modes
- Real-time updates

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Score type? (Higher is better, lower is better)
2. Time-based leaderboards? (Daily, weekly, all-time)
3. Multiple game modes?
4. Real-time updates?
5. Tie-breaking rules?

**Functional Requirements:**
- Submit score
- Get top players
- Get player rank
- Get player score
- Clear leaderboard (time-based)

**Non-Functional:**
- Fast rank retrieval
- Handle millions of scores
- Real-time updates

---

### Step 2: Entity Design

**Entities:**

1. **Score**
   - ID, PlayerID, GameMode, Score, SubmittedAt

2. **Leaderboard**
   - GameMode, Type, Scores (sorted)

**Enums:**
- LeaderboardType: DAILY, WEEKLY, MONTHLY, ALL_TIME
- ScoreOrder: HIGHEST_FIRST, LOWEST_FIRST

---

### Step 3: Service & Pattern Design

**Main Service: LeaderboardService**

**Key Methods:**
- `SubmitScore(playerID, gameMode, score)` - Submit score
- `GetTopPlayers(gameMode, type, limit)` - Get top players
- `GetPlayerRank(playerID, gameMode, type)` - Get rank
- `GetPlayerScore(playerID, gameMode, type)` - Get score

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

type LeaderboardType string

const (
	DAILY    LeaderboardType = "DAILY"
	WEEKLY   LeaderboardType = "WEEKLY"
	MONTHLY  LeaderboardType = "MONTHLY"
	ALL_TIME LeaderboardType = "ALL_TIME"
)

type Score struct {
	ID          string
	PlayerID    string
	GameMode    string
	Score       int
	SubmittedAt time.Time
}

type LeaderboardEntry struct {
	PlayerID string
	Score    int
	Rank     int
}

type LeaderboardService struct {
	scoreRepo ScoreRepository
	
	// In-memory leaderboards: gameMode+type -> sorted scores
	leaderboards map[string][]*LeaderboardEntry
	mu           sync.RWMutex
}

func NewLeaderboardService(scoreRepo ScoreRepository) *LeaderboardService {
	return &LeaderboardService{
		scoreRepo:   scoreRepo,
		leaderboards: make(map[string][]*LeaderboardEntry),
	}
}

// SubmitScore submits a score
func (s *LeaderboardService) SubmitScore(
	playerID, gameMode string,
	score int,
) error {
	scoreRecord := &Score{
		ID:          generateID(),
		PlayerID:    playerID,
		GameMode:    gameMode,
		Score:       score,
		SubmittedAt: time.Now(),
	}
	
	if err := s.scoreRepo.Create(scoreRecord); err != nil {
		return err
	}
	
	// Update leaderboards
	s.updateLeaderboards(gameMode, playerID, score)
	
	return nil
}

// updateLeaderboards updates all leaderboard types
func (s *LeaderboardService) updateLeaderboards(
	gameMode, playerID string,
	score int,
) {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	types := []LeaderboardType{DAILY, WEEKLY, MONTHLY, ALL_TIME}
	
	for _, lbType := range types {
		key := fmt.Sprintf("%s:%s", gameMode, lbType)
		
		// Get existing leaderboard
		entries := s.leaderboards[key]
		
		// Find or create entry
		found := false
		for i, entry := range entries {
			if entry.PlayerID == playerID {
				// Update if score is better
				if score > entry.Score {
					entries[i].Score = score
				}
				found = true
				break
			}
		}
		
		if !found {
			entries = append(entries, &LeaderboardEntry{
				PlayerID: playerID,
				Score:    score,
			})
		}
		
		// Sort by score (descending)
		sort.Slice(entries, func(i, j int) bool {
			return entries[i].Score > entries[j].Score
		})
		
		// Update ranks
		for i := range entries {
			entries[i].Rank = i + 1
		}
		
		s.leaderboards[key] = entries
	}
}

// GetTopPlayers returns top players
func (s *LeaderboardService) GetTopPlayers(
	gameMode string,
	lbType LeaderboardType,
	limit int,
) ([]*LeaderboardEntry, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	
	key := fmt.Sprintf("%s:%s", gameMode, lbType)
	entries := s.leaderboards[key]
	
	if len(entries) == 0 {
		// Load from database if not in memory
		entries = s.loadLeaderboard(gameMode, lbType)
	}
	
	if limit > len(entries) {
		limit = len(entries)
	}
	
	return entries[:limit], nil
}

// GetPlayerRank returns player's rank
func (s *LeaderboardService) GetPlayerRank(
	playerID, gameMode string,
	lbType LeaderboardType,
) (int, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	
	key := fmt.Sprintf("%s:%s", gameMode, lbType)
	entries := s.leaderboards[key]
	
	for _, entry := range entries {
		if entry.PlayerID == playerID {
			return entry.Rank, nil
		}
	}
	
	return 0, errors.New("player not found in leaderboard")
}

// loadLeaderboard loads leaderboard from database
func (s *LeaderboardService) loadLeaderboard(
	gameMode string,
	lbType LeaderboardType,
) []*LeaderboardEntry {
	// Get scores based on type
	var cutoffTime time.Time
	now := time.Now()
	
	switch lbType {
	case DAILY:
		cutoffTime = now.AddDate(0, 0, -1)
	case WEEKLY:
		cutoffTime = now.AddDate(0, 0, -7)
	case MONTHLY:
		cutoffTime = now.AddDate(0, -1, 0)
	case ALL_TIME:
		cutoffTime = time.Time{}
	}
	
	scores := s.scoreRepo.GetTopScores(gameMode, cutoffTime, 1000)
	
	// Aggregate by player (best score per player)
	playerScores := make(map[string]int)
	for _, score := range scores {
		if score.Score > playerScores[score.PlayerID] {
			playerScores[score.PlayerID] = score.Score
		}
	}
	
	// Convert to entries
	entries := []*LeaderboardEntry{}
	for playerID, score := range playerScores {
		entries = append(entries, &LeaderboardEntry{
			PlayerID: playerID,
			Score:    score,
		})
	}
	
	// Sort
	sort.Slice(entries, func(i, j int) bool {
		return entries[i].Score > entries[j].Score
	})
	
	// Assign ranks
	for i := range entries {
		entries[i].Rank = i + 1
	}
	
	return entries
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ScoreRepository interface {
	Create(score *Score) error
	GetTopScores(gameMode string, since time.Time, limit int) []*Score
	GetByPlayerID(playerID string) []*Score
}
```

---

## 🎯 Interview Presentation Tips

1. **In-Memory Caching**: "I maintain leaderboards in memory for fast access"
2. **Time-Based**: "I support daily, weekly, monthly, and all-time leaderboards"
3. **Rank Calculation**: "I calculate ranks after sorting by score"
4. **Scalability**: "For scale, use Redis Sorted Sets"

---

## 💡 Key Design Decisions

- **In-Memory Leaderboards**: Fast access with periodic DB sync
- **Time-Based Filtering**: Filter scores by time period
- **Player Aggregation**: Best score per player
- **Rank Assignment**: Assign ranks after sorting
