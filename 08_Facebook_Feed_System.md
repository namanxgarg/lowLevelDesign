# 📘 Feed System (Facebook/Twitter-like) - LLD Interview Solution

## 📋 Problem Statement

Design a feed system where users can:
- Post content (text, images, videos)
- Follow other users
- View personalized feed (algorithm-based or chronological)
- Like, comment, share posts

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Feed algorithm? (Chronological, engagement-based, or both?)
2. What content types? (Text, image, video, link?)
3. Real-time or batch updates?
4. How to rank posts?
5. Do we need to handle ads in feed?

**Functional Requirements:**
- Create post (multiple content types)
- Follow/unfollow users
- Get personalized feed
- Like, comment, share posts
- Hide/unfollow from feed

**Non-Functional:**
- Fast feed generation (< 100ms)
- Handle millions of posts
- Personalized ranking

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Username, Name, ProfilePicture

2. **Post**
   - ID, UserID, Content, PostType, CreatedAt, LikeCount, CommentCount, ShareCount

3. **PostContent** (for multiple media)
   - ID, PostID, ContentType, URL, Order

4. **Like**
   - ID, PostID, UserID, CreatedAt

5. **Comment**
   - ID, PostID, UserID, Text, CreatedAt, ParentCommentID

6. **Share**
   - ID, PostID, UserID, CreatedAt

**Enums:**
- PostType: TEXT, IMAGE, VIDEO, LINK
- ContentType: IMAGE, VIDEO, LINK
- FeedAlgorithm: CHRONOLOGICAL, RANKED

---

### Step 3: Service & Pattern Design

**Main Services:**
- **FeedService**: Generate and rank feeds
- **PostService**: Handle posts
- **EngagementService**: Handle likes, comments, shares

**Key Methods:**
- `CreatePost(userID, content, postType)` - Create post
- `GetFeed(userID, algorithm, limit, offset)` - Get feed
- `LikePost(postID, userID)` - Like post
- `CommentOnPost(postID, userID, text)` - Comment
- `SharePost(postID, userID)` - Share post
- `RankPosts(posts, userID)` - Rank posts by algorithm

**Design Patterns:**
- **Strategy Pattern**: Different feed algorithms
- **Observer Pattern**: Notify users of engagement
- **Repository Pattern**: Data access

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

type PostType string

const (
	TEXT  PostType = "TEXT"
	IMAGE PostType = "IMAGE"
	VIDEO PostType = "VIDEO"
	LINK  PostType = "LINK"
)

type FeedAlgorithm string

const (
	CHRONOLOGICAL FeedAlgorithm = "CHRONOLOGICAL"
	RANKED        FeedAlgorithm = "RANKED"
)

type Post struct {
	ID           string
	UserID       string
	Content      string
	PostType     PostType
	CreatedAt    time.Time
	LikeCount    int
	CommentCount int
	ShareCount   int
	Score        float64 // For ranking
}

type Like struct {
	ID        string
	PostID    string
	UserID    string
	CreatedAt time.Time
}

type Comment struct {
	ID            string
	PostID        string
	UserID        string
	Text          string
	ParentCommentID string
	CreatedAt     time.Time
}

type Share struct {
	ID        string
	PostID    string
	UserID    string
	CreatedAt time.Time
}

type FeedService struct {
	postRepo     PostRepository
	followRepo   FollowRepository
	engagementRepo EngagementRepository
	mu           sync.Mutex
}

func NewFeedService(
	postRepo PostRepository,
	followRepo FollowRepository,
	engagementRepo EngagementRepository,
) *FeedService {
	return &FeedService{
		postRepo:       postRepo,
		followRepo:     followRepo,
		engagementRepo: engagementRepo,
	}
}

// GetFeed returns personalized feed
func (s *FeedService) GetFeed(
	userID string,
	algorithm FeedAlgorithm,
	limit, offset int,
) ([]*Post, error) {
	// Get users that this user follows
	following := s.followRepo.GetFollowing(userID)
	followingIDs := []string{userID} // Include own posts
	
	for _, follow := range following {
		followingIDs = append(followingIDs, follow.FollowingID)
	}
	
	// Get posts from followed users
	posts := s.postRepo.GetPostsByUsers(followingIDs, limit*3)
	
	// Apply algorithm
	if algorithm == RANKED {
		posts = s.rankPosts(posts, userID)
	} else {
		// Chronological: sort by time
		sort.Slice(posts, func(i, j int) bool {
			return posts[i].CreatedAt.After(posts[j].CreatedAt)
		})
	}
	
	// Apply pagination
	start := offset
	end := offset + limit
	if start > len(posts) {
		return []*Post{}, nil
	}
	if end > len(posts) {
		end = len(posts)
	}
	
	return posts[start:end], nil
}

// rankPosts ranks posts by engagement score
func (s *FeedService) rankPosts(posts []*Post, userID string) []*Post {
	// Calculate score for each post
	for _, post := range posts {
		post.Score = s.calculatePostScore(post)
	}
	
	// Sort by score (highest first)
	sort.Slice(posts, func(i, j int) bool {
		return posts[i].Score > posts[j].Score
	})
	
	return posts
}

// calculatePostScore calculates engagement score
func (s *FeedService) calculatePostScore(post *Post) float64 {
	// Score = (likes * 1) + (comments * 2) + (shares * 3) - age_penalty
	baseScore := float64(post.LikeCount)*1.0 +
		float64(post.CommentCount)*2.0 +
		float64(post.ShareCount)*3.0
	
	// Age penalty: older posts get lower score
	ageHours := time.Since(post.CreatedAt).Hours()
	agePenalty := ageHours * 0.1
	
	score := baseScore - agePenalty
	if score < 0 {
		score = 0
	}
	
	return score
}

type PostService struct {
	postRepo PostRepository
}

func NewPostService(postRepo PostRepository) *PostService {
	return &PostService{
		postRepo: postRepo,
	}
}

// CreatePost creates a new post
func (s *PostService) CreatePost(
	userID, content string,
	postType PostType,
) (*Post, error) {
	if len(content) == 0 {
		return nil, errors.New("content cannot be empty")
	}
	
	post := &Post{
		ID:        generateID(),
		UserID:    userID,
		Content:   content,
		PostType:  postType,
		CreatedAt: time.Now(),
		LikeCount: 0,
		CommentCount: 0,
		ShareCount: 0,
		Score: 0,
	}
	
	if err := s.postRepo.CreatePost(post); err != nil {
		return nil, err
	}
	
	return post, nil
}

type EngagementService struct {
	likeRepo    LikeRepository
	commentRepo CommentRepository
	shareRepo   ShareRepository
	postRepo    PostRepository
}

func NewEngagementService(
	likeRepo LikeRepository,
	commentRepo CommentRepository,
	shareRepo ShareRepository,
	postRepo PostRepository,
) *EngagementService {
	return &EngagementService{
		likeRepo:    likeRepo,
		commentRepo: commentRepo,
		shareRepo:   shareRepo,
		postRepo:    postRepo,
	}
}

// LikePost likes a post
func (s *EngagementService) LikePost(postID, userID string) error {
	if s.likeRepo.HasUserLikedPost(postID, userID) {
		return errors.New("already liked")
	}
	
	like := &Like{
		ID:        generateID(),
		PostID:    postID,
		UserID:    userID,
		CreatedAt: time.Now(),
	}
	
	if err := s.likeRepo.CreateLike(like); err != nil {
		return err
	}
	
	return s.postRepo.IncrementLikeCount(postID)
}

// CommentOnPost adds a comment
func (s *EngagementService) CommentOnPost(
	postID, userID, text string,
	parentCommentID string,
) (*Comment, error) {
	comment := &Comment{
		ID:            generateID(),
		PostID:        postID,
		UserID:        userID,
		Text:          text,
		ParentCommentID: parentCommentID,
		CreatedAt:     time.Now(),
	}
	
	if err := s.commentRepo.CreateComment(comment); err != nil {
		return nil, err
	}
	
	if err := s.postRepo.IncrementCommentCount(postID); err != nil {
		return nil, err
	}
	
	return comment, nil
}

// SharePost shares a post
func (s *EngagementService) SharePost(postID, userID string) error {
	share := &Share{
		ID:        generateID(),
		PostID:    postID,
		UserID:    userID,
		CreatedAt: time.Now(),
	}
	
	if err := s.shareRepo.CreateShare(share); err != nil {
		return err
	}
	
	return s.postRepo.IncrementShareCount(postID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type PostRepository interface {
	CreatePost(post *Post) error
	GetPostByID(id string) (*Post, error)
	GetPostsByUsers(userIDs []string, limit int) []*Post
	IncrementLikeCount(postID string) error
	IncrementCommentCount(postID string) error
	IncrementShareCount(postID string) error
}

type FollowRepository interface {
	GetFollowing(userID string) []*Follow
}

type Follow struct {
	ID          string
	FollowerID  string
	FollowingID string
	CreatedAt   time.Time
}

type EngagementRepository interface{}

type LikeRepository interface {
	CreateLike(like *Like) error
	HasUserLikedPost(postID, userID string) bool
}

type CommentRepository interface {
	CreateComment(comment *Comment) error
	GetCommentsByPost(postID string) []*Comment
}

type ShareRepository interface {
	CreateShare(share *Share) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Feed Algorithm**: "I support both chronological and ranked algorithms"
2. **Ranking Formula**: "Score = (likes×1 + comments×2 + shares×3) - age_penalty"
3. **Scalability**: "For scale, I'd pre-compute feeds and cache in Redis"
4. **Engagement Tracking**: "I maintain denormalized counts for fast ranking"

---

## 💡 Key Design Decisions

- **Dual Algorithm Support**: Both chronological and ranked feeds
- **Engagement Score**: Weighted formula considering likes, comments, shares
- **Age Penalty**: Older posts get lower scores
- **Nested Comments**: Support parent-child comment relationships
