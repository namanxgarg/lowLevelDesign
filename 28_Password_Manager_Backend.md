# 🔐 Password Manager Backend Design - LLD Interview Solution

## 📋 Problem Statement

Design a password manager backend where users can:
- Store encrypted passwords
- Generate strong passwords
- Share passwords securely
- Organize passwords in folders
- Search passwords

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Encryption method? (AES-256)
2. Master password handling?
3. Password sharing mechanism?
4. Folder organization?
5. Password strength requirements?

**Functional Requirements:**
- Store password (encrypted)
- Retrieve password (decrypt)
- Generate password
- Share password
- Organize in folders
- Search passwords

**Non-Functional:**
- Secure encryption
- Fast search
- Access control

---

### Step 2: Entity Design

**Entities:**

1. **PasswordEntry**
   - ID, UserID, FolderID, Title, Username, EncryptedPassword, URL, Notes, CreatedAt

2. **Folder**
   - ID, UserID, Name, ParentFolderID

3. **PasswordShare**
   - ID, PasswordEntryID, SharedByUserID, SharedWithUserID, Permission, CreatedAt

**Enums:**
- Permission: READ_ONLY, READ_WRITE

---

### Step 3: Service & Pattern Design

**Main Service: PasswordService**

**Key Methods:**
- `StorePassword(userID, title, username, password, folderID)` - Store
- `GetPassword(entryID, userID)` - Get (decrypt)
- `GeneratePassword(length, includeSpecial)` - Generate
- `SharePassword(entryID, sharedBy, sharedWith, permission)` - Share
- `SearchPasswords(userID, query)` - Search

---

### Step 4: Code Implementation

```go
package main

import (
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"crypto/sha256"
	"errors"
	"fmt"
	"io"
	"strings"
	"sync"
	"time"
)

type Permission string

const (
	READ_ONLY  Permission = "READ_ONLY"
	READ_WRITE Permission = "READ_WRITE"
)

type PasswordEntry struct {
	ID               string
	UserID           string
	FolderID         string
	Title            string
	Username         string
	EncryptedPassword string
	URL              string
	Notes            string
	CreatedAt        time.Time
}

type Folder struct {
	ID            string
	UserID        string
	Name          string
	ParentFolderID string
	CreatedAt     time.Time
}

type PasswordShare struct {
	ID             string
	PasswordEntryID string
	SharedByUserID  string
	SharedWithUserID string
	Permission     Permission
	CreatedAt      time.Time
}

type PasswordService struct {
	entryRepo  PasswordRepository
	folderRepo FolderRepository
	shareRepo  ShareRepository
	
	// Encryption key (in production, derive from master password)
	encryptionKey []byte
	mu           sync.Mutex
}

func NewPasswordService(
	entryRepo PasswordRepository,
	folderRepo FolderRepository,
	shareRepo ShareRepository,
	encryptionKey []byte,
) *PasswordService {
	return &PasswordService{
		entryRepo:     entryRepo,
		folderRepo:    folderRepo,
		shareRepo:     shareRepo,
		encryptionKey: encryptionKey,
	}
}

// StorePassword stores an encrypted password
func (s *PasswordService) StorePassword(
	userID, title, username, password string,
	folderID string,
) (*PasswordEntry, error) {
	// Encrypt password
	encrypted, err := s.encrypt(password)
	if err != nil {
		return nil, err
	}
	
	entry := &PasswordEntry{
		ID:               generateID(),
		UserID:           userID,
		FolderID:         folderID,
		Title:            title,
		Username:         username,
		EncryptedPassword: encrypted,
		CreatedAt:        time.Now(),
	}
	
	return entry, s.entryRepo.Create(entry)
}

// GetPassword retrieves and decrypts password
func (s *PasswordService) GetPassword(entryID, userID string) (string, error) {
	entry, err := s.entryRepo.GetByID(entryID)
	if err != nil {
		return "", err
	}
	
	// Check access
	if !s.hasAccess(entryID, userID) {
		return "", errors.New("unauthorized access")
	}
	
	// Decrypt password
	password, err := s.decrypt(entry.EncryptedPassword)
	if err != nil {
		return "", err
	}
	
	return password, nil
}

// hasAccess checks if user has access to password
func (s *PasswordService) hasAccess(entryID, userID string) bool {
	entry, _ := s.entryRepo.GetByID(entryID)
	if entry == nil {
		return false
	}
	
	// Owner has access
	if entry.UserID == userID {
		return true
	}
	
	// Check if shared
	share := s.shareRepo.GetByEntryAndUser(entryID, userID)
	return share != nil
}

// GeneratePassword generates a strong password
func (s *PasswordService) GeneratePassword(length int, includeSpecial bool) string {
	chars := "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
	if includeSpecial {
		chars += "!@#$%^&*()_+-=[]{}|;:,.<>?"
	}
	
	password := make([]byte, length)
	for i := range password {
		num, _ := rand.Int(rand.Reader, big.NewInt(int64(len(chars))))
		password[i] = chars[num.Int64()]
	}
	
	return string(password)
}

// SharePassword shares a password with another user
func (s *PasswordService) SharePassword(
	entryID, sharedByUserID, sharedWithUserID string,
	permission Permission,
) error {
	entry, err := s.entryRepo.GetByID(entryID)
	if err != nil {
		return err
	}
	
	if entry.UserID != sharedByUserID {
		return errors.New("only owner can share")
	}
	
	share := &PasswordShare{
		ID:             generateID(),
		PasswordEntryID: entryID,
		SharedByUserID:  sharedByUserID,
		SharedWithUserID: sharedWithUserID,
		Permission:     permission,
		CreatedAt:      time.Now(),
	}
	
	return s.shareRepo.Create(share)
}

// SearchPasswords searches passwords
func (s *PasswordService) SearchPasswords(userID, query string) ([]*PasswordEntry, error) {
	entries := s.entryRepo.GetByUserID(userID)
	
	results := []*PasswordEntry{}
	queryLower := strings.ToLower(query)
	
	for _, entry := range entries {
		if strings.Contains(strings.ToLower(entry.Title), queryLower) ||
			strings.Contains(strings.ToLower(entry.Username), queryLower) ||
			strings.Contains(strings.ToLower(entry.URL), queryLower) {
			results = append(results, entry)
		}
	}
	
	return results, nil
}

// encrypt encrypts password using AES-256
func (s *PasswordService) encrypt(plaintext string) (string, error) {
	block, err := aes.NewCipher(s.encryptionKey)
	if err != nil {
		return "", err
	}
	
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return "", err
	}
	
	nonce := make([]byte, gcm.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return "", err
	}
	
	ciphertext := gcm.Seal(nonce, nonce, []byte(plaintext), nil)
	return fmt.Sprintf("%x", ciphertext), nil
}

// decrypt decrypts password
func (s *PasswordService) decrypt(encrypted string) (string, error) {
	data := []byte(encrypted)
	
	block, err := aes.NewCipher(s.encryptionKey)
	if err != nil {
		return "", err
	}
	
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return "", err
	}
	
	nonceSize := gcm.NonceSize()
	nonce, ciphertext := data[:nonceSize], data[nonceSize:]
	
	plaintext, err := gcm.Open(nil, nonce, ciphertext, nil)
	if err != nil {
		return "", err
	}
	
	return string(plaintext), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type PasswordRepository interface {
	Create(entry *PasswordEntry) error
	GetByID(id string) (*PasswordEntry, error)
	GetByUserID(userID string) []*PasswordEntry
	Update(entry *PasswordEntry) error
}

type FolderRepository interface {
	Create(folder *Folder) error
	GetByID(id string) (*Folder, error)
	GetByUserID(userID string) []*Folder
}

type ShareRepository interface {
	Create(share *PasswordShare) error
	GetByEntryAndUser(entryID, userID string) *PasswordShare
}
```

---

## 🎯 Interview Presentation Tips

1. **Encryption**: "I use AES-256-GCM for encryption"
2. **Access Control**: "I check ownership and shares before access"
3. **Password Generation**: "I generate cryptographically secure passwords"
4. **Sharing**: "I support read-only and read-write permissions"

---

## 💡 Key Design Decisions

- **AES-256 Encryption**: Industry-standard encryption
- **Access Control**: Owner + shared users
- **Password Generation**: Cryptographically secure random generation
- **Sharing Mechanism**: Permission-based sharing
