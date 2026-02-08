# 📚 Goodreads-like Book Library & Reading Progress Tracker - LLD Interview Solution

## 📋 Problem Statement

Design a book library system where:
- Add books to library
- Track reading progress
- Rate and review books
- Create reading lists
- Get recommendations

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Reading status? (Want to read, currently reading, read)
2. Progress tracking? (Page number, percentage)
3. Review system?
4. Reading lists?
5. Recommendation algorithm?

**Functional Requirements:**
- Add book to library
- Update reading status
- Track progress
- Rate/review book
- Create reading list
- Get recommendations

**Non-Functional:**
- Fast search
- Handle large book catalog

---

### Step 2: Entity Design

**Entities:**

1. **Book**
   - ID, Title, Author, ISBN, Pages, Genre, Rating, ReviewCount

2. **UserBook**
   - ID, UserID, BookID, Status, CurrentPage, Rating, Review, AddedDate

3. **ReadingList**
   - ID, UserID, Name, IsPublic, CreatedAt

4. **ReadingListItem**
   - ID, ListID, BookID, AddedDate

**Enums:**
- ReadingStatus: WANT_TO_READ, CURRENTLY_READING, READ, DROPPED

---

### Step 3: Service & Pattern Design

**Main Service: LibraryService**

**Key Methods:**
- `AddBookToLibrary(userID, bookID, status)` - Add book
- `UpdateReadingStatus(userID, bookID, status)` - Update status
- `UpdateProgress(userID, bookID, currentPage)` - Update progress
- `RateBook(userID, bookID, rating, review)` - Rate/review
- `CreateReadingList(userID, name, isPublic)` - Create list
- `GetRecommendations(userID)` - Get recommendations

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

type ReadingStatus string

const (
	WANT_TO_READ      ReadingStatus = "WANT_TO_READ"
	CURRENTLY_READING ReadingStatus = "CURRENTLY_READING"
	READ              ReadingStatus = "READ"
	DROPPED           ReadingStatus = "DROPPED"
)

type Book struct {
	ID          string
	Title       string
	Author      string
	ISBN        string
	Pages       int
	Genre       string
	Rating      float64
	ReviewCount int
}

type UserBook struct {
	ID          string
	UserID      string
	BookID      string
	Status      ReadingStatus
	CurrentPage int
	Rating      int // 1-5
	Review      string
	AddedDate   time.Time
	UpdatedDate time.Time
}

type ReadingList struct {
	ID        string
	UserID    string
	Name      string
	IsPublic  bool
	CreatedAt time.Time
}

type ReadingListItem struct {
	ID        string
	ListID    string
	BookID    string
	AddedDate time.Time
}

type LibraryService struct {
	bookRepo      BookRepository
	userBookRepo  UserBookRepository
	listRepo      ReadingListRepository
	listItemRepo  ReadingListItemRepository
	
	mu sync.Mutex
}

func NewLibraryService(
	bookRepo BookRepository,
	userBookRepo UserBookRepository,
	listRepo ReadingListRepository,
	listItemRepo ReadingListItemRepository,
) *LibraryService {
	return &LibraryService{
		bookRepo:     bookRepo,
		userBookRepo: userBookRepo,
		listRepo:     listRepo,
		listItemRepo: listItemRepo,
	}
}

// AddBookToLibrary adds a book to user's library
func (s *LibraryService) AddBookToLibrary(
	userID, bookID string,
	status ReadingStatus,
) (*UserBook, error) {
	// Check if already in library
	existing := s.userBookRepo.GetByUserAndBook(userID, bookID)
	if existing != nil {
		return nil, errors.New("book already in library")
	}
	
	userBook := &UserBook{
		ID:          generateID(),
		UserID:      userID,
		BookID:      bookID,
		Status:      status,
		CurrentPage: 0,
		AddedDate:   time.Now(),
		UpdatedDate: time.Now(),
	}
	
	return userBook, s.userBookRepo.Create(userBook)
}

// UpdateReadingStatus updates reading status
func (s *LibraryService) UpdateReadingStatus(
	userID, bookID string,
	status ReadingStatus,
) error {
	userBook := s.userBookRepo.GetByUserAndBook(userID, bookID)
	if userBook == nil {
		return errors.New("book not in library")
	}
	
	userBook.Status = status
	userBook.UpdatedDate = time.Now()
	
	return s.userBookRepo.Update(userBook)
}

// UpdateProgress updates reading progress
func (s *LibraryService) UpdateProgress(
	userID, bookID string,
	currentPage int,
) error {
	userBook := s.userBookRepo.GetByUserAndBook(userID, bookID)
	if userBook == nil {
		return errors.New("book not in library")
	}
	
	book, _ := s.bookRepo.GetByID(bookID)
	if book != nil && currentPage > book.Pages {
		return errors.New("page number exceeds book pages")
	}
	
	userBook.CurrentPage = currentPage
	
	// Auto-update status if completed
	if book != nil && currentPage >= book.Pages {
		userBook.Status = READ
	}
	
	userBook.UpdatedDate = time.Now()
	
	return s.userBookRepo.Update(userBook)
}

// RateBook rates and reviews a book
func (s *LibraryService) RateBook(
	userID, bookID string,
	rating int,
	review string,
) error {
	if rating < 1 || rating > 5 {
		return errors.New("rating must be between 1 and 5")
	}
	
	userBook := s.userBookRepo.GetByUserAndBook(userID, bookID)
	if userBook == nil {
		return errors.New("book not in library")
	}
	
	oldRating := userBook.Rating
	userBook.Rating = rating
	userBook.Review = review
	userBook.UpdatedDate = time.Now()
	
	if err := s.userBookRepo.Update(userBook); err != nil {
		return err
	}
	
	// Update book aggregate rating
	s.updateBookRating(bookID, oldRating, rating)
	
	return nil
}

// updateBookRating updates book's aggregate rating
func (s *LibraryService) updateBookRating(bookID string, oldRating, newRating int) {
	book, _ := s.bookRepo.GetByID(bookID)
	if book == nil {
		return
	}
	
	// Get all ratings for this book
	userBooks := s.userBookRepo.GetByBookID(bookID)
	
	totalRating := 0.0
	count := 0
	
	for _, ub := range userBooks {
		if ub.Rating > 0 {
			totalRating += float64(ub.Rating)
			count++
		}
	}
	
	if count > 0 {
		book.Rating = totalRating / float64(count)
		book.ReviewCount = count
		s.bookRepo.Update(book)
	}
}

// CreateReadingList creates a reading list
func (s *LibraryService) CreateReadingList(
	userID, name string,
	isPublic bool,
) (*ReadingList, error) {
	list := &ReadingList{
		ID:        generateID(),
		UserID:    userID,
		Name:      name,
		IsPublic:  isPublic,
		CreatedAt: time.Now(),
	}
	
	return list, s.listRepo.Create(list)
}

// AddBookToList adds a book to reading list
func (s *LibraryService) AddBookToList(listID, bookID string) error {
	// Check if already in list
	existing := s.listItemRepo.GetByListAndBook(listID, bookID)
	if existing != nil {
		return errors.New("book already in list")
	}
	
	item := &ReadingListItem{
		ID:        generateID(),
		ListID:    listID,
		BookID:    bookID,
		AddedDate: time.Now(),
	}
	
	return s.listItemRepo.Create(item)
}

// GetReadingProgress returns reading progress
func (s *LibraryService) GetReadingProgress(userID, bookID string) (float64, error) {
	userBook := s.userBookRepo.GetByUserAndBook(userID, bookID)
	if userBook == nil {
		return 0, errors.New("book not in library")
	}
	
	book, _ := s.bookRepo.GetByID(bookID)
	if book == nil || book.Pages == 0 {
		return 0, nil
	}
	
	progress := (float64(userBook.CurrentPage) / float64(book.Pages)) * 100
	return progress, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type BookRepository interface {
	Create(book *Book) error
	GetByID(id string) (*Book, error)
	Search(query string) []*Book
	Update(book *Book) error
}

type UserBookRepository interface {
	Create(userBook *UserBook) error
	GetByUserAndBook(userID, bookID string) *UserBook
	GetByUserID(userID string) []*UserBook
	GetByBookID(bookID string) []*UserBook
	Update(userBook *UserBook) error
}

type ReadingListRepository interface {
	Create(list *ReadingList) error
	GetByID(id string) (*ReadingList, error)
	GetByUserID(userID string) []*ReadingList
}

type ReadingListItemRepository interface {
	Create(item *ReadingListItem) error
	GetByListAndBook(listID, bookID string) *ReadingListItem
	GetByListID(listID string) []*ReadingListItem
}
```

---

## 🎯 Interview Presentation Tips

1. **Progress Tracking**: "I track current page and calculate percentage"
2. **Rating Aggregation**: "I calculate average rating from all user ratings"
3. **Status Management**: "I auto-update status when progress reaches 100%"
4. **Reading Lists**: "I support public and private reading lists"

---

## 💡 Key Design Decisions

- **Progress Calculation**: Percentage based on pages read
- **Rating Aggregation**: Average of all ratings
- **Auto Status Update**: Update to READ when progress complete
- **Reading Lists**: Organize books into lists
