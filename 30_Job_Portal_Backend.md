# 💼 Job Portal Backend (LinkedIn Jobs-like) - LLD Interview Solution

## 📋 Problem Statement

Design a job portal backend where:
- Companies can post jobs
- Job seekers can search and apply
- Track applications
- Match jobs with candidates
- Save jobs

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Job search filters? (Location, salary, experience)
2. Application status tracking?
3. Resume/CV storage?
4. Job matching algorithm?
5. Saved jobs feature?

**Functional Requirements:**
- Post job
- Search jobs
- Apply to job
- Track application status
- Save job
- Match jobs

**Non-Functional:**
- Fast job search
- Handle high application volume

---

### Step 2: Entity Design

**Entities:**

1. **Job**
   - ID, CompanyID, Title, Description, Location, Salary, Experience, PostedDate, Status

2. **Application**
   - ID, JobID, CandidateID, Status, AppliedDate, ResumeURL

3. **SavedJob**
   - ID, JobID, UserID, SavedDate

4. **Company**
   - ID, Name, Industry, Location

**Enums:**
- ApplicationStatus: PENDING, REVIEWING, ACCEPTED, REJECTED
- JobStatus: ACTIVE, CLOSED, DRAFT

---

### Step 3: Service & Pattern Design

**Main Service: JobService**

**Key Methods:**
- `PostJob(companyID, title, description, location, salary)` - Post job
- `SearchJobs(query, filters, limit, offset)` - Search
- `ApplyToJob(jobID, candidateID, resumeURL)` - Apply
- `GetApplicationStatus(applicationID)` - Get status
- `SaveJob(jobID, userID)` - Save job
- `MatchJobs(candidateID)` - Match jobs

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

type ApplicationStatus string

const (
	PENDING   ApplicationStatus = "PENDING"
	REVIEWING ApplicationStatus = "REVIEWING"
	ACCEPTED  ApplicationStatus = "ACCEPTED"
	REJECTED  ApplicationStatus = "REJECTED"
)

type JobStatus string

const (
	ACTIVE JobStatus = "ACTIVE"
	CLOSED JobStatus = "CLOSED"
	DRAFT  JobStatus = "DRAFT"
)

type Job struct {
	ID          string
	CompanyID   string
	Title       string
	Description string
	Location    string
	Salary      float64
	Experience  int // years
	PostedDate  time.Time
	Status      JobStatus
}

type Application struct {
	ID          string
	JobID       string
	CandidateID string
	Status      ApplicationStatus
	AppliedDate time.Time
	ResumeURL   string
}

type SavedJob struct {
	ID        string
	JobID     string
	UserID    string
	SavedDate time.Time
}

type Company struct {
	ID       string
	Name     string
	Industry string
	Location string
}

type JobService struct {
	jobRepo        JobRepository
	applicationRepo ApplicationRepository
	savedJobRepo   SavedJobRepository
	companyRepo    CompanyRepository
	
	mu sync.Mutex
}

func NewJobService(
	jobRepo JobRepository,
	applicationRepo ApplicationRepository,
	savedJobRepo SavedJobRepository,
	companyRepo CompanyRepository,
) *JobService {
	return &JobService{
		jobRepo:        jobRepo,
		applicationRepo: applicationRepo,
		savedJobRepo:   savedJobRepo,
		companyRepo:    companyRepo,
	}
}

// PostJob posts a new job
func (s *JobService) PostJob(
	companyID, title, description, location string,
	salary float64,
	experience int,
) (*Job, error) {
	job := &Job{
		ID:          generateID(),
		CompanyID:   companyID,
		Title:       title,
		Description: description,
		Location:    location,
		Salary:      salary,
		Experience:  experience,
		PostedDate:  time.Now(),
		Status:      ACTIVE,
	}
	
	return job, s.jobRepo.Create(job)
}

// SearchJobs searches for jobs
func (s *JobService) SearchJobs(
	query string,
	filters map[string]interface{},
	limit, offset int,
) ([]*Job, error) {
	allJobs := s.jobRepo.GetActiveJobs(limit * 2)
	
	results := []*Job{}
	queryLower := strings.ToLower(query)
	
	for _, job := range allJobs {
		// Text search
		if query != "" {
			if !strings.Contains(strings.ToLower(job.Title), queryLower) &&
				!strings.Contains(strings.ToLower(job.Description), queryLower) {
				continue
			}
		}
		
		// Apply filters
		if location, ok := filters["location"].(string); ok {
			if !strings.Contains(strings.ToLower(job.Location), strings.ToLower(location)) {
				continue
			}
		}
		
		if minSalary, ok := filters["minSalary"].(float64); ok {
			if job.Salary < minSalary {
				continue
			}
		}
		
		if maxExperience, ok := filters["maxExperience"].(int); ok {
			if job.Experience > maxExperience {
				continue
			}
		}
		
		results = append(results, job)
	}
	
	// Paginate
	start := offset
	end := offset + limit
	if start > len(results) {
		return []*Job{}, nil
	}
	if end > len(results) {
		end = len(results)
	}
	
	return results[start:end], nil
}

// ApplyToJob applies to a job
func (s *JobService) ApplyToJob(jobID, candidateID, resumeURL string) (*Application, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	job, err := s.jobRepo.GetByID(jobID)
	if err != nil {
		return nil, err
	}
	
	if job.Status != ACTIVE {
		return nil, errors.New("job is not active")
	}
	
	// Check if already applied
	existing := s.applicationRepo.GetByJobAndCandidate(jobID, candidateID)
	if existing != nil {
		return nil, errors.New("already applied to this job")
	}
	
	application := &Application{
		ID:          generateID(),
		JobID:       jobID,
		CandidateID: candidateID,
		Status:      PENDING,
		AppliedDate: time.Now(),
		ResumeURL:   resumeURL,
	}
	
	return application, s.applicationRepo.Create(application)
}

// GetApplicationStatus returns application status
func (s *JobService) GetApplicationStatus(applicationID string) (*Application, error) {
	return s.applicationRepo.GetByID(applicationID)
}

// UpdateApplicationStatus updates application status
func (s *JobService) UpdateApplicationStatus(
	applicationID string,
	status ApplicationStatus,
) error {
	application, err := s.applicationRepo.GetByID(applicationID)
	if err != nil {
		return err
	}
	
	application.Status = status
	return s.applicationRepo.Update(application)
}

// SaveJob saves a job for later
func (s *JobService) SaveJob(jobID, userID string) error {
	// Check if already saved
	existing := s.savedJobRepo.GetByJobAndUser(jobID, userID)
	if existing != nil {
		return errors.New("job already saved")
	}
	
	savedJob := &SavedJob{
		ID:        generateID(),
		JobID:     jobID,
		UserID:    userID,
		SavedDate: time.Now(),
	}
	
	return s.savedJobRepo.Create(savedJob)
}

// GetSavedJobs returns saved jobs for user
func (s *JobService) GetSavedJobs(userID string) ([]*Job, error) {
	savedJobs := s.savedJobRepo.GetByUserID(userID)
	
	jobs := []*Job{}
	for _, saved := range savedJobs {
		job, _ := s.jobRepo.GetByID(saved.JobID)
		if job != nil {
			jobs = append(jobs, job)
		}
	}
	
	return jobs, nil
}

// MatchJobs matches jobs with candidate profile
func (s *JobService) MatchJobs(candidateID string, candidateSkills []string) ([]*Job, error) {
	allJobs := s.jobRepo.GetActiveJobs(1000)
	
	matchedJobs := []*Job{}
	
	for _, job := range allJobs {
		// Simple matching: check if job description contains candidate skills
		score := 0
		jobDescLower := strings.ToLower(job.Description)
		
		for _, skill := range candidateSkills {
			if strings.Contains(jobDescLower, strings.ToLower(skill)) {
				score++
			}
		}
		
		if score > 0 {
			matchedJobs = append(matchedJobs, job)
		}
	}
	
	return matchedJobs, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type JobRepository interface {
	Create(job *Job) error
	GetByID(id string) (*Job, error)
	GetActiveJobs(limit int) []*Job
	Update(job *Job) error
}

type ApplicationRepository interface {
	Create(application *Application) error
	GetByID(id string) (*Application, error)
	GetByJobAndCandidate(jobID, candidateID string) *Application
	GetByCandidateID(candidateID string) []*Application
	Update(application *Application) error
}

type SavedJobRepository interface {
	Create(savedJob *SavedJob) error
	GetByJobAndUser(jobID, userID string) *SavedJob
	GetByUserID(userID string) []*SavedJob
}

type CompanyRepository interface {
	Create(company *Company) error
	GetByID(id string) (*Company, error)
}
```

---

## 🎯 Interview Presentation Tips

1. **Job Search**: "I support text search and multiple filters"
2. **Application Tracking**: "I track application status through workflow"
3. **Duplicate Prevention**: "I prevent duplicate applications"
4. **Job Matching**: "I match jobs based on skills (can be enhanced with ML)"

---

## 💡 Key Design Decisions

- **Search & Filter**: Multiple search criteria
- **Application Status**: Track through workflow
- **Saved Jobs**: Allow users to save for later
- **Job Matching**: Skill-based matching algorithm
