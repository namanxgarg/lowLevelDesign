# 📸 Instagram-like Photo Sharing App - LLD Interview Solution

## 📋 Problem Statement

Design a photo sharing system where users can:
- Upload photos
- Follow other users
- View feed (photos from followed users)
- Like and comment on photos

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. What's the feed algorithm? (Chronological or algorithm-based?)
2. How many photos per user?
3. Do we need to handle video posts?
4. What about stories feature?
5. Real-time feed updates?

**Functional Requirements:**
- User registration/login
- Upload photos with captions
- Follow/unfollow users
- View personalized feed
- Like photos
- Comment on photos
- View user profile and their posts

**Non-Functional:**
- Fast feed generation
- Handle millions of posts
- Real-time like/comment updates

---

### Step 2: Entity Design

**Entities:**

1. **User**
   - ID, Username, Email, Bio, ProfilePicture, FollowerCount, FollowingCount

2. **Post**
   - ID, UserID, ImageURL, Caption, CreatedAt, LikeCount, CommentCount

3. **Like**
   - ID, PostID, UserID, CreatedAt

4. **Comment**
   - ID, PostID, UserID, Text, CreatedAt

5. **Follow**
   - ID, FollowerID, FollowingID, CreatedAt

**Enums:**
- PostType: PHOTO, VIDEO, CAROUSEL

---

### Step 3: Service & Pattern Design

**Main Services:**
- **PostService**: Handle posts
- **FeedService**: Generate feeds
- **SocialService**: Handle follows, likes, comments

**Key Methods:**
- `CreatePost(userID, imageURL, caption)` - Create post
- `GetFeed(userID, limit, offset)` - Get user feed
- `FollowUser(followerID, followingID)` - Follow user
- `LikePost(postID, userID)` - Like post
- `CommentOnPost(postID, userID, text)` - Add comment
- `GetUserPosts(userID)` - Get user's posts

**Design Patterns:**
- **Repository Pattern**: Data access
- **Observer Pattern**: Notify users of new posts from followed users
- **Strategy Pattern**: Different feed algorithms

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
	PHOTO    PostType = "PHOTO"
	VIDEO    PostType = "VIDEO"
	CAROUSEL PostType = "CAROUSEL"
)

type User struct {
	ID             string
	Username       string
	Email          string
	Bio            string
	ProfilePicture string
	FollowerCount  int
	FollowingCount int
}

type Post struct {
	ID           string
	UserID       string
	ImageURL     string
	Caption      string
	PostType     PostType
	CreatedAt    time.Time
	LikeCount    int
	CommentCount int
}

type Like struct {
	ID        string
	PostID    string
	UserID    string
	CreatedAt time.Time
}

type Comment struct {
	ID        string
	PostID    string
	UserID    string
	Text      string
	CreatedAt time.Time
}

type Follow struct {
	ID         string
	FollowerID string
	FollowingID string
	CreatedAt  time.Time
}

type PostService struct {
	postRepo    PostRepository
	userRepo    UserRepository
	likeRepo    LikeRepository
	commentRepo CommentRepository
}

func NewPostService(
	postRepo PostRepository,
	userRepo UserRepository,
	likeRepo LikeRepository,
	commentRepo CommentRepository,
) *PostService {
	return &PostService{
		postRepo:    postRepo,
		userRepo:    userRepo,
		likeRepo:    likeRepo,
		commentRepo: commentRepo,
	}
}

// CreatePost creates a new post
func (s *PostService) CreatePost(userID, imageURL, caption string) (*Post, error) {
	post := &Post{
		ID:        generateID(),
		UserID:    userID,
		ImageURL:  imageURL,
		Caption:   caption,
		PostType:  PHOTO,
		CreatedAt: time.Now(),
		LikeCount: 0,
		CommentCount: 0,
	}
	
	if err := s.postRepo.CreatePost(post); err != nil {
		return nil, err
	}
	
	return post, nil
}

// LikePost likes a post
func (s *PostService) LikePost(postID, userID string) error {
	// Check if already liked
	if s.likeRepo.HasUserLikedPost(postID, userID) {
		return errors.New("post already liked")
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
	
	// Update post like count
	return s.postRepo.IncrementLikeCount(postID)
}

// UnlikePost unlikes a post
func (s *PostService) UnlikePost(postID, userID string) error {
	if !s.likeRepo.HasUserLikedPost(postID, userID) {
		return errors.New("post not liked")
	}
	
	if err := s.likeRepo.DeleteLike(postID, userID); err != nil {
		return err
	}
	
	return s.postRepo.DecrementLikeCount(postID)
}

// CommentOnPost adds a comment to a post
func (s *PostService) CommentOnPost(postID, userID, text string) (*Comment, error) {
	comment := &Comment{
		ID:        generateID(),
		PostID:    postID,
		UserID:    userID,
		Text:      text,
		CreatedAt: time.Now(),
	}
	
	if err := s.commentRepo.CreateComment(comment); err != nil {
		return nil, err
	}
	
	// Update post comment count
	if err := s.postRepo.IncrementCommentCount(postID); err != nil {
		return nil, err
	}
	
	return comment, nil
}

// GetUserPosts returns all posts by a user
func (s *PostService) GetUserPosts(userID string, limit, offset int) ([]*Post, error) {
	return s.postRepo.GetPostsByUser(userID, limit, offset)
}

type FeedService struct {
	postRepo   PostRepository
	followRepo FollowRepository
	mu         sync.Mutex
}

func NewFeedService(
	postRepo PostRepository,
	followRepo FollowRepository,
) *FeedService {
	return &FeedService{
		postRepo:   postRepo,
		followRepo: followRepo,
	}
}

// GetFeed returns personalized feed for a user
func (s *FeedService) GetFeed(userID string, limit, offset int) ([]*Post, error) {
	// Get users that this user follows
	following := s.followRepo.GetFollowing(userID)
	followingIDs := []string{}
	for _, follow := range following {
		followingIDs = append(followingIDs, follow.FollowingID)
	}
	
	if len(followingIDs) == 0 {
		return []*Post{}, nil
	}
	
	// Get posts from followed users
	posts := s.postRepo.GetPostsByUsers(followingIDs, limit*2) // Get more for sorting
	
	// Sort by creation time (newest first)
	sort.Slice(posts, func(i, j int) bool {
		return posts[i].CreatedAt.After(posts[j].CreatedAt)
	})
	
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

type SocialService struct {
	followRepo FollowRepository
	userRepo   UserRepository
	mu         sync.Mutex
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
	
	// Check if already following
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
	
	// Update follower/following counts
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
	
	// Update counts
	s.userRepo.DecrementFollowerCount(followingID)
	s.userRepo.DecrementFollowingCount(followerID)
	
	return nil
}

// GetFollowers returns users following a user
func (s *SocialService) GetFollowers(userID string) []*Follow {
	return s.followRepo.GetFollowers(userID)
}

// GetFollowing returns users a user is following
func (s *SocialService) GetFollowing(userID string) []*Follow {
	return s.followRepo.GetFollowing(userID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type PostRepository interface {
	CreatePost(post *Post) error
	GetPostByID(id string) (*Post, error)
	GetPostsByUser(userID string, limit, offset int) ([]*Post, error)
	GetPostsByUsers(userIDs []string, limit int) []*Post
	IncrementLikeCount(postID string) error
	DecrementLikeCount(postID string) error
	IncrementCommentCount(postID string) error
}

type UserRepository interface {
	GetUserByID(id string) (*User, error)
	CreateUser(user *User) error
	IncrementFollowerCount(userID string) error
	DecrementFollowerCount(userID string) error
	IncrementFollowingCount(userID string) error
	DecrementFollowingCount(userID string) error
}

type LikeRepository interface {
	CreateLike(like *Like) error
	DeleteLike(postID, userID string) error
	HasUserLikedPost(postID, userID string) bool
	GetLikesByPost(postID string) []*Like
}

type CommentRepository interface {
	CreateComment(comment *Comment) error
	GetCommentsByPost(postID string) []*Comment
}

type FollowRepository interface {
	CreateFollow(follow *Follow) error
	DeleteFollow(followerID, followingID string) error
	IsFollowing(followerID, followingID string) bool
	GetFollowers(userID string) []*Follow
	GetFollowing(userID string) []*Follow
}
```

---

## 🎯 Interview Presentation Tips

1. **Feed Generation**: "I fetch posts from followed users and sort by time"
2. **Count Management**: "I maintain like/comment counts for fast retrieval"
3. **Follow System**: "I track bidirectional relationships and update counts"
4. **Scalability**: "For scale, I'd use Redis for feed caching and background jobs for feed pre-computation"

---

## 💡 Key Design Decisions

- **Chronological Feed**: Sort by creation time (can be extended to algorithm-based)
- **Denormalized Counts**: Store like/comment counts for performance
- **Follow Relationships**: Maintain follower/following relationships
- **Pagination**: Use limit/offset for feed pagination
