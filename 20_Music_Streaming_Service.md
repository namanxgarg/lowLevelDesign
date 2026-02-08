# 🎵 Music Streaming Service - LLD Interview Solution

## 📋 Problem Statement

Design a music streaming service where users can:
- Search songs/artists
- Play songs
- Create playlists
- Follow artists
- View recently played

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Streaming vs download?
2. Playlist sharing?
3. Offline playback?
4. Recommendation system?
5. Subscription tiers?

**Functional Requirements:**
- Search songs/artists
- Play song
- Create playlist
- Add to playlist
- Follow artist
- Get recommendations

**Non-Functional:**
- Fast search
- Handle large music library

---

### Step 2: Entity Design

**Entities:**

1. **Song**
   - ID, Title, ArtistID, AlbumID, Duration, Genre, PlayCount, URL

2. **Artist**
   - ID, Name, Bio, FollowerCount

3. **Playlist**
   - ID, UserID, Name, IsPublic, CreatedAt

4. **PlaylistSong**
   - ID, PlaylistID, SongID, Position

5. **UserPlayHistory**
   - ID, UserID, SongID, PlayedAt

**Enums:**
- Genre: POP, ROCK, JAZZ, CLASSICAL, etc.

---

### Step 3: Service & Pattern Design

**Main Service: MusicService**

**Key Methods:**
- `SearchSongs(query, limit)` - Search songs
- `PlaySong(userID, songID)` - Play song
- `CreatePlaylist(userID, name, isPublic)` - Create playlist
- `AddToPlaylist(playlistID, songID)` - Add song
- `GetPlaylist(playlistID)` - Get playlist
- `GetRecentlyPlayed(userID, limit)` - Get history

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sort"
	"strings"
	"sync"
	"time"
)

type Genre string

const (
	POP       Genre = "POP"
	ROCK      Genre = "ROCK"
	JAZZ      Genre = "JAZZ"
	CLASSICAL Genre = "CLASSICAL"
)

type Song struct {
	ID        string
	Title     string
	ArtistID  string
	AlbumID   string
	Duration  int // seconds
	Genre     Genre
	PlayCount int
	URL       string
}

type Artist struct {
	ID            string
	Name          string
	Bio           string
	FollowerCount int
}

type Playlist struct {
	ID        string
	UserID    string
	Name      string
	IsPublic  bool
	CreatedAt time.Time
}

type PlaylistSong struct {
	ID         string
	PlaylistID string
	SongID     string
	Position   int
}

type UserPlayHistory struct {
	ID       string
	UserID   string
	SongID   string
	PlayedAt time.Time
}

type MusicService struct {
	songRepo      SongRepository
	artistRepo   ArtistRepository
	playlistRepo PlaylistRepository
	playlistSongRepo PlaylistSongRepository
	historyRepo  HistoryRepository
	
	mu sync.Mutex
}

func NewMusicService(
	songRepo SongRepository,
	artistRepo ArtistRepository,
	playlistRepo PlaylistRepository,
	playlistSongRepo PlaylistSongRepository,
	historyRepo HistoryRepository,
) *MusicService {
	return &MusicService{
		songRepo:        songRepo,
		artistRepo:      artistRepo,
		playlistRepo:    playlistRepo,
		playlistSongRepo: playlistSongRepo,
		historyRepo:     historyRepo,
	}
}

// SearchSongs searches songs by query
func (s *MusicService) SearchSongs(query string, limit int) ([]*Song, error) {
	// In production, use full-text search (Elasticsearch)
	allSongs := s.songRepo.GetAll(limit * 2)
	
	queryLower := strings.ToLower(query)
	results := []*Song{}
	
	for _, song := range allSongs {
		if strings.Contains(strings.ToLower(song.Title), queryLower) {
			results = append(results, song)
			if len(results) >= limit {
				break
			}
		}
	}
	
	return results, nil
}

// PlaySong plays a song and records history
func (s *MusicService) PlaySong(userID, songID string) error {
	song, err := s.songRepo.GetByID(songID)
	if err != nil {
		return err
	}
	
	// Record play history
	history := &UserPlayHistory{
		ID:       generateID(),
		UserID:   userID,
		SongID:   songID,
		PlayedAt: time.Now(),
	}
	
	if err := s.historyRepo.Create(history); err != nil {
		return err
	}
	
	// Increment play count
	song.PlayCount++
	s.songRepo.Update(song)
	
	return nil
}

// CreatePlaylist creates a new playlist
func (s *MusicService) CreatePlaylist(userID, name string, isPublic bool) (*Playlist, error) {
	playlist := &Playlist{
		ID:        generateID(),
		UserID:    userID,
		Name:      name,
		IsPublic:  isPublic,
		CreatedAt: time.Now(),
	}
	
	return playlist, s.playlistRepo.Create(playlist)
}

// AddToPlaylist adds a song to playlist
func (s *MusicService) AddToPlaylist(playlistID, songID string) error {
	// Verify playlist exists
	playlist, err := s.playlistRepo.GetByID(playlistID)
	if err != nil {
		return err
	}
	
	// Check if song already in playlist
	existing := s.playlistSongRepo.GetByPlaylistAndSong(playlistID, songID)
	if existing != nil {
		return errors.New("song already in playlist")
	}
	
	// Get max position
	songs := s.playlistSongRepo.GetByPlaylistID(playlistID)
	maxPosition := 0
	for _, ps := range songs {
		if ps.Position > maxPosition {
			maxPosition = ps.Position
		}
	}
	
	playlistSong := &PlaylistSong{
		ID:         generateID(),
		PlaylistID: playlistID,
		SongID:     songID,
		Position:   maxPosition + 1,
	}
	
	return s.playlistSongRepo.Create(playlistSong)
}

// GetPlaylist returns playlist with songs
func (s *MusicService) GetPlaylist(playlistID string) (*Playlist, []*Song, error) {
	playlist, err := s.playlistRepo.GetByID(playlistID)
	if err != nil {
		return nil, nil, err
	}
	
	playlistSongs := s.playlistSongRepo.GetByPlaylistID(playlistID)
	sort.Slice(playlistSongs, func(i, j int) bool {
		return playlistSongs[i].Position < playlistSongs[j].Position
	})
	
	songs := []*Song{}
	for _, ps := range playlistSongs {
		song, _ := s.songRepo.GetByID(ps.SongID)
		if song != nil {
			songs = append(songs, song)
		}
	}
	
	return playlist, songs, nil
}

// GetRecentlyPlayed returns recently played songs
func (s *MusicService) GetRecentlyPlayed(userID string, limit int) ([]*Song, error) {
	history := s.historyRepo.GetByUserID(userID, limit)
	
	songs := []*Song{}
	for _, h := range history {
		song, _ := s.songRepo.GetByID(h.SongID)
		if song != nil {
			songs = append(songs, song)
		}
	}
	
	return songs, nil
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type SongRepository interface {
	GetByID(id string) (*Song, error)
	GetAll(limit int) []*Song
	Update(song *Song) error
}

type ArtistRepository interface {
	GetByID(id string) (*Artist, error)
	SearchByName(name string) []*Artist
}

type PlaylistRepository interface {
	Create(playlist *Playlist) error
	GetByID(id string) (*Playlist, error)
	GetByUserID(userID string) []*Playlist
}

type PlaylistSongRepository interface {
	Create(playlistSong *PlaylistSong) error
	GetByPlaylistID(playlistID string) []*PlaylistSong
	GetByPlaylistAndSong(playlistID, songID string) *PlaylistSong
}

type HistoryRepository interface {
	Create(history *UserPlayHistory) error
	GetByUserID(userID string, limit int) []*UserPlayHistory
}
```

---

## 🎯 Interview Presentation Tips

1. **Search**: "I use string matching (in production, Elasticsearch)"
2. **Play History**: "I track play history for recommendations"
3. **Playlist Management**: "I maintain position for playlist ordering"
4. **Play Count**: "I increment play count for popularity tracking"

---

## 💡 Key Design Decisions

- **Play History**: Track user listening history
- **Playlist Ordering**: Use position numbers
- **Play Count**: Track song popularity
- **Search**: Simple string matching (can be enhanced)
