# 🐦 Micro-blogging Service (Twitter-like) - LLD Interview Solution

## 📋 Problem Statement

Design a micro-blogging service where users can:
- Post tweets (280 characters)
- Follow other users
- View timeline (tweets from followed users)
- Retweet and like tweets
- Reply to tweets

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Character limit? (280 characters)
2. Can users edit tweets?
3. What about hashtags and mentions?
4. Timeline algorithm? (Chronological or ranked?)
5. Real-time updates?

**Functional Requirements:**
- Create tweet
- Follow/unfollow users
- View home timeline
- View user timeline
- Retweet
- Like tweet
- Reply to tweet
- Search tweets

**Non-Functional:**
- Fast timeline generation
- Handle millions of tweets
- Real-time feed updates

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Username, Email, Bio, FollowerCount, FollowingCount

2. **Tweet**
   - ID, UserID, Content, CreatedAt, LikeCount, RetweetCount, ReplyCount, ParentTweetID

3. **Like**
   - ID, TweetID, UserID, CreatedAt

4. **Retweet**
   - ID, TweetID, UserID, CreatedAt

5. **Follow**
   - ID, FollowerID, FollowingID, CreatedAt

**Enums:**
- TweetType: ORIGINAL, REPLY, RETWEET

---

### Step 3: Service & Pattern Design

**Main Services:**
- **TweetService**: Handle tweets
- **TimelineService**: Generate timelines
- **SocialService**: Handle follows, likes, retweets

**Key Methods:**
- `CreateTweet(userID, content)` - Create tweet
- `GetHomeTimeline(userID, limit, offset)` - Get home timeline
- `GetUserTimeline(userID, limit, offset)` - Get user's tweets
- `Retweet(tweetID, userID)` - Retweet
- `LikeTweet(tweetID, userID)` - Like tweet
- `ReplyToTweet(tweetID, userID, content)` - Reply to tweet
- `FollowUser(followerID, followingID)` - Follow user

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

type TweetType string

const (
	ORIGINAL TweetType = "ORIGINAL"
	REPLY    TweetType = "REPLY"
	RETWEET  TweetType = "RETWEET"
)

const MAX_TWEET_LENGTH = 280

type User struct {
	ID             string
	Username       string
	Email          string
	Bio            string
	FollowerCount  int
	FollowingCount int
}

type Tweet struct {
	ID           string
	UserID       string
	Content      string
	TweetType    TweetType
	ParentTweetID string // For replies and retweets
	CreatedAt    time.Time
	LikeCount    int
	RetweetCount int
	ReplyCount   int
}

type Like struct {
	ID        string
	TweetID   string
	UserID    string
	CreatedAt time.Time
}

type Retweet struct {
	ID        string
	TweetID   string
	UserID    string
	CreatedAt time.Time
}

type Follow struct {
	ID          string
	FollowerID  string
	FollowingID string
	CreatedAt   time.Time
}

type TweetService struct {
	tweetRepo   TweetRepository
	userRepo    UserRepository
	likeRepo    LikeRepository
	retweetRepo RetweetRepository
	mu          sync.Mutex
}

func NewTweetService(
	tweetRepo TweetRepository,
	userRepo UserRepository,
	likeRepo LikeRepository,
	retweetRepo RetweetRepository,
) *TweetService {
	return &TweetService{
		tweetRepo:   tweetRepo,
		userRepo:    userRepo,
		likeRepo:    likeRepo,
		retweetRepo: retweetRepo,
	}
}

// CreateTweet creates a new tweet
func (s *TweetService) CreateTweet(userID, content string) (*Tweet, error) {
	if len(content) > MAX_TWEET_LENGTH {
		return nil, fmt.Errorf("tweet exceeds %d characters", MAX_TWEET_LENGTH)
	}
	
	if len(content) == 0 {
		return nil, errors.New("tweet cannot be empty")
	}
	
	tweet := &Tweet{
		ID:        generateID(),
		UserID:    userID,
		Content:   content,
		TweetType: ORIGINAL,
		CreatedAt: time.Now(),
		LikeCount: 0,
		RetweetCount: 0,
		ReplyCount: 0,
	}
	
	if err := s.tweetRepo.CreateTweet(tweet); err != nil {
		return nil, err
	}
	
	return tweet, nil
}

// ReplyToTweet replies to a tweet
func (s *TweetService) ReplyToTweet(tweetID, userID, content string) (*Tweet, error) {
	// Verify parent tweet exists
	parentTweet, err := s.tweetRepo.GetTweetByID(tweetID)
	if err != nil {
		return nil, errors.New("parent tweet not found")
	}
	
	if len(content) > MAX_TWEET_LENGTH {
		return nil, fmt.Errorf("tweet exceeds %d characters", MAX_TWEET_LENGTH)
	}
	
	reply := &Tweet{
		ID:           generateID(),
		UserID:       userID,
		Content:      content,
		TweetType:    REPLY,
		ParentTweetID: tweetID,
		CreatedAt:    time.Now(),
		LikeCount:    0,
		RetweetCount: 0,
		ReplyCount:   0,
	}
	
	if err := s.tweetRepo.CreateTweet(reply); err != nil {
		return nil, err
	}
	
	// Increment reply count on parent
	if err := s.tweetRepo.IncrementReplyCount(tweetID); err != nil {
		return nil, err
	}
	
	return reply, nil
}

// Retweet retweets a tweet
func (s *TweetService) Retweet(tweetID, userID string) error {
	// Check if already retweeted
	if s.retweetRepo.HasUserRetweeted(tweetID, userID) {
		return errors.New("already retweeted")
	}
	
	retweet := &Retweet{
		ID:        generateID(),
		TweetID:   tweetID,
		UserID:    userID,
		CreatedAt: time.Now(),
	}
	
	if err := s.retweetRepo.CreateRetweet(retweet); err != nil {
		return err
	}
	
	// Increment retweet count
	return s.tweetRepo.IncrementRetweetCount(tweetID)
}

// LikeTweet likes a tweet
func (s *TweetService) LikeTweet(tweetID, userID string) error {
	if s.likeRepo.HasUserLikedTweet(tweetID, userID) {
		return errors.New("tweet already liked")
	}
	
	like := &Like{
		ID:        generateID(),
		TweetID:   tweetID,
		UserID:    userID,
		CreatedAt: time.Now(),
	}
	
	if err := s.likeRepo.CreateLike(like); err != nil {
		return err
	}
	
	return s.tweetRepo.IncrementLikeCount(tweetID)
}

// UnlikeTweet unlikes a tweet
func (s *TweetService) UnlikeTweet(tweetID, userID string) error {
	if !s.likeRepo.HasUserLikedTweet(tweetID, userID) {
		return errors.New("tweet not liked")
	}
	
	if err := s.likeRepo.DeleteLike(tweetID, userID); err != nil {
		return err
	}
	
	return s.tweetRepo.DecrementLikeCount(tweetID)
}

// GetUserTweets returns all tweets by a user
func (s *TweetService) GetUserTweets(userID string, limit, offset int) ([]*Tweet, error) {
	return s.tweetRepo.GetTweetsByUser(userID, limit, offset)
}

type TimelineService struct {
	tweetRepo TweetRepository
	followRepo FollowRepository
}

func NewTimelineService(
	tweetRepo TweetRepository,
	followRepo FollowRepository,
) *TimelineService {
	return &TimelineService{
		tweetRepo:  tweetRepo,
		followRepo: followRepo,
	}
}

// GetHomeTimeline returns home timeline (tweets from followed users)
func (s *TimelineService) GetHomeTimeline(userID string, limit, offset int) ([]*Tweet, error) {
	// Get users that this user follows
	following := s.followRepo.GetFollowing(userID)
	followingIDs := []string{userID} // Include own tweets
	
	for _, follow := range following {
		followingIDs = append(followingIDs, follow.FollowingID)
	}
	
	// Get tweets from followed users
	tweets := s.tweetRepo.GetTweetsByUsers(followingIDs, limit*2)
	
	// Sort by creation time (newest first)
	sort.Slice(tweets, func(i, j int) bool {
		return tweets[i].CreatedAt.After(tweets[j].CreatedAt)
	})
	
	// Apply pagination
	start := offset
	end := offset + limit
	if start > len(tweets) {
		return []*Tweet{}, nil
	}
	if end > len(tweets) {
		end = len(tweets)
	}
	
	return tweets[start:end], nil
}

// GetUserTimeline returns tweets by a specific user
func (s *TimelineService) GetUserTimeline(userID string, limit, offset int) ([]*Tweet, error) {
	return s.tweetRepo.GetTweetsByUser(userID, limit, offset)
}

type SocialService struct {
	followRepo FollowRepository
	userRepo   UserRepository
}

func NewSocialService(
	followRepo FollowRepository,
	userRepo UserRepository,
) *SocialService {
	return &SocialService{
		followRepo: followRepo,
		userRepo:   userRepo,
	}
}

// FollowUser follows a user
func (s *SocialService) FollowUser(followerID, followingID string) error {
	if followerID == followingID {
		return errors.New("cannot follow yourself")
	}
	
	if s.followRepo.IsFollowing(followerID, followingID) {
		return errors.New("already following")
	}
	
	follow := &Follow{
		ID:          generateID(),
		FollowerID:  followerID,
		FollowingID: followingID,
		CreatedAt:   time.Now(),
	}
	
	if err := s.followRepo.CreateFollow(follow); err != nil {
		return err
	}
	
	s.userRepo.IncrementFollowerCount(followingID)
	s.userRepo.IncrementFollowingCount(followerID)
	
	return nil
}

// UnfollowUser unfollows a user
func (s *SocialService) UnfollowUser(followerID, followingID string) error {
	if !s.followRepo.IsFollowing(followerID, followingID) {
		return errors.New("not following")
	}
	
	if err := s.followRepo.DeleteFollow(followerID, followingID); err != nil {
		return err
	}
	
	s.userRepo.DecrementFollowerCount(followingID)
	s.userRepo.DecrementFollowingCount(followerID)
	
	return nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type TweetRepository interface {
	CreateTweet(tweet *Tweet) error
	GetTweetByID(id string) (*Tweet, error)
	GetTweetsByUser(userID string, limit, offset int) ([]*Tweet, error)
	GetTweetsByUsers(userIDs []string, limit int) []*Tweet
	IncrementLikeCount(tweetID string) error
	DecrementLikeCount(tweetID string) error
	IncrementRetweetCount(tweetID string) error
	IncrementReplyCount(tweetID string) error
}

type UserRepository interface {
	GetUserByID(id string) (*User, error)
	IncrementFollowerCount(userID string) error
	DecrementFollowerCount(userID string) error
	IncrementFollowingCount(userID string) error
	DecrementFollowingCount(userID string) error
}

type LikeRepository interface {
	CreateLike(like *Like) error
	DeleteLike(tweetID, userID string) error
	HasUserLikedTweet(tweetID, userID string) bool
}

type RetweetRepository interface {
	CreateRetweet(retweet *Retweet) error
	HasUserRetweeted(tweetID, userID string) bool
}

type FollowRepository interface {
	CreateFollow(follow *Follow) error
	DeleteFollow(followerID, followingID string) error
	IsFollowing(followerID, followingID string) bool
	GetFollowing(userID string) []*Follow
}
```

---

## 🎯 Interview Presentation Tips

1. **Character Limit**: "I enforce 280 character limit at service layer"
2. **Timeline Generation**: "I fetch tweets from followed users and sort chronologically"
3. **Retweet vs Reply**: "Retweet shares original, Reply creates new tweet with parent reference"
4. **Count Management**: "I maintain denormalized counts for performance"

---

## 💡 Key Design Decisions

- **Character Validation**: Enforce limit at service layer
- **Tweet Types**: Distinguish original, reply, retweet
- **Parent Reference**: Replies reference parent tweet
- **Chronological Timeline**: Sort by creation time
