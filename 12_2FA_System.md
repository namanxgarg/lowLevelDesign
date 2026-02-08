# 🔐 2FA System Design - LLD Interview Solution

## 📋 Problem Statement

Design a two-factor authentication (2FA) system where users can:
- Enable/disable 2FA
- Generate and verify TOTP codes
- Send SMS/Email OTP
- Backup codes for recovery

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. What 2FA methods? (TOTP, SMS, Email)
2. Backup codes needed?
3. Recovery process?
4. Rate limiting on verification attempts?

**Functional Requirements:**
- Enable 2FA (TOTP setup)
- Generate TOTP secret
- Verify TOTP code
- Send SMS/Email OTP
- Verify OTP
- Generate backup codes
- Disable 2FA

**Non-Functional:**
- Secure secret storage
- Time-based code generation
- Rate limiting

---

### Step 2: Entity Design

**Entities:**

1. **User2FA**
   - ID, UserID, Method, Secret, IsEnabled, CreatedAt

2. **OTPCode**
   - ID, UserID, Code, Type, ExpiresAt, IsUsed

3. **BackupCode**
   - ID, UserID, Code, IsUsed, CreatedAt

**Enums:**
- TwoFAMethod: TOTP, SMS, EMAIL
- OTPType: SMS, EMAIL

---

### Step 3: Service & Pattern Design

**Main Service: TwoFactorAuthService**

**Key Methods:**
- `Enable2FA(userID, method)` - Enable 2FA
- `GenerateTOTPSecret(userID)` - Generate TOTP secret
- `VerifyTOTP(userID, code)` - Verify TOTP code
- `SendOTP(userID, type)` - Send OTP
- `VerifyOTP(userID, code)` - Verify OTP
- `GenerateBackupCodes(userID)` - Generate backup codes
- `VerifyBackupCode(userID, code)` - Verify backup code
- `Disable2FA(userID)` - Disable 2FA

---

### Step 4: Code Implementation

```go
package main

import (
	"crypto/rand"
	"encoding/base32"
	"errors"
	"fmt"
	"math/big"
	"sync"
	"time"
	
	"github.com/pquerna/otp"
	"github.com/pquerna/otp/totp"
)

type TwoFAMethod string

const (
	TOTP TwoFAMethod = "TOTP"
	SMS  TwoFAMethod = "SMS"
	EMAIL TwoFAMethod = "EMAIL"
)

type OTPType string

const (
	OTP_SMS   OTPType = "SMS"
	OTP_EMAIL OTPType = "EMAIL"
)

type User2FA struct {
	ID        string
	UserID    string
	Method    TwoFAMethod
	Secret    string // Encrypted
	IsEnabled bool
	CreatedAt time.Time
}

type OTPCode struct {
	ID        string
	UserID    string
	Code      string
	Type      OTPType
	ExpiresAt time.Time
	IsUsed    bool
	CreatedAt time.Time
}

type BackupCode struct {
	ID        string
	UserID    string
	Code      string
	IsUsed    bool
	CreatedAt time.Time
}

type TwoFactorAuthService struct {
	user2FARepo   User2FARepository
	otpRepo       OTPRepository
	backupCodeRepo BackupCodeRepository
	
	// Rate limiting
	attempts      map[string][]time.Time
	attemptsMutex sync.Mutex
	
	maxAttempts int
	windowDuration time.Duration
}

func NewTwoFactorAuthService(
	user2FARepo User2FARepository,
	otpRepo OTPRepository,
	backupCodeRepo BackupCodeRepository,
) *TwoFactorAuthService {
	return &TwoFactorAuthService{
		user2FARepo:     user2FARepo,
		otpRepo:         otpRepo,
		backupCodeRepo:  backupCodeRepo,
		attempts:        make(map[string][]time.Time),
		maxAttempts:     5,
		windowDuration:  15 * time.Minute,
	}
}

// Enable2FA enables 2FA for a user
func (s *TwoFactorAuthService) Enable2FA(userID string, method TwoFAMethod) (*User2FA, string, error) {
	// Check if already enabled
	existing, _ := s.user2FARepo.GetByUserID(userID)
	if existing != nil && existing.IsEnabled {
		return nil, "", errors.New("2FA already enabled")
	}
	
	var secret string
	var err error
	
	if method == TOTP {
		secret, err = s.GenerateTOTPSecret(userID)
		if err != nil {
			return nil, "", err
		}
	}
	
	user2FA := &User2FA{
		ID:        generateID(),
		UserID:    userID,
		Method:    method,
		Secret:    s.encryptSecret(secret), // Encrypt before storing
		IsEnabled: false, // Not enabled until verified
		CreatedAt: time.Now(),
	}
	
	if err := s.user2FARepo.CreateOrUpdate(user2FA); err != nil {
		return nil, "", err
	}
	
	// Return secret for TOTP setup (QR code generation)
	return user2FA, secret, nil
}

// GenerateTOTPSecret generates a TOTP secret
func (s *TwoFactorAuthService) GenerateTOTPSecret(userID string) (string, error) {
	key, err := totp.Generate(totp.GenerateOpts{
		Issuer:      "MyApp",
		AccountName: userID,
		Period:      30,
		Digits:      otp.DigitsSix,
		Algorithm:   otp.AlgorithmSHA1,
	})
	
	if err != nil {
		return "", err
	}
	
	return key.Secret(), nil
}

// VerifyTOTP verifies a TOTP code
func (s *TwoFactorAuthService) VerifyTOTP(userID, code string) (bool, error) {
	// Rate limiting
	if !s.checkRateLimit(userID) {
		return false, errors.New("too many attempts")
	}
	
	user2FA, err := s.user2FARepo.GetByUserID(userID)
	if err != nil {
		return false, err
	}
	
	if !user2FA.IsEnabled {
		return false, errors.New("2FA not enabled")
	}
	
	secret := s.decryptSecret(user2FA.Secret)
	
	// Verify code
	valid := totp.Validate(code, secret)
	
	if valid {
		// Clear attempts on success
		s.clearAttempts(userID)
		
		// Enable 2FA if not already enabled (first verification)
		if !user2FA.IsEnabled {
			user2FA.IsEnabled = true
			s.user2FARepo.CreateOrUpdate(user2FA)
		}
	} else {
		s.recordAttempt(userID)
	}
	
	return valid, nil
}

// SendOTP sends OTP via SMS or Email
func (s *TwoFactorAuthService) SendOTP(userID string, otpType OTPType) error {
	// Generate 6-digit OTP
	code := s.generateOTPCode(6)
	
	otpCode := &OTPCode{
		ID:        generateID(),
		UserID:    userID,
		Code:      s.hashCode(code), // Hash before storing
		Type:      otpType,
		ExpiresAt: time.Now().Add(10 * time.Minute),
		IsUsed:    false,
		CreatedAt: time.Now(),
	}
	
	if err := s.otpRepo.Create(otpCode); err != nil {
		return err
	}
	
	// Send OTP (SMS/Email service)
	// In production, integrate with SMS/Email service
	if otpType == OTP_SMS {
		// sendSMS(userID, code)
	} else {
		// sendEmail(userID, code)
	}
	
	return nil
}

// VerifyOTP verifies SMS/Email OTP
func (s *TwoFactorAuthService) VerifyOTP(userID, code string) (bool, error) {
	if !s.checkRateLimit(userID) {
		return false, errors.New("too many attempts")
	}
	
	otpCode, err := s.otpRepo.GetLatestByUser(userID)
	if err != nil {
		return false, errors.New("OTP not found")
	}
	
	if otpCode.IsUsed {
		return false, errors.New("OTP already used")
	}
	
	if time.Now().After(otpCode.ExpiresAt) {
		return false, errors.New("OTP expired")
	}
	
	hashedCode := s.hashCode(code)
	if otpCode.Code != hashedCode {
		s.recordAttempt(userID)
		return false, nil
	}
	
	// Mark as used
	otpCode.IsUsed = true
	s.otpRepo.Update(otpCode)
	
	s.clearAttempts(userID)
	return true, nil
}

// GenerateBackupCodes generates backup codes
func (s *TwoFactorAuthService) GenerateBackupCodes(userID string) ([]string, error) {
	// Delete old backup codes
	s.backupCodeRepo.DeleteByUserID(userID)
	
	codes := []string{}
	backupCodes := []*BackupCode{}
	
	for i := 0; i < 10; i++ {
		code := s.generateBackupCode()
		codes = append(codes, code)
		
		backupCode := &BackupCode{
			ID:        generateID(),
			UserID:    userID,
			Code:      s.hashCode(code),
			IsUsed:    false,
			CreatedAt: time.Now(),
		}
		backupCodes = append(backupCodes, backupCode)
	}
	
	if err := s.backupCodeRepo.CreateBatch(backupCodes); err != nil {
		return nil, err
	}
	
	return codes, nil
}

// VerifyBackupCode verifies a backup code
func (s *TwoFactorAuthService) VerifyBackupCode(userID, code string) (bool, error) {
	backupCodes := s.backupCodeRepo.GetByUserID(userID)
	
	hashedCode := s.hashCode(code)
	for _, backupCode := range backupCodes {
		if !backupCode.IsUsed && backupCode.Code == hashedCode {
			backupCode.IsUsed = true
			s.backupCodeRepo.Update(backupCode)
			return true, nil
		}
	}
	
	return false, nil
}

// Disable2FA disables 2FA
func (s *TwoFactorAuthService) Disable2FA(userID string) error {
	user2FA, err := s.user2FARepo.GetByUserID(userID)
	if err != nil {
		return err
	}
	
	user2FA.IsEnabled = false
	user2FA.Secret = "" // Clear secret
	
	return s.user2FARepo.CreateOrUpdate(user2FA)
}

// Helper methods
func (s *TwoFactorAuthService) generateOTPCode(length int) string {
	code := ""
	for i := 0; i < length; i++ {
		num, _ := rand.Int(rand.Reader, big.NewInt(10))
		code += fmt.Sprintf("%d", num.Int64())
	}
	return code
}

func (s *TwoFactorAuthService) generateBackupCode() string {
	// Generate 8-character alphanumeric code
	chars := "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
	code := ""
	for i := 0; i < 8; i++ {
		num, _ := rand.Int(rand.Reader, big.NewInt(int64(len(chars))))
		code += string(chars[num.Int64()])
	}
	return code
}

func (s *TwoFactorAuthService) hashCode(code string) string {
	// In production, use proper hashing (bcrypt, argon2)
	return code // Simplified
}

func (s *TwoFactorAuthService) encryptSecret(secret string) string {
	// In production, use proper encryption (AES-256)
	return secret // Simplified
}

func (s *TwoFactorAuthService) decryptSecret(encrypted string) string {
	// In production, use proper decryption
	return encrypted // Simplified
}

// Rate limiting
func (s *TwoFactorAuthService) checkRateLimit(userID string) bool {
	s.attemptsMutex.Lock()
	defer s.attemptsMutex.Unlock()
	
	now := time.Now()
	cutoff := now.Add(-s.windowDuration)
	
	attempts, exists := s.attempts[userID]
	if !exists {
		return true
	}
	
	// Remove old attempts
	validAttempts := []time.Time{}
	for _, attempt := range attempts {
		if attempt.After(cutoff) {
			validAttempts = append(validAttempts, attempt)
		}
	}
	
	s.attempts[userID] = validAttempts
	
	return len(validAttempts) < s.maxAttempts
}

func (s *TwoFactorAuthService) recordAttempt(userID string) {
	s.attemptsMutex.Lock()
	defer s.attemptsMutex.Unlock()
	
	if s.attempts[userID] == nil {
		s.attempts[userID] = []time.Time{}
	}
	
	s.attempts[userID] = append(s.attempts[userID], time.Now())
}

func (s *TwoFactorAuthService) clearAttempts(userID string) {
	s.attemptsMutex.Lock()
	defer s.attemptsMutex.Unlock()
	delete(s.attempts, userID)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type User2FARepository interface {
	CreateOrUpdate(user2FA *User2FA) error
	GetByUserID(userID string) (*User2FA, error)
}

type OTPRepository interface {
	Create(otp *OTPCode) error
	GetLatestByUser(userID string) (*OTPCode, error)
	Update(otp *OTPCode) error
}

type BackupCodeRepository interface {
	CreateBatch(codes []*BackupCode) error
	GetByUserID(userID string) []*BackupCode
	Update(code *BackupCode) error
	DeleteByUserID(userID string) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Security**: "I encrypt secrets and hash OTP codes before storing"
2. **Rate Limiting**: "I limit verification attempts to prevent brute force"
3. **TOTP Standard**: "I use RFC 6238 compliant TOTP generation"
4. **Backup Codes**: "I generate one-time backup codes for recovery"

---

## 💡 Key Design Decisions

- **Secret Encryption**: Encrypt TOTP secrets at rest
- **Code Hashing**: Hash OTP codes before storage
- **Rate Limiting**: Prevent brute force attacks
- **Backup Codes**: Provide recovery mechanism
