# ⭐ E-commerce Review Moderation Design - LLD Interview Solution

## 📋 Problem Statement

Design an e-commerce review system where users can:
- Write product reviews
- Rate products
- View reviews and ratings
- Moderate reviews
- Report inappropriate reviews

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Rating scale? (1-5 stars)
2. Review moderation? (Auto or manual)
3. Verified purchase requirement?
4. Review helpfulness voting?
5. Review sorting options?

**Functional Requirements:**
- Create review
- Get reviews for product
- Rate product
- Moderate review
- Report review
- Vote helpful/not helpful

**Non-Functional:**
- Fast review retrieval
- Aggregate rating calculation
- Spam detection

---

### Step 2: Entity Design

**Entities:**

1. **Review**
   - ID, ProductID, UserID, Rating, Title, Body, IsVerified, Status, CreatedAt

2. **ReviewVote**
   - ID, ReviewID, UserID, IsHelpful, CreatedAt

3. **ProductRating**
   - ProductID, AverageRating, TotalReviews, RatingDistribution

**Enums:**
- ReviewStatus: PENDING, APPROVED, REJECTED, REPORTED
- Rating: 1, 2, 3, 4, 5

---

### Step 3: Service & Pattern Design

**Main Service: ReviewService**

**Key Methods:**
- `CreateReview(productID, userID, rating, title, body)` - Create review
- `GetReviews(productID, sortBy, limit, offset)` - Get reviews
- `GetProductRating(productID)` - Get aggregated rating
- `ModerateReview(reviewID, status)` - Moderate review
- `ReportReview(reviewID, userID, reason)` - Report review
- `VoteReview(reviewID, userID, isHelpful)` - Vote helpful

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

type ReviewStatus string

const (
	PENDING  ReviewStatus = "PENDING"
	APPROVED ReviewStatus = "APPROVED"
	REJECTED ReviewStatus = "REJECTED"
	REPORTED ReviewStatus = "REPORTED"
)

type Review struct {
	ID         string
	ProductID  string
	UserID     string
	Rating     int // 1-5
	Title      string
	Body       string
	IsVerified bool
	Status     ReviewStatus
	CreatedAt  time.Time
	HelpfulCount int
	NotHelpfulCount int
}

type ReviewVote struct {
	ID        string
	ReviewID  string
	UserID    string
	IsHelpful bool
	CreatedAt time.Time
}

type ProductRating struct {
	ProductID         string
	AverageRating     float64
	TotalReviews      int
	RatingDistribution map[int]int // rating -> count
}

type ReviewService struct {
	reviewRepo     ReviewRepository
	voteRepo       VoteRepository
	ratingRepo     RatingRepository
	
	mu sync.Mutex
}

func NewReviewService(
	reviewRepo ReviewRepository,
	voteRepo VoteRepository,
	ratingRepo RatingRepository,
) *ReviewService {
	return &ReviewService{
		reviewRepo: reviewRepo,
		voteRepo:   voteRepo,
		ratingRepo: ratingRepo,
	}
}

// CreateReview creates a new review
func (s *ReviewService) CreateReview(
	productID, userID string,
	rating int,
	title, body string,
	isVerified bool,
) (*Review, error) {
	if rating < 1 || rating > 5 {
		return nil, errors.New("rating must be between 1 and 5")
	}
	
	if len(title) == 0 || len(body) == 0 {
		return nil, errors.New("title and body are required")
	}
	
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Check if user already reviewed
	existing := s.reviewRepo.GetByProductAndUser(productID, userID)
	if existing != nil {
		return nil, errors.New("user has already reviewed this product")
	}
	
	review := &Review{
		ID:         generateID(),
		ProductID:  productID,
		UserID:     userID,
		Rating:     rating,
		Title:      title,
		Body:       body,
		IsVerified: isVerified,
		Status:     PENDING, // Auto-moderate or manual
		CreatedAt:  time.Now(),
		HelpfulCount: 0,
		NotHelpfulCount: 0,
	}
	
	// Auto-moderation (simplified)
	if s.isSpam(review) {
		review.Status = REJECTED
	} else {
		review.Status = APPROVED
	}
	
	if err := s.reviewRepo.Create(review); err != nil {
		return nil, err
	}
	
	// Update product rating
	s.updateProductRating(productID)
	
	return review, nil
}

// GetReviews returns reviews for a product
func (s *ReviewService) GetReviews(
	productID string,
	sortBy string,
	limit, offset int,
) ([]*Review, error) {
	reviews := s.reviewRepo.GetByProductID(productID, limit*2)
	
	// Filter approved only
	approved := []*Review{}
	for _, review := range reviews {
		if review.Status == APPROVED {
			approved = append(approved, review)
		}
	}
	
	// Sort
	switch sortBy {
	case "helpful":
		sort.Slice(approved, func(i, j int) bool {
			return approved[i].HelpfulCount > approved[j].HelpfulCount
		})
	case "recent":
		sort.Slice(approved, func(i, j int) bool {
			return approved[i].CreatedAt.After(approved[j].CreatedAt)
		})
	case "rating_high":
		sort.Slice(approved, func(i, j int) bool {
			return approved[i].Rating > approved[j].Rating
		})
	case "rating_low":
		sort.Slice(approved, func(i, j int) bool {
			return approved[i].Rating < approved[j].Rating
		})
	default:
		// Default: most helpful
		sort.Slice(approved, func(i, j int) bool {
			return approved[i].HelpfulCount > approved[j].HelpfulCount
		})
	}
	
	// Paginate
	start := offset
	end := offset + limit
	if start > len(approved) {
		return []*Review{}, nil
	}
	if end > len(approved) {
		end = len(approved)
	}
	
	return approved[start:end], nil
}

// GetProductRating returns aggregated rating
func (s *ReviewService) GetProductRating(productID string) (*ProductRating, error) {
	rating := s.ratingRepo.GetByProductID(productID)
	if rating == nil {
		return &ProductRating{
			ProductID:          productID,
			AverageRating:      0,
			TotalReviews:       0,
			RatingDistribution: make(map[int]int),
		}, nil
	}
	
	return rating, nil
}

// updateProductRating updates product rating aggregate
func (s *ReviewService) updateProductRating(productID string) {
	reviews := s.reviewRepo.GetByProductID(productID, 10000) // Get all
	
	approvedReviews := []*Review{}
	for _, review := range reviews {
		if review.Status == APPROVED {
			approvedReviews = append(approvedReviews, review)
		}
	}
	
	if len(approvedReviews) == 0 {
		return
	}
	
	// Calculate average
	totalRating := 0
	distribution := make(map[int]int)
	
	for _, review := range approvedReviews {
		totalRating += review.Rating
		distribution[review.Rating]++
	}
	
	averageRating := float64(totalRating) / float64(len(approvedReviews))
	
	productRating := &ProductRating{
		ProductID:          productID,
		AverageRating:     averageRating,
		TotalReviews:      len(approvedReviews),
		RatingDistribution: distribution,
	}
	
	s.ratingRepo.CreateOrUpdate(productRating)
}

// ModerateReview moderates a review
func (s *ReviewService) ModerateReview(reviewID string, status ReviewStatus) error {
	review, err := s.reviewRepo.GetByID(reviewID)
	if err != nil {
		return err
	}
	
	oldStatus := review.Status
	review.Status = status
	
	if err := s.reviewRepo.Update(review); err != nil {
		return err
	}
	
	// Update product rating if status changed
	if oldStatus != status {
		s.updateProductRating(review.ProductID)
	}
	
	return nil
}

// VoteReview votes on review helpfulness
func (s *ReviewService) VoteReview(reviewID, userID string, isHelpful bool) error {
	// Check if already voted
	if s.voteRepo.HasUserVoted(reviewID, userID) {
		return errors.New("user has already voted")
	}
	
	vote := &ReviewVote{
		ID:        generateID(),
		ReviewID:  reviewID,
		UserID:    userID,
		IsHelpful: isHelpful,
		CreatedAt: time.Now(),
	}
	
	if err := s.voteRepo.Create(vote); err != nil {
		return err
	}
	
	// Update review counts
	review, _ := s.reviewRepo.GetByID(reviewID)
	if isHelpful {
		review.HelpfulCount++
	} else {
		review.NotHelpfulCount++
	}
	
	return s.reviewRepo.Update(review)
}

// isSpam checks if review is spam (simplified)
func (s *ReviewService) isSpam(review *Review) bool {
	// In production, use ML model or rule-based detection
	return false
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ReviewRepository interface {
	Create(review *Review) error
	GetByID(id string) (*Review, error)
	GetByProductID(productID string, limit int) []*Review
	GetByProductAndUser(productID, userID string) *Review
	Update(review *Review) error
}

type VoteRepository interface {
	Create(vote *ReviewVote) error
	HasUserVoted(reviewID, userID string) bool
}

type RatingRepository interface {
	CreateOrUpdate(rating *ProductRating) error
	GetByProductID(productID string) *ProductRating
}
```

---

## 🎯 Interview Presentation Tips

1. **Rating Aggregation**: "I maintain denormalized rating aggregates for fast retrieval"
2. **Moderation**: "I support auto and manual moderation"
3. **Sorting**: "I support multiple sort options (helpful, recent, rating)"
4. **Spam Detection**: "I can integrate ML models for spam detection"

---

## 💡 Key Design Decisions

- **Denormalized Ratings**: Pre-calculate averages
- **Status Management**: Track review approval status
- **Helpful Votes**: Track review helpfulness
- **Verified Reviews**: Mark verified purchases
