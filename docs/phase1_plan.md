# Phase 1: MVP Development Plan (Weeks 1-2)

## Goal
Build a functional MVP that allows users to discover local shows and listen to music from upcoming artists.

## Success Criteria
- Users can select their city and radius
- Display upcoming shows from at least one data source
- Play YouTube videos of performing artists
- Basic but polished UI with the defined color scheme

## Week 1: Core Infrastructure & Basic UI

### Day 1-2: Project Setup & Database
**Goal**: Establish project foundation and data layer

#### Tasks
- [ ] Initialize Next.js project with TypeScript
- [ ] Set up Tailwind CSS with custom color palette
- [ ] Configure PostgreSQL database (local/Railway)
- [ ] Set up Prisma ORM with initial schema
- [ ] Create database migrations for shows, artists, videos tables
- [ ] Set up environment variables structure
- [ ] Initialize Git repository with .gitignore

#### Deliverables
- Working Next.js development environment
- Database running with correct schema
- Basic project structure established

### Day 3-4: Location Selection & API Integration
**Goal**: Implement location features and first API integration

#### Tasks
- [ ] Create location selection UI component
- [ ] Implement city search/autocomplete
- [ ] Add radius selector (5-50 miles dropdown)
- [ ] Integrate Google Maps Geocoding API
- [ ] Set up Bandsintown API client
- [ ] Create API route for fetching shows
- [ ] Store user preferences in localStorage

#### Deliverables
- Working location selector
- First shows appearing from Bandsintown API
- Basic data flow established

### Day 5-6: Show Listing UI
**Goal**: Display shows in a clean, organized interface

#### Tasks
- [ ] Design and build show card component
- [ ] Create show listing page with grid/list view
- [ ] Implement date filtering (today, this week, this month)
- [ ] Add loading states and skeletons
- [ ] Create show detail modal/page
- [ ] Implement basic error handling
- [ ] Add distance calculation from selected location

#### Deliverables
- Polished show listing interface
- Responsive design for mobile/desktop
- Shows sorted by date with clear information

### Day 7: Testing & Refinement
**Goal**: Ensure Week 1 features work smoothly

#### Tasks
- [ ] Manual testing of all features
- [ ] Fix critical bugs
- [ ] Optimize database queries
- [ ] Add basic logging
- [ ] Improve loading performance
- [ ] Deploy to staging environment

## Week 2: YouTube Integration & Polish

### Day 8-9: YouTube Player Implementation
**Goal**: Create the core music discovery feature

#### Tasks
- [ ] Set up YouTube Data API client
- [ ] Implement video search for artists
- [ ] Create YouTube player component
- [ ] Build playlist queue system
- [ ] Add player controls (play, pause, skip)
- [ ] Implement iframe fallback for quota limits
- [ ] Cache video data in database

#### Deliverables
- Working YouTube player
- Videos loading for show artists
- Smooth playback experience

### Day 10-11: Playlist Generation & Modes
**Goal**: Make playlists dynamic and customizable

#### Tasks
- [ ] Create playlist generation service
- [ ] Implement playlist modes:
  - [ ] Chronological (by show date)
  - [ ] Random shuffle
  - [ ] Discovery (mix of all)
- [ ] Add playlist controls UI
- [ ] Build continuous playback
- [ ] Add "Now Playing" indicator
- [ ] Create shareable playlist URLs

#### Deliverables
- Dynamic playlist generation
- Multiple playlist modes working
- Smooth user experience

### Day 12-13: UI Polish & Performance
**Goal**: Refine the user experience

#### Tasks
- [ ] Apply final color scheme consistently
- [ ] Add animations and transitions
- [ ] Implement dark mode (using color palette)
- [ ] Optimize images and assets
- [ ] Add meta tags for SEO
- [ ] Create error boundaries
- [ ] Implement retry logic for failed API calls

#### Deliverables
- Polished, professional-looking UI
- Smooth animations and transitions
- Better error handling

### Day 14: Production Deployment
**Goal**: Launch MVP to production

#### Tasks
- [ ] Set up production database
- [ ] Configure production environment variables
- [ ] Deploy frontend to Vercel
- [ ] Deploy backend to Railway
- [ ] Set up domain and SSL
- [ ] Configure CORS and security headers
- [ ] Test all features in production
- [ ] Set up basic monitoring

#### Deliverables
- Live, working application
- Accessible via production URL
- Basic monitoring in place

## Technical Implementation Details

### Component Structure
```
components/
├── layout/
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── Layout.tsx
├── location/
│   ├── CitySearch.tsx
│   ├── RadiusSelector.tsx
│   └── LocationWidget.tsx
├── shows/
│   ├── ShowCard.tsx
│   ├── ShowList.tsx
│   ├── ShowFilters.tsx
│   └── ShowDetail.tsx
└── player/
    ├── YouTubePlayer.tsx
    ├── Playlist.tsx
    ├── PlayerControls.tsx
    └── NowPlaying.tsx
```

### API Routes Structure
```
app/api/
├── shows/
│   ├── route.ts (GET shows)
│   └── [id]/route.ts (GET show details)
├── playlist/
│   └── generate/route.ts (GET playlist)
├── locations/
│   ├── search/route.ts (search cities)
│   └── geocode/route.ts (get coordinates)
└── videos/
    └── search/route.ts (search YouTube)
```

### State Management (Zustand)
```typescript
interface AppState {
  // Location
  selectedCity: string | null;
  selectedRadius: number;
  coordinates: { lat: number; lng: number } | null;
  
  // Shows
  shows: Show[];
  loading: boolean;
  filters: {
    dateRange: 'today' | 'week' | 'month';
    genres: string[];
  };
  
  // Player
  playlist: Video[];
  currentVideo: Video | null;
  playlistMode: 'chronological' | 'random' | 'discovery';
  isPlaying: boolean;
}
```

### Sample API Responses

#### GET /api/shows
```json
{
  "shows": [
    {
      "id": "123",
      "artist": "Local Band",
      "venue": "The Fillmore",
      "city": "San Francisco",
      "date": "2024-02-15T20:00:00Z",
      "ticketUrl": "https://...",
      "distance": 5.2,
      "genres": ["indie", "rock"]
    }
  ],
  "total": 45,
  "hasMore": true
}
```

#### GET /api/playlist/generate
```json
{
  "playlist": [
    {
      "videoId": "abc123",
      "title": "Local Band - Live Performance",
      "artist": "Local Band",
      "duration": 240,
      "showDate": "2024-02-15",
      "thumbnail": "https://..."
    }
  ],
  "mode": "chronological",
  "total": 25
}
```

## Development Checklist

### Prerequisites
- [ ] Node.js 20+ installed
- [ ] PostgreSQL installed locally
- [ ] Redis installed (optional for Phase 1)
- [ ] Vercel account created
- [ ] Railway account created (or alternative)

### Environment Setup
```bash
# Clone and setup
git clone [repo]
cd showgo
npm install

# Database setup
npx prisma migrate dev
npx prisma generate
npm run db:seed

# Start development
npm run dev
```

### API Keys Needed
- [ ] Google Maps API key
- [ ] YouTube Data API key
- [ ] Bandsintown App ID

### Testing Checklist
- [ ] Location selection works
- [ ] Shows load for selected area
- [ ] Videos play correctly
- [ ] Playlist modes switch properly
- [ ] Mobile responsive design
- [ ] Error states handled
- [ ] Loading states smooth

## Risk Mitigation

### Potential Issues & Solutions

1. **YouTube API Quota Limits**
   - Solution: Implement iframe fallback
   - Cache videos aggressively
   - Limit searches per user

2. **Bandsintown API Downtime**
   - Solution: Cache show data for 24 hours
   - Add error state with cached data
   - Prepare to add backup sources

3. **Poor Mobile Performance**
   - Solution: Lazy load images
   - Virtualize long lists
   - Minimize JavaScript bundle

4. **Location Detection Issues**
   - Solution: Manual city selection fallback
   - Popular cities quick-select
   - IP-based location as backup

## Success Metrics

### Week 1 Goals
- [ ] 100% of location selections return shows
- [ ] Page load under 3 seconds
- [ ] Zero critical errors in console
- [ ] Mobile responsive at 375px width

### Week 2 Goals
- [ ] Videos play for 90% of artists
- [ ] Playlist generation under 2 seconds
- [ ] Continuous playback without interruption
- [ ] Successfully deployed to production

## Next Steps (Phase 2 Preview)
- Add Songkick API integration
- Implement genre filtering
- Add web scraping for venues
- Create saved shows feature
- Improve playlist algorithm
- Add social sharing features