# Phase 2: Enhanced Features Plan (Weeks 3-4)

## Goal
Expand data sources, add genre filtering, implement web scraping, and enhance the playlist experience with smarter algorithms.

## Success Criteria
- Multiple data sources integrated (3+ APIs/scrapers)
- Genre-based filtering working smoothly
- Web scraping for local venues operational
- Improved playlist algorithms with user preferences
- Daily automated data updates running

## Week 3: Data Expansion & Genre System

### Day 15-16: Additional API Integrations
**Goal**: Diversify show data sources for better coverage

#### Tasks
- [ ] Integrate Songkick API
  - [ ] Create API client
  - [ ] Map data to standard schema
  - [ ] Handle rate limiting
- [ ] Add Eventbrite API (free tier)
  - [ ] OAuth setup if required
  - [ ] Event filtering for music only
- [ ] Implement TicketWeb API
- [ ] Create unified data normalizer
- [ ] Build deduplication algorithm
  - [ ] Match by artist + venue + date
  - [ ] Confidence scoring for matches
- [ ] Set up source priority system

#### Deliverables
- 3+ data sources active
- Deduplication preventing duplicate shows
- More comprehensive show coverage

### Day 17-18: Genre System Implementation
**Goal**: Enable filtering by music genres

#### Tasks
- [ ] Create genre database schema
- [ ] Build genre extraction service
  - [ ] Parse from API responses
  - [ ] Last.fm API integration for artist genres
  - [ ] MusicBrainz API as fallback
- [ ] Update UI with genre filters
  - [ ] Multi-select genre dropdown
  - [ ] Genre tags on show cards
  - [ ] Popular genres quick filters
- [ ] Implement genre-based playlist generation
- [ ] Add genre preferences to localStorage
- [ ] Create genre mapping/normalization system

#### Deliverables
- Shows tagged with genres
- Filtering by genre functional
- Genre-based playlists working

### Day 19-20: Web Scraping Foundation
**Goal**: Set up scraping infrastructure for local venues

#### Tasks
- [ ] Set up Puppeteer/Playwright
- [ ] Create scraper base class
- [ ] Implement venue scrapers:
  - [ ] Popular local venue chains
  - [ ] Facebook Events (public)
  - [ ] Eventbrite listings
- [ ] Build scraping queue with Bull
- [ ] Add user agent rotation
- [ ] Implement retry logic with exponential backoff
- [ ] Create scraper monitoring dashboard

#### Deliverables
- Scraping infrastructure operational
- 3+ venue scrapers working
- Queue system managing scraping tasks

### Day 21: Data Quality & Enrichment
**Goal**: Improve data accuracy and completeness

#### Tasks
- [ ] Build data validation pipeline
- [ ] Implement address standardization
- [ ] Add venue capacity information
- [ ] Create artist popularity scoring
- [ ] Build genre confidence scoring
- [ ] Implement data quality metrics
- [ ] Add manual data correction interface

#### Deliverables
- Higher quality, validated data
- Enriched show information
- Data quality dashboard

## Week 4: Advanced Features & Optimization

### Day 22-23: Smart Playlist Algorithms
**Goal**: Create intelligent playlist generation

#### Tasks
- [ ] Implement popularity-weighted mode
  - [ ] Factor in venue size
  - [ ] YouTube view counts
  - [ ] Ticket sales (if available)
- [ ] Build discovery mode algorithm
  - [ ] Prioritize lesser-known artists
  - [ ] Mix genres intelligently
  - [ ] Time-based diversity
- [ ] Create "Similar Artists" feature
  - [ ] Use genre matching
  - [ ] Collaborative filtering
- [ ] Add playlist statistics
  - [ ] Diversity score
  - [ ] Discovery score
  - [ ] Genre distribution

#### Deliverables
- Smarter playlist generation
- Better music discovery
- Playlist insights for users

### Day 24-25: Daily Update System
**Goal**: Automate data collection and updates

#### Tasks
- [ ] Set up node-cron for scheduling
- [ ] Create daily update pipeline:
  - [ ] API fetching sequence
  - [ ] Scraping job queue
  - [ ] Data normalization
  - [ ] Deduplication
  - [ ] Genre enrichment
  - [ ] Cache refresh
- [ ] Implement incremental updates
- [ ] Add update status monitoring
- [ ] Create admin dashboard for updates
- [ ] Set up email alerts for failures
- [ ] Build rollback mechanism

#### Deliverables
- Automated daily updates at 12 AM
- Monitoring dashboard
- Reliable data freshness

### Day 26-27: Performance Optimization
**Goal**: Improve speed and efficiency

#### Tasks
- [ ] Implement Redis caching layer
  - [ ] Cache show queries
  - [ ] Cache playlist generation
  - [ ] Cache geocoding results
- [ ] Optimize database queries
  - [ ] Add missing indexes
  - [ ] Optimize join queries
  - [ ] Implement query result caching
- [ ] Add CDN for static assets
- [ ] Implement image optimization
- [ ] Enable gzip compression
- [ ] Add service worker for offline support
- [ ] Implement virtual scrolling for long lists

#### Deliverables
- Page load under 2 seconds
- Smooth scrolling with 1000+ shows
- Reduced API calls via caching

### Day 28: Testing & Bug Fixes
**Goal**: Ensure Phase 2 features are stable

#### Tasks
- [ ] Comprehensive testing of new features
- [ ] Fix critical bugs from Phase 1
- [ ] Load testing with multiple users
- [ ] Cross-browser testing
- [ ] Mobile device testing
- [ ] Update documentation
- [ ] Performance profiling

#### Deliverables
- Stable Phase 2 release
- All features working reliably
- Documentation updated

## Technical Implementation Details

### Enhanced Data Schema

```sql
-- New tables for Phase 2
CREATE TABLE genres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL UNIQUE,
    parent_genre_id UUID REFERENCES genres(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE artist_genres (
    artist_id UUID REFERENCES artists(id),
    genre_id UUID REFERENCES genres(id),
    confidence DECIMAL(3,2) DEFAULT 1.0,
    source VARCHAR(50),
    PRIMARY KEY (artist_id, genre_id)
);

CREATE TABLE venue_details (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    venue_name VARCHAR(255) NOT NULL,
    capacity INTEGER,
    venue_type VARCHAR(50),
    website TEXT,
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE scraping_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source VARCHAR(100) NOT NULL,
    url TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    attempts INTEGER DEFAULT 0,
    last_error TEXT,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Additional indexes
CREATE INDEX idx_artist_genres ON artist_genres(artist_id, genre_id);
CREATE INDEX idx_genre_name ON genres(name);
CREATE INDEX idx_scraping_status ON scraping_jobs(status, created_at);
```

### Scraper Architecture

```javascript
// Base scraper class
class BaseScraper {
  constructor(source) {
    this.source = source;
    this.browser = null;
    this.retryLimit = 3;
  }
  
  async scrape(url) {
    let attempts = 0;
    while (attempts < this.retryLimit) {
      try {
        const data = await this.extractData(url);
        await this.saveToDatabase(data);
        return data;
      } catch (error) {
        attempts++;
        await this.delay(Math.pow(2, attempts) * 1000);
      }
    }
    throw new Error(`Failed after ${attempts} attempts`);
  }
  
  async extractData(url) {
    // Override in subclasses
  }
}

// Venue-specific scraper example
class VenueScraper extends BaseScraper {
  async extractData(url) {
    const page = await this.browser.newPage();
    await page.goto(url);
    
    const shows = await page.evaluate(() => {
      const showElements = document.querySelectorAll('.show-listing');
      return Array.from(showElements).map(el => ({
        artist: el.querySelector('.artist').textContent,
        date: el.querySelector('.date').textContent,
        ticketUrl: el.querySelector('.tickets').href
      }));
    });
    
    return this.normalizeData(shows);
  }
}
```

### Genre Service

```javascript
class GenreService {
  async enrichArtistGenres(artist) {
    // Try multiple sources
    const sources = [
      this.getLastFmGenres,
      this.getMusicBrainzGenres,
      this.getSpotifyGenres
    ];
    
    const genreResults = await Promise.allSettled(
      sources.map(source => source(artist))
    );
    
    // Merge and score genres
    const mergedGenres = this.mergeGenreResults(genreResults);
    
    // Store with confidence scores
    await this.saveArtistGenres(artist.id, mergedGenres);
    
    return mergedGenres;
  }
  
  mergeGenreResults(results) {
    const genreMap = new Map();
    
    results.forEach((result, index) => {
      if (result.status === 'fulfilled') {
        result.value.forEach(genre => {
          const current = genreMap.get(genre) || 0;
          genreMap.set(genre, current + (1 / (index + 1)));
        });
      }
    });
    
    // Convert to array with confidence scores
    return Array.from(genreMap.entries())
      .map(([genre, score]) => ({
        name: genre,
        confidence: Math.min(score / results.length, 1)
      }))
      .sort((a, b) => b.confidence - a.confidence);
  }
}
```

### Daily Update Pipeline

```javascript
// Cron job configuration
const schedule = require('node-cron');

schedule.schedule('0 0 * * *', async () => {
  console.log('Starting daily update pipeline...');
  
  try {
    // 1. Fetch from all APIs
    const apiResults = await Promise.allSettled([
      fetchBandsintown(),
      fetchSongkick(),
      fetchEventbrite(),
      fetchTicketWeb()
    ]);
    
    // 2. Process successful results
    const shows = apiResults
      .filter(r => r.status === 'fulfilled')
      .flatMap(r => r.value);
    
    // 3. Deduplicate
    const uniqueShows = await deduplicateShows(shows);
    
    // 4. Enrich with genres
    await enrichShowsWithGenres(uniqueShows);
    
    // 5. Store in database
    await bulkUpsertShows(uniqueShows);
    
    // 6. Trigger scraping jobs
    await queueScrapingJobs();
    
    // 7. Update cache
    await refreshAllCaches();
    
    // 8. Send success notification
    await notifySuccess({
      showsProcessed: uniqueShows.length,
      timestamp: new Date()
    });
    
  } catch (error) {
    await notifyError(error);
    // Attempt rollback if needed
    await rollbackIfNecessary();
  }
});
```

### Smart Playlist Algorithms

```javascript
class PlaylistGenerator {
  async generateDiscoveryPlaylist(params) {
    const shows = await this.getShows(params);
    
    // Score each artist
    const scoredArtists = shows.map(show => ({
      ...show,
      score: this.calculateDiscoveryScore(show)
    }));
    
    // Sort by discovery potential
    scoredArtists.sort((a, b) => b.score - a.score);
    
    // Get videos with diversity
    const playlist = [];
    const genresUsed = new Set();
    
    for (const artist of scoredArtists) {
      // Ensure genre diversity
      if (this.shouldInclude(artist, genresUsed)) {
        const videos = await this.getArtistVideos(artist);
        playlist.push(...videos.slice(0, 2));
        artist.genres.forEach(g => genresUsed.add(g));
      }
      
      if (playlist.length >= params.limit) break;
    }
    
    return this.shuffleIntelligently(playlist);
  }
  
  calculateDiscoveryScore(show) {
    let score = 0;
    
    // Lower popularity = higher discovery score
    score += (1 - show.popularity) * 40;
    
    // Smaller venue = more intimate
    if (show.venueCapacity < 500) score += 20;
    
    // Upcoming but not too soon
    const daysUntil = this.daysUntilShow(show.date);
    if (daysUntil > 7 && daysUntil < 30) score += 15;
    
    // Genre diversity bonus
    if (show.genres.some(g => this.isNicheGenre(g))) score += 25;
    
    return score;
  }
}
```

## Testing Strategy

### Integration Tests
```javascript
describe('Phase 2 Features', () => {
  test('Multiple API sources return deduplicated shows', async () => {
    const shows = await getShows({ city: 'Austin', radius: 10 });
    expect(shows).toHaveNoDuplicates();
    expect(shows[0].source).toBeDefined();
  });
  
  test('Genre filtering returns only matching shows', async () => {
    const shows = await getShows({ 
      city: 'Austin', 
      genres: ['indie', 'rock'] 
    });
    shows.forEach(show => {
      expect(show.genres).toContainAnyOf(['indie', 'rock']);
    });
  });
  
  test('Scraping jobs complete within timeout', async () => {
    const job = await queueScrapingJob(testVenueUrl);
    await waitForJob(job.id, 30000);
    expect(job.status).toBe('completed');
  });
});
```

## Performance Targets

### Phase 2 Metrics
- API response time: < 150ms (with caching)
- Playlist generation: < 2s for 100 shows
- Genre enrichment: < 500ms per artist
- Scraping success rate: > 85%
- Daily update completion: < 30 minutes
- Cache hit rate: > 70%

## Risk Mitigation

### New Risks in Phase 2

1. **Web Scraping Blocks**
   - Rotate user agents
   - Implement proxy rotation
   - Respect robots.txt
   - Add delays between requests

2. **Genre Data Quality**
   - Multiple source validation
   - Confidence scoring
   - Manual override capability
   - Community corrections

3. **API Rate Limits (Multiple Sources)**
   - Implement per-API rate limiting
   - Stagger API calls
   - Cache aggressively
   - Fallback to other sources

4. **Data Deduplication Errors**
   - Fuzzy matching for names
   - Multiple matching criteria
   - Manual review queue
   - Confidence thresholds

## Rollout Strategy

### Gradual Feature Release
1. **Week 3 Day 1**: Deploy additional APIs to production
2. **Week 3 Day 3**: Enable genre filtering (beta)
3. **Week 3 Day 5**: Activate web scraping (limited)
4. **Week 4 Day 1**: Launch smart playlists
5. **Week 4 Day 3**: Enable daily updates
6. **Week 4 Day 5**: Full Phase 2 release

## Success Metrics

### Week 3 Goals
- [ ] 50% more shows discovered vs Phase 1
- [ ] 80% of shows have genre tags
- [ ] 3+ scrapers running successfully
- [ ] Genre filtering used by 60% of users

### Week 4 Goals
- [ ] Discovery playlist engagement 2x random
- [ ] Daily updates completing in < 30 min
- [ ] Page load improved by 30%
- [ ] 90% cache hit rate achieved

## Documentation Updates

### New Documentation Needed
- Genre taxonomy and mapping
- Scraper configuration guide
- API source priority logic
- Playlist algorithm explanations
- Cache invalidation strategy
- Daily update monitoring guide