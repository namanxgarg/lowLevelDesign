# 💻 Online Code Collaboration Tool - LLD Interview Solution

## 📋 Problem Statement

Design a code collaboration tool where:
- Create projects
- Share code
- Real-time collaboration
- Version control
- Code review

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Real-time editing? (Operational transforms, CRDTs)
2. Version control integration?
3. Code review workflow?
4. File structure?
5. Permissions?

**Functional Requirements:**
- Create project
- Add files
- Edit code
- Share project
- Review code
- Track changes

**Non-Functional:**
- Real-time sync
- Handle concurrent edits

---

### Step 2: Entity Design

**Entities:**

1. **Project**
   - ID, OwnerID, Name, Description, IsPublic, CreatedAt

2. **File**
   - ID, ProjectID, Path, Content, Language, Version, CreatedAt

3. **Collaborator**
   - ID, ProjectID, UserID, Role, JoinedAt

4. **CodeReview**
   - ID, ProjectID, FileID, ReviewerID, Comments, Status

**Enums:**
- Role: OWNER, ADMIN, MEMBER, VIEWER
- ReviewStatus: PENDING, APPROVED, REJECTED

---

### Step 3: Service & Pattern Design

**Main Service: CollaborationService**

**Key Methods:**
- `CreateProject(ownerID, name, description)` - Create
- `AddFile(projectID, path, content, language)` - Add file
- `UpdateFile(fileID, content)` - Update
- `ShareProject(projectID, userID, role)` - Share
- `CreateReview(projectID, fileID, reviewerID, comments)` - Review
- `GetFileHistory(fileID)` - Get history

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

type Role string

const (
	OWNER  Role = "OWNER"
	ADMIN  Role = "ADMIN"
	MEMBER Role = "MEMBER"
	VIEWER Role = "VIEWER"
)

type ReviewStatus string

const (
	PENDING  ReviewStatus = "PENDING"
	APPROVED ReviewStatus = "APPROVED"
	REJECTED ReviewStatus = "REJECTED"
)

type Project struct {
	ID          string
	OwnerID     string
	Name        string
	Description string
	IsPublic    bool
	CreatedAt   time.Time
}

type File struct {
	ID        string
	ProjectID string
	Path      string
	Content   string
	Language  string
	Version   int
	CreatedAt time.Time
	UpdatedAt time.Time
}

type Collaborator struct {
	ID        string
	ProjectID string
	UserID    string
	Role      Role
	JoinedAt  time.Time
}

type CodeReview struct {
	ID         string
	ProjectID  string
	FileID     string
	ReviewerID string
	Comments   string
	Status     ReviewStatus
	CreatedAt  time.Time
}

type CollaborationService struct {
	projectRepo    ProjectRepository
	fileRepo       FileRepository
	collaboratorRepo CollaboratorRepository
	reviewRepo     ReviewRepository
	
	// File locks for concurrent editing
	fileLocks     map[string]*sync.Mutex
	locksMutex    sync.Mutex
}

func NewCollaborationService(
	projectRepo ProjectRepository,
	fileRepo FileRepository,
	collaboratorRepo CollaboratorRepository,
	reviewRepo ReviewRepository,
) *CollaborationService {
	return &CollaborationService{
		projectRepo:    projectRepo,
		fileRepo:       fileRepo,
		collaboratorRepo: collaboratorRepo,
		reviewRepo:     reviewRepo,
		fileLocks:      make(map[string]*sync.Mutex),
	}
}

func (s *CollaborationService) getFileLock(fileID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.fileLocks[fileID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.fileLocks[fileID] = lock
	return lock
}

// CreateProject creates a project
func (s *CollaborationService) CreateProject(
	ownerID, name, description string,
	isPublic bool,
) (*Project, error) {
	project := &Project{
		ID:          generateID(),
		OwnerID:    ownerID,
		Name:       name,
		Description: description,
		IsPublic:   isPublic,
		CreatedAt:  time.Now(),
	}
	
	if err := s.projectRepo.Create(project); err != nil {
		return nil, err
	}
	
	// Add owner as collaborator
	collaborator := &Collaborator{
		ID:        generateID(),
		ProjectID: project.ID,
		UserID:    ownerID,
		Role:      OWNER,
		JoinedAt:  time.Now(),
	}
	
	s.collaboratorRepo.Add(collaborator)
	
	return project, nil
}

// AddFile adds a file to project
func (s *CollaborationService) AddFile(
	projectID, path, content, language string,
) (*File, error) {
	file := &File{
		ID:        generateID(),
		ProjectID: projectID,
		Path:      path,
		Content:   content,
		Language:  language,
		Version:   1,
		CreatedAt: time.Now(),
		UpdatedAt: time.Now(),
	}
	
	return file, s.fileRepo.Create(file)
}

// UpdateFile updates file content
func (s *CollaborationService) UpdateFile(
	fileID, userID, newContent string,
) error {
	file, err := s.fileRepo.GetByID(fileID)
	if err != nil {
		return err
	}
	
	// Check permission
	if !s.hasWritePermission(file.ProjectID, userID) {
		return errors.New("no write permission")
	}
	
	lock := s.getFileLock(fileID)
	lock.Lock()
	defer lock.Unlock()
	
	file.Content = newContent
	file.Version++
	file.UpdatedAt = time.Now()
	
	return s.fileRepo.Update(file)
}

// hasWritePermission checks write permission
func (s *CollaborationService) hasWritePermission(projectID, userID string) bool {
	collaborator := s.collaboratorRepo.GetByProjectAndUser(projectID, userID)
	if collaborator == nil {
		return false
	}
	
	return collaborator.Role == OWNER || collaborator.Role == ADMIN || collaborator.Role == MEMBER
}

// ShareProject shares project with user
func (s *CollaborationService) ShareProject(
	projectID, sharedByUserID, sharedWithUserID string,
	role Role,
) error {
	// Check if sharer has permission
	if !s.hasSharePermission(projectID, sharedByUserID) {
		return errors.New("no permission to share")
	}
	
	collaborator := &Collaborator{
		ID:        generateID(),
		ProjectID: projectID,
		UserID:    sharedWithUserID,
		Role:      role,
		JoinedAt:  time.Now(),
	}
	
	return s.collaboratorRepo.Add(collaborator)
}

// hasSharePermission checks share permission
func (s *CollaborationService) hasSharePermission(projectID, userID string) bool {
	collaborator := s.collaboratorRepo.GetByProjectAndUser(projectID, userID)
	return collaborator != nil && (collaborator.Role == OWNER || collaborator.Role == ADMIN)
}

// CreateReview creates a code review
func (s *CollaborationService) CreateReview(
	projectID, fileID, reviewerID, comments string,
) (*CodeReview, error) {
	review := &CodeReview{
		ID:         generateID(),
		ProjectID:  projectID,
		FileID:     fileID,
		ReviewerID: reviewerID,
		Comments:   comments,
		Status:     PENDING,
		CreatedAt:  time.Now(),
	}
	
	return review, s.reviewRepo.Create(review)
}

// GetFileHistory returns file version history
func (s *CollaborationService) GetFileHistory(fileID string) ([]*File, error) {
	// In production, maintain separate version history
	file, _ := s.fileRepo.GetByID(fileID)
	if file == nil {
		return nil, errors.New("file not found")
	}
	
	return []*File{file}, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ProjectRepository interface {
	Create(project *Project) error
	GetByID(id string) (*Project, error)
	GetByUserID(userID string) []*Project
}

type FileRepository interface {
	Create(file *File) error
	GetByID(id string) (*File, error)
	GetByProjectID(projectID string) []*File
	Update(file *File) error
}

type CollaboratorRepository interface {
	Add(collaborator *Collaborator) error
	GetByProjectAndUser(projectID, userID string) *Collaborator
	GetByProjectID(projectID string) []*Collaborator
}

type ReviewRepository interface {
	Create(review *CodeReview) error
	GetByFileID(fileID string) []*CodeReview
}
```

---

## 🎯 Interview Presentation Tips

1. **Concurrent Editing**: "I use file-level locks to prevent conflicts"
2. **Permission System**: "I check roles before allowing operations"
3. **Version Tracking**: "I increment version on each update"
4. **Sharing**: "I support different roles (owner, admin, member, viewer)"

---

## 💡 Key Design Decisions

- **File Locking**: Prevent concurrent edit conflicts
- **Role-Based Access**: Different permissions per role
- **Version Tracking**: Increment version on updates
- **Sharing Control**: Only owners/admins can share
