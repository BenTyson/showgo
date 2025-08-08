# ShowGo - AI Assistant Context

## Project Overview
ShowGo is a web application that helps music lovers discover local live shows by aggregating upcoming concerts and creating a dynamic playlist of the performing artists' music. The app solves the problem of discovering new local artists by providing an easy way to sample their music before attending shows.

## Core Functionality
1. **Location-based show discovery**: User selects city and radius (5-50 miles)
2. **Show aggregation**: Daily updates from free APIs and web scraping
3. **Dynamic playlist generation**: YouTube videos with multiple sorting options
4. **Genre filtering**: Tag-based filtering for personalized discovery

## Technical Stack
- **Frontend**: React/Next.js with Tailwind CSS
- **Backend**: Node.js with Express
- **Database**: PostgreSQL for show data, Redis for caching
- **APIs**: YouTube Data API (with iframe fallback), Google Maps API
- **Web Scraping**: Puppeteer/Playwright for dynamic content
- **Deployment**: Vercel/Railway

## Color Palette
- **Primary Black**: #0A0A0A (backgrounds)
- **Bronze/Copper**: #B87333 (primary actions, highlights)
- **Cream**: #F5E6D3 (text on dark backgrounds)
- **Dark Brown**: #2C1810 (secondary backgrounds)
- **Muted Bronze**: #8B7355 (borders, secondary elements)

## Development Priorities - RAPID BUILD
1. **MVP First**: Core functionality over polish
2. **No User Accounts**: Anonymous usage initially
3. **Free APIs Only**: Bandsintown, Songkick, YouTube
4. **Daily Updates**: Cron job for data refresh
5. **Web Only**: Responsive design, no native apps

## Critical Features for MVP
- City/radius selection interface
- Show listing with venue, artist, date
- YouTube playlist with dual integration (API + iframe)
- Playlist customization:
  - Chronological (by show date)
  - Randomized mix
  - Popularity weighted
  - User-defined mix
- Genre/tag filtering
- Basic show details view

## Data Sources (Free Tier)
### Primary APIs
- **Bandsintown API**: Free tier for show data
- **Songkick API**: Free tier for concert listings
- **YouTube Data API**: Free quota + iframe player fallback

### Web Scraping Targets
- Local venue websites
- Facebook Events (public data)
- Eventbrite listings
- DoStuff/local event sites

## Testing Requirements (Minimal for Rapid Build)
- Critical path testing only
- Manual testing for MVP
- Basic error handling
- Browser testing: Chrome, Safari, Firefox

## Commands
```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run test suite
npm run lint         # Lint code
npm run typecheck    # Type checking

# Database
npm run db:migrate   # Run migrations
npm run db:seed      # Seed database
npm run db:reset     # Reset database

# Data Updates
npm run scrape:daily # Run daily scraping job
npm run cache:clear  # Clear Redis cache
```

## File Structure
```
showgo/
├── src/
│   ├── app/          # Next.js app directory
│   │   ├── page.tsx  # Home with city selection
│   │   ├── shows/    # Show listings
│   │   └── api/      # API routes
│   ├── components/   
│   │   ├── player/   # YouTube player components
│   │   ├── shows/    # Show list components
│   │   └── filters/  # Genre/date filters
│   ├── lib/          
│   │   ├── db/       # Database utilities
│   │   ├── youtube/  # YouTube integration
│   │   └── scrapers/ # Scraping logic
│   ├── services/     
│   │   ├── shows/    # Show data services
│   │   ├── playlist/ # Playlist generation
│   │   └── location/ # Geocoding services
│   └── styles/       # Global styles
├── public/           # Static assets
├── scripts/          # Cron jobs, scrapers
└── docs/             # Documentation
```

## Rapid Build Guidelines

### Phase 1 Focus (Week 1-2)
- Basic UI with city selection
- Bandsintown API integration
- YouTube iframe player
- Simple show listing

### Phase 2 Focus (Week 3-4)
- Additional API sources
- Playlist customization
- Genre filtering
- Performance optimization

### Phase 3 Focus (Week 5-6)
- Web scraping implementation
- Advanced filtering
- UI polish
- Production deployment

## Data Schema
```typescript
interface Show {
  id: string;
  artist: string;
  venue: string;
  city: string;
  date: Date;
  genres: string[];
  ticketUrl?: string;
  coordinates: { lat: number; lng: number };
  source: string;
}

interface PlaylistItem {
  showId: string;
  artist: string;
  youtubeId: string;
  duration: number;
  title: string;
}
```

## Performance Targets (Adjusted for Rapid Build)
- Initial page load: < 3 seconds
- Playlist generation: < 5 seconds
- Show data update: Daily batch process
- Acceptable downtime: < 1 hour/day for updates

## Daily Update Process
1. **12:00 AM UTC**: Trigger cron job
2. **Fetch from APIs**: Bandsintown, Songkick
3. **Run scrapers**: If API limits reached
4. **Deduplicate**: Merge similar shows
5. **Update genres**: Extract from artist data
6. **Cache refresh**: Clear old data
7. **Error logging**: Track failed sources

## YouTube Integration Strategy
```javascript
// Dual approach for quota management
if (dailyQuotaAvailable) {
  useYouTubeAPI();
} else {
  useIframePlayer();
}
```

## Genre Extraction
- Parse from API responses
- Scrape from artist pages
- Use music database APIs (Last.fm, MusicBrainz)
- Manual genre mapping for popular venues

## Playlist Customization Options
1. **Chronological**: Shows happening soonest
2. **Random Shuffle**: Equal weight all artists
3. **Popularity**: Weight by venue size/ticket sales
4. **Genre Mix**: User-selected genre preferences
5. **Discovery Mode**: Prioritize lesser-known artists

## No-Auth User Preferences
- Store in localStorage
- City/radius preference
- Genre preferences
- Playlist settings
- Recently viewed shows

## Error Handling
- Graceful API failures (use cached data)
- Missing YouTube videos (skip to next)
- Invalid location (default to major city)
- Rate limiting (implement backoff)

## Monitoring (Minimal)
- Basic error logging
- API quota tracking
- Daily scrape success rate
- Page load metrics (Google Analytics)