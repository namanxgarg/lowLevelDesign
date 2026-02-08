# 🌐 Content Delivery Network (CDN) System - LLD Interview Solution

## 📋 Problem Statement

Design a CDN system where:
- Cache content at edge locations
- Route requests to nearest edge
- Invalidate cache
- Handle cache misses
- Monitor performance

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Content types? (Static files, images, videos)
2. Cache strategy? (LRU, TTL-based)
3. Cache invalidation?
4. Geographic distribution?
5. Load balancing?

**Functional Requirements:**
- Cache content
- Get content (cache hit/miss)
- Invalidate cache
- Route to edge
- Monitor cache stats

**Non-Functional:**
- Low latency
- High availability
- Efficient caching

---

### Step 2: Entity Design

**Entities:**

1. **Content**
   - ID, URL, Type, Size, TTL, CreatedAt

2. **EdgeServer**
   - ID, Location, IPAddress, Capacity, Status

3. **CacheEntry**
   - ID, ContentID, EdgeServerID, CachedAt, ExpiresAt, HitCount

**Enums:**
- ContentType: STATIC, IMAGE, VIDEO
- ServerStatus: ACTIVE, INACTIVE, MAINTENANCE

---

### Step 3: Service & Pattern Design

**Main Service: CDNService**

**Key Methods:**
- `GetContent(url, userLocation)` - Get content
- `CacheContent(contentID, edgeServerID, content)` - Cache
- `InvalidateCache(contentID)` - Invalidate
- `GetNearestEdge(userLocation)` - Get nearest edge
- `GetCacheStats(edgeServerID)` - Get stats

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"math"
	"sync"
	"time"
)

type ContentType string

const (
	STATIC ContentType = "STATIC"
	IMAGE  ContentType = "IMAGE"
	VIDEO  ContentType = "VIDEO"
)

type ServerStatus string

const (
	ACTIVE      ServerStatus = "ACTIVE"
	INACTIVE    ServerStatus = "INACTIVE"
	MAINTENANCE ServerStatus = "MAINTENANCE"
)

type Content struct {
	ID        string
	URL       string
	Type      ContentType
	Size      int64
	TTL       time.Duration
	CreatedAt time.Time
}

type EdgeServer struct {
	ID       string
	Location Location
	IPAddress string
	Capacity int64
	Status   ServerStatus
}

type Location struct {
	Latitude  float64
	Longitude float64
	City      string
}

type CacheEntry struct {
	ID          string
	ContentID   string
	EdgeServerID string
	Content     []byte
	CachedAt    time.Time
	ExpiresAt   time.Time
	HitCount    int
}

type CDNService struct {
	contentRepo    ContentRepository
	edgeRepo      EdgeRepository
	cacheRepo     CacheRepository
	
	// In-memory cache: URL -> edge server
	cacheMap      map[string]*CacheEntry
	cacheMutex    sync.RWMutex
}

func NewCDNService(
	contentRepo ContentRepository,
	edgeRepo EdgeRepository,
	cacheRepo CacheRepository,
) *CDNService {
	return &CDNService{
		contentRepo: contentRepo,
		edgeRepo:   edgeRepo,
		cacheRepo:  cacheRepo,
		cacheMap:   make(map[string]*CacheEntry),
	}
}

// GetContent gets content from CDN
func (s *CDNService) GetContent(url string, userLocation Location) ([]byte, error) {
	// Check cache
	s.cacheMutex.RLock()
	cacheEntry, exists := s.cacheMap[url]
	s.cacheMutex.RUnlock()
	
	if exists && time.Now().Before(cacheEntry.ExpiresAt) {
		// Cache hit
		cacheEntry.HitCount++
		s.cacheRepo.Update(cacheEntry)
		return cacheEntry.Content, nil
	}
	
	// Cache miss - get from origin
	content, err := s.fetchFromOrigin(url)
	if err != nil {
		return nil, err
	}
	
	// Cache at nearest edge
	edgeServer := s.getNearestEdge(userLocation)
	if edgeServer != nil {
		s.cacheContent(url, content, edgeServer.ID)
	}
	
	return content, nil
}

// cacheContent caches content at edge server
func (s *CDNService) cacheContent(url string, content []byte, edgeServerID string) {
	contentObj, _ := s.contentRepo.GetByURL(url)
	if contentObj == nil {
		return
	}
	
	expiresAt := time.Now().Add(contentObj.TTL)
	
	cacheEntry := &CacheEntry{
		ID:          generateID(),
		ContentID:   contentObj.ID,
		EdgeServerID: edgeServerID,
		Content:     content,
		CachedAt:    time.Now(),
		ExpiresAt:   expiresAt,
		HitCount:    0,
	}
	
	s.cacheRepo.Create(cacheEntry)
	
	// Update in-memory cache
	s.cacheMutex.Lock()
	s.cacheMap[url] = cacheEntry
	s.cacheMutex.Unlock()
}

// getNearestEdge finds nearest edge server
func (s *CDNService) getNearestEdge(userLocation Location) *EdgeServer {
	edgeServers := s.edgeRepo.GetActiveServers()
	
	if len(edgeServers) == 0 {
		return nil
	}
	
	var nearest *EdgeServer
	minDistance := math.MaxFloat64
	
	for _, server := range edgeServers {
		distance := s.calculateDistance(userLocation, server.Location)
		if distance < minDistance {
			minDistance = distance
			nearest = server
		}
	}
	
	return nearest
}

// calculateDistance calculates distance between locations
func (s *CDNService) calculateDistance(loc1, loc2 Location) float64 {
	const earthRadius = 6371 // km
	
	lat1 := loc1.Latitude * math.Pi / 180
	lat2 := loc2.Latitude * math.Pi / 180
	deltaLat := (loc2.Latitude - loc1.Latitude) * math.Pi / 180
	deltaLon := (loc2.Longitude - loc1.Longitude) * math.Pi / 180
	
	a := math.Sin(deltaLat/2)*math.Sin(deltaLat/2) +
		math.Cos(lat1)*math.Cos(lat2)*
			math.Sin(deltaLon/2)*math.Sin(deltaLon/2)
	c := 2 * math.Atan2(math.Sqrt(a), math.Sqrt(1-a))
	
	return earthRadius * c
}

// InvalidateCache invalidates cache for content
func (s *CDNService) InvalidateCache(url string) error {
	s.cacheMutex.Lock()
	delete(s.cacheMap, url)
	s.cacheMutex.Unlock()
	
	// Invalidate in database
	cacheEntries := s.cacheRepo.GetByURL(url)
	for _, entry := range cacheEntries {
		s.cacheRepo.Delete(entry.ID)
	}
	
	return nil
}

// GetCacheStats returns cache statistics
func (s *CDNService) GetCacheStats(edgeServerID string) (map[string]interface{}, error) {
	entries := s.cacheRepo.GetByEdgeServerID(edgeServerID)
	
	totalHits := 0
	totalSize := int64(0)
	
	for _, entry := range entries {
		totalHits += entry.HitCount
		totalSize += int64(len(entry.Content))
	}
	
	return map[string]interface{}{
		"totalEntries": len(entries),
		"totalHits":    totalHits,
		"totalSize":    totalSize,
	}, nil
}

// fetchFromOrigin fetches content from origin server
func (s *CDNService) fetchFromOrigin(url string) ([]byte, error) {
	// In production, fetch from origin server
	return []byte("content"), nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type ContentRepository interface {
	Create(content *Content) error
	GetByURL(url string) (*Content, error)
	GetByID(id string) (*Content, error)
}

type EdgeRepository interface {
	Create(server *EdgeServer) error
	GetActiveServers() []*EdgeServer
	GetByLocation(location Location) []*EdgeServer
}

type CacheRepository interface {
	Create(entry *CacheEntry) error
	GetByURL(url string) []*CacheEntry
	GetByEdgeServerID(edgeServerID string) []*CacheEntry
	Update(entry *CacheEntry) error
	Delete(id string) error
}
```

---

## 🎯 Interview Presentation Tips

1. **Nearest Edge**: "I find nearest edge server using distance calculation"
2. **Cache Strategy**: "I use TTL-based expiration and in-memory cache"
3. **Cache Invalidation**: "I support manual cache invalidation"
4. **Performance**: "I track cache hits and statistics"

---

## 💡 Key Design Decisions

- **Geographic Routing**: Route to nearest edge server
- **TTL-Based Caching**: Expire cache based on TTL
- **In-Memory Cache**: Fast lookup with in-memory map
- **Cache Statistics**: Track performance metrics
