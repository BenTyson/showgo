# ShowGo Technical Architecture

## System Overview

```mermaid
graph TB
    Client[React/Next.js Frontend]
    API[Express API Server]
    DB[(PostgreSQL)]
    Cache[(Redis)]
    YT[YouTube API/iframe]
    Shows[Show APIs]
    Scraper[Web Scrapers]
    
    Client --> API
    API --> DB
    API --> Cache
    API --> YT
    API --> Shows
    Scraper --> DB
    Shows --> DB
```

## Technology Stack

### Frontend
- **Framework**: Next.js 14 (App Router)
- **UI Library**: React 18
- **Styling**: Tailwind CSS 3.4
- **State Management**: Zustand (lightweight)
- **HTTP Client**: Axios
- **Player**: YouTube iframe API
- **Maps**: Google Maps JavaScript API
- **Icons**: Lucide React

### Backend
- **Runtime**: Node.js 20 LTS
- **Framework**: Express 4
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **ORM**: Prisma 5
- **Task Queue**: Bull (Redis-based)
- **Web Scraping**: Puppeteer
- **Cron Jobs**: node-cron

### Infrastructure
- **Hosting**: Vercel (Frontend) + Railway (Backend)
- **Database**: Railway PostgreSQL
- **Cache**: Railway Redis
- **CDN**: Vercel Edge Network
- **Monitoring**: Vercel Analytics

## Database Schema

```sql
-- Core tables
CREATE TABLE shows (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    artist VARCHAR(255) NOT NULL,
    venue VARCHAR(255) NOT NULL,
    venue_address TEXT,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(50),
    country VARCHAR(50) DEFAULT 'USA',
    date TIMESTAMP NOT NULL,
    ticket_url TEXT,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    source VARCHAR(50) NOT NULL,
    source_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(source, source_id)
);

CREATE TABLE artists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL UNIQUE,
    genres TEXT[], -- PostgreSQL array
    youtube_channel_id VARCHAR(255),
    spotify_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE show_artists (
    show_id UUID REFERENCES shows(id) ON DELETE CASCADE,
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    is_headliner BOOLEAN DEFAULT false,
    PRIMARY KEY (show_id, artist_id)
);

CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    youtube_id VARCHAR(50) NOT NULL UNIQUE,
    title VARCHAR(500),
    duration INTEGER, -- in seconds
    view_count BIGINT,
    published_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_shows_date ON shows(date);
CREATE INDEX idx_shows_city ON shows(city);
CREATE INDEX idx_shows_location ON shows(latitude, longitude);
CREATE INDEX idx_artists_genres ON artists USING GIN(genres);
```

## API Design

### RESTful Endpoints

```typescript
// Show endpoints
GET /api/shows
  Query params:
    - city: string
    - radius: number (miles)
    - startDate: ISO date
    - endDate: ISO date
    - genres: comma-separated
    - limit: number
    - offset: number

GET /api/shows/:id
  Returns detailed show info with artists

// Playlist endpoints
GET /api/playlist/generate
  Query params:
    - city: string
    - radius: number
    - genres: comma-separated
    - mode: 'chronological' | 'random' | 'popularity' | 'discovery'
    - limit: number

// Location endpoints
GET /api/locations/search
  Query params:
    - q: string (city name)

GET /api/locations/geocode
  Query params:
    - address: string
```

## Data Flow

### 1. Daily Data Update Pipeline

```javascript
// Runs at 12:00 AM UTC
async function dailyUpdatePipeline() {
  // 1. Fetch from APIs
  const bandsintownShows = await fetchBandsintown();
  const songkickShows = await fetchSongkick();
  
  // 2. Normalize data
  const normalizedShows = normalizeShows([
    ...bandsintownShows,
    ...songkickShows
  ]);
  
  // 3. Deduplicate
  const uniqueShows = deduplicateShows(normalizedShows);
  
  // 4. Enrich with genres
  await enrichWithGenres(uniqueShows);
  
  // 5. Store in database
  await bulkUpsertShows(uniqueShows);
  
  // 6. Update cache
  await refreshCache();
  
  // 7. Fetch YouTube videos
  await updateArtistVideos();
}
```

### 2. Playlist Generation

```javascript
async function generatePlaylist(params) {
  // 1. Get shows within radius
  const shows = await getShowsInRadius(
    params.city,
    params.radius,
    params.dateRange
  );
  
  // 2. Filter by genres if specified
  const filteredShows = params.genres 
    ? filterByGenres(shows, params.genres)
    : shows;
  
  // 3. Get artists from shows
  const artists = extractUniqueArtists(filteredShows);
  
  // 4. Fetch videos for artists
  const videos = await getVideosForArtists(artists);
  
  // 5. Apply playlist mode
  const playlist = applyPlaylistMode(
    videos,
    filteredShows,
    params.mode
  );
  
  // 6. Return playlist
  return playlist;
}
```

## Caching Strategy

### Redis Cache Layers

```javascript
// L1: API Response Cache (5 minutes)
cache.set(`api:shows:${queryHash}`, response, 300);

// L2: Processed Data Cache (1 hour)
cache.set(`shows:${city}:${radius}`, showData, 3600);

// L3: Artist Videos Cache (24 hours)
cache.set(`artist:videos:${artistId}`, videos, 86400);

// L4: Geocoding Cache (7 days)
cache.set(`geocode:${address}`, coordinates, 604800);
```

## YouTube Integration

### Dual Strategy Implementation

```javascript
class YouTubeService {
  async getVideos(artist, limit = 5) {
    // Check daily quota
    const quotaRemaining = await this.checkQuota();
    
    if (quotaRemaining > SAFE_THRESHOLD) {
      // Use API for better results
      return this.getVideosViaAPI(artist, limit);
    } else {
      // Fallback to search + iframe
      return this.getVideosViaSearch(artist, limit);
    }
  }
  
  async getVideosViaAPI(artist, limit) {
    const response = await youtube.search.list({
      q: `${artist} music live performance`,
      type: 'video',
      videoCategoryId: '10', // Music
      maxResults: limit,
      order: 'relevance'
    });
    
    return this.normalizeAPIResponse(response);
  }
  
  async getVideosViaSearch(artist, limit) {
    // Construct search URL
    const searchUrl = `https://www.youtube.com/results?search_query=${encodeURIComponent(artist + ' music')}`;
    
    // Return iframe-ready data
    return {
      searchUrl,
      embedUrl: `https://www.youtube.com/embed?listType=search&list=${encodeURIComponent(artist)}`
    };
  }
}
```

## Web Scraping Architecture

### Scraper Service

```javascript
class ScraperService {
  constructor() {
    this.browser = null;
    this.queue = new Bull('scraping-queue');
  }
  
  async initialize() {
    this.browser = await puppeteer.launch({
      headless: 'new',
      args: ['--no-sandbox', '--disable-setuid-sandbox']
    });
  }
  
  async scrapeVenue(venueUrl) {
    const page = await this.browser.newPage();
    
    try {
      // Set user agent
      await page.setUserAgent(this.getRandomUserAgent());
      
      // Navigate with timeout
      await page.goto(venueUrl, { 
        waitUntil: 'networkidle2',
        timeout: 30000 
      });
      
      // Extract show data
      const shows = await page.evaluate(() => {
        // Custom extraction logic per venue
        return extractShows();
      });
      
      return shows;
    } finally {
      await page.close();
    }
  }
}
```

## Security Considerations

### API Security
- Rate limiting with express-rate-limit
- API key rotation for external services
- Input validation with Joi
- SQL injection prevention via Prisma ORM
- XSS protection with DOMPurify

### Environment Variables
```env
# Database
DATABASE_URL=postgresql://user:pass@host:5432/showgo
REDIS_URL=redis://user:pass@host:6379

# APIs
YOUTUBE_API_KEY=xxx
BANDSINTOWN_APP_ID=xxx
SONGKICK_API_KEY=xxx
GOOGLE_MAPS_API_KEY=xxx

# Security
SESSION_SECRET=xxx
CORS_ORIGIN=https://showgo.app

# Monitoring
SENTRY_DSN=xxx
```

## Performance Optimizations

### Frontend
- Next.js automatic code splitting
- Image optimization with next/image
- Lazy loading for video players
- Virtual scrolling for long lists
- Service worker for offline support

### Backend
- Database connection pooling
- Query optimization with proper indexes
- Batch processing for bulk operations
- Async/await for non-blocking I/O
- Gzip compression

### Caching
- CDN for static assets
- Redis for API responses
- Browser caching headers
- Incremental Static Regeneration (ISR)

## Monitoring & Logging

### Application Monitoring
```javascript
// Error tracking
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1
});

// Performance monitoring
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    logger.info({
      method: req.method,
      url: req.url,
      status: res.statusCode,
      duration
    });
  });
  next();
});
```

## Deployment Pipeline

### CI/CD with GitHub Actions

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run build
      - run: npm run test
      - uses: vercel/action@v3
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
```

## Scaling Considerations

### Horizontal Scaling
- Stateless API servers
- Read replicas for PostgreSQL
- Redis cluster for caching
- Load balancer for traffic distribution

### Vertical Scaling
- Optimize database queries
- Increase cache TTL
- Batch API requests
- Implement request queuing

## Disaster Recovery

### Backup Strategy
- Daily PostgreSQL backups
- Redis persistence (AOF)
- Code repository backups
- Environment variable backups

### Failover Plan
- Health checks every 30 seconds
- Automatic restart on failure
- Fallback to cached data
- Graceful degradation of features