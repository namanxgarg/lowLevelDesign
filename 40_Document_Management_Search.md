# 📄 Document Management & Search System - LLD Interview Solution

## 📋 Problem Statement

Design a document management system where:
- Upload documents
- Search documents
- Version control
- Share documents
- Organize in folders

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Document types? (PDF, Word, etc.)
2. Full-text search?
3. Versioning?
4. Sharing permissions?
5. Folder hierarchy?

**Functional Requirements:**
- Upload document
- Search documents
- Create folder
- Move document
- Share document
- Get document versions

**Non-Functional:**
- Fast search
- Handle large files

---

### Step 2: Entity Design

**Entities:**

1. **Document**
   - ID, UserID, FolderID, Name, FileType, FileURL, Size, Version, CreatedAt

2. **Folder**
   - ID, UserID, Name, ParentFolderID, CreatedAt

3. **DocumentVersion**
   - ID, DocumentID, Version, FileURL, CreatedAt, CreatedBy

4. **DocumentShare**
   - ID, DocumentID, SharedByUserID, SharedWithUserID, Permission

**Enums:**
- Permission: READ, WRITE, OWNER

---

### Step 3: Service & Pattern Design

**Main Service: DocumentService**

**Key Methods:**
- `UploadDocument(userID, name, fileType, fileURL, folderID)` - Upload
- `SearchDocuments(userID, query)` - Search
- `CreateFolder(userID, name, parentFolderID)` - Create folder
- `MoveDocument(documentID, newFolderID)` - Move
- `ShareDocument(documentID, sharedBy, sharedWith, permission)` - Share
- `GetVersions(documentID)` - Get versions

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

type Permission string

const (
	READ  Permission = "READ"
	WRITE Permission = "WRITE"
	OWNER Permission = "OWNER"
)

type Document struct {
	ID        string
	UserID    string
	FolderID  string
	Name      string
	FileType  string
	FileURL   string
	Size      int64
	Version   int
	CreatedAt time.Time
}

type Folder struct {
	ID            string
	UserID        string
	Name          string
	ParentFolderID string
	CreatedAt     time.Time
}

type DocumentVersion struct {
	ID        string
	DocumentID string
	Version   int
	FileURL   string
	CreatedAt time.Time
	CreatedBy string
}

type DocumentShare struct {
	ID            string
	DocumentID    string
	SharedByUserID string
	SharedWithUserID string
	Permission    Permission
}

type DocumentService struct {
	documentRepo DocumentRepository
	folderRepo   FolderRepository
	versionRepo  VersionRepository
	shareRepo    ShareRepository
	
	mu sync.Mutex
}

func NewDocumentService(
	documentRepo DocumentRepository,
	folderRepo FolderRepository,
	versionRepo VersionRepository,
	shareRepo ShareRepository,
) *DocumentService {
	return &DocumentService{
		documentRepo: documentRepo,
		folderRepo:   folderRepo,
		versionRepo:  versionRepo,
		shareRepo:    shareRepo,
	}
}

// UploadDocument uploads a document
func (s *DocumentService) UploadDocument(
	userID, name, fileType, fileURL string,
	folderID string,
	size int64,
) (*Document, error) {
	document := &Document{
		ID:        generateID(),
		UserID:    userID,
		FolderID:  folderID,
		Name:      name,
		FileType:  fileType,
		FileURL:   fileURL,
		Size:      size,
		Version:   1,
		CreatedAt: time.Now(),
	}
	
	if err := s.documentRepo.Create(document); err != nil {
		return nil, err
	}
	
	// Create initial version
	version := &DocumentVersion{
		ID:         generateID(),
		DocumentID: document.ID,
		Version:    1,
		FileURL:    fileURL,
		CreatedAt:  time.Now(),
		CreatedBy:  userID,
	}
	
	s.versionRepo.Create(version)
	
	return document, nil
}

// UpdateDocument updates document and creates new version
func (s *DocumentService) UpdateDocument(
	documentID, userID, newFileURL string,
) error {
	document, err := s.documentRepo.GetByID(documentID)
	if err != nil {
		return err
	}
	
	// Check permission
	if !s.hasWritePermission(documentID, userID) {
		return errors.New("no write permission")
	}
	
	document.Version++
	document.FileURL = newFileURL
	
	if err := s.documentRepo.Update(document); err != nil {
		return err
	}
	
	// Create new version
	version := &DocumentVersion{
		ID:         generateID(),
		DocumentID: documentID,
		Version:    document.Version,
		FileURL:    newFileURL,
		CreatedAt:  time.Now(),
		CreatedBy:  userID,
	}
	
	return s.versionRepo.Create(version)
}

// hasWritePermission checks if user has write permission
func (s *DocumentService) hasWritePermission(documentID, userID string) bool {
	document, _ := s.documentRepo.GetByID(documentID)
	if document == nil {
		return false
	}
	
	// Owner has write permission
	if document.UserID == userID {
		return true
	}
	
	// Check share permission
	share := s.shareRepo.GetByDocumentAndUser(documentID, userID)
	return share != nil && (share.Permission == WRITE || share.Permission == OWNER)
}

// SearchDocuments searches documents
func (s *DocumentService) SearchDocuments(userID, query string) ([]*Document, error) {
	// Get user's documents and shared documents
	userDocs := s.documentRepo.GetByUserID(userID)
	sharedDocs := s.shareRepo.GetSharedDocuments(userID)
	
	allDocs := append(userDocs, sharedDocs...)
	
	results := []*Document{}
	queryLower := strings.ToLower(query)
	
	for _, doc := range allDocs {
		if strings.Contains(strings.ToLower(doc.Name), queryLower) {
			results = append(results, doc)
		}
	}
	
	return results, nil
}

// CreateFolder creates a folder
func (s *DocumentService) CreateFolder(
	userID, name string,
	parentFolderID string,
) (*Folder, error) {
	folder := &Folder{
		ID:            generateID(),
		UserID:        userID,
		Name:          name,
		ParentFolderID: parentFolderID,
		CreatedAt:     time.Now(),
	}
	
	return folder, s.folderRepo.Create(folder)
}

// MoveDocument moves document to new folder
func (s *DocumentService) MoveDocument(documentID, newFolderID string) error {
	document, err := s.documentRepo.GetByID(documentID)
	if err != nil {
		return err
	}
	
	document.FolderID = newFolderID
	return s.documentRepo.Update(document)
}

// ShareDocument shares a document
func (s *DocumentService) ShareDocument(
	documentID, sharedByUserID, sharedWithUserID string,
	permission Permission,
) error {
	document, err := s.documentRepo.GetByID(documentID)
	if err != nil {
		return err
	}
	
	if document.UserID != sharedByUserID {
		return errors.New("only owner can share")
	}
	
	share := &DocumentShare{
		ID:            generateID(),
		DocumentID:    documentID,
		SharedByUserID: sharedByUserID,
		SharedWithUserID: sharedWithUserID,
		Permission:    permission,
	}
	
	return s.shareRepo.Create(share)
}

// GetVersions returns document versions
func (s *DocumentService) GetVersions(documentID string) ([]*DocumentVersion, error) {
	return s.versionRepo.GetByDocumentID(documentID), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type DocumentRepository interface {
	Create(document *Document) error
	GetByID(id string) (*Document, error)
	GetByUserID(userID string) []*Document
	Update(document *Document) error
}

type FolderRepository interface {
	Create(folder *Folder) error
	GetByID(id string) (*Folder, error)
	GetByUserID(userID string) []*Folder
}

type VersionRepository interface {
	Create(version *DocumentVersion) error
	GetByDocumentID(documentID string) []*DocumentVersion
}

type ShareRepository interface {
	Create(share *DocumentShare) error
	GetByDocumentAndUser(documentID, userID string) *DocumentShare
	GetSharedDocuments(userID string) []*Document
}
```

---

## 🎯 Interview Presentation Tips

1. **Version Control**: "I maintain version history for document updates"
2. **Permission System**: "I check permissions before operations"
3. **Search**: "I search across user's and shared documents"
4. **Folder Organization**: "I support hierarchical folder structure"

---

## 💡 Key Design Decisions

- **Version History**: Track all document versions
- **Permission Checking**: Verify permissions before operations
- **Search Scope**: Include owned and shared documents
- **Folder Hierarchy**: Support nested folders
