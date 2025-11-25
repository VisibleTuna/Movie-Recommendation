# Movie Recommendation App - Design Guidelines

## Design Approach

**Reference-Based Design** drawing inspiration from Netflix's browsing patterns, Letterboxd's aesthetic elegance, and Apple TV+'s clean minimalism. This entertainment-focused application prioritizes visual appeal and emotional engagement through rich imagery and smooth, intuitive interactions.

---

## Typography System

**Primary Font**: Inter or DM Sans (Google Fonts)
- Headings: 700 weight for movie titles, 600 for section headers
- Body: 400-500 weight for descriptions and metadata
- Small Text: 400 weight for tags, runtime, year

**Scale**:
- Hero Title: text-5xl to text-6xl
- Movie Card Titles: text-lg font-semibold
- Section Headers: text-2xl to text-3xl font-bold
- Body Text: text-base
- Metadata: text-sm

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24
- Container padding: px-4 md:px-8 lg:px-12
- Section spacing: py-12 md:py-20
- Card gaps: gap-4 md:gap-6
- Component internal spacing: p-4, p-6

**Grid System**:
- Movie cards: grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5
- Featured sections: grid-cols-1 lg:grid-cols-2
- Max container width: max-w-7xl mx-auto

---

## Core Components

### Navigation Bar
- Fixed header with transparent-to-solid scroll transition
- Logo left, search center, user profile right
- Height: h-16 md:h-20
- Search bar: Prominent, always visible on desktop, icon on mobile
- Blur backdrop effect when scrolling

### Hero Section
- Full-width featured movie showcase (h-[70vh] md:h-[80vh])
- Large movie poster/backdrop as background with gradient overlay
- Featured movie details overlaid (title, genre tags, runtime, year, description)
- Primary CTA: "Add to Watchlist" with blur background (backdrop-blur-md bg-white/20)
- Secondary CTA: "More Info"

### Movie Cards
- Aspect ratio 2:3 for poster images
- Hover effect: scale-105 transform with smooth transition
- Overlay on hover showing: Quick add button, rating, runtime
- Card shadow: shadow-lg on hover
- Title below image: text-base font-semibold, truncate after 2 lines
- Metadata row: Genre chips, year (text-sm)

### Genre Filter Bar
- Horizontal scrollable pill navigation
- Active state: filled background, inactive: outline style
- Sticky below main header: sticky top-16
- Pills: px-4 py-2 rounded-full

### Watchlist Section
- Grid layout matching browse view
- Empty state: Centered illustration with CTA
- Remove button overlay on card hover
- Section header with count: "My Watchlist (24)"

### Recommendation Engine Display
- "Recommended for You" section
- Horizontal scrolling carousel on mobile, grid on desktop
- Reason tags: "Because you liked [Genre]"
- Swipeable cards on mobile

### Dashboard/Stats Visualization
- Data cards in grid: grid-cols-1 md:grid-cols-3
- Stat cards: Rounded corners (rounded-xl), padding p-6
- Chart.js integration: Donut chart for genre distribution, bar chart for monthly viewing
- Stats: Total watched, favorite genre, total hours
- Cards with subtle gradient backgrounds

### Authentication Pages
- Centered forms: max-w-md mx-auto
- Card-based layout with shadow-xl
- Social login buttons above divider
- Form inputs: p-3 rounded-lg border
- Submit button: Full width, prominent

### Search Results
- Instant search with debouncing
- Results in same grid pattern as browse
- "No results" state with search suggestions
- Search filters: Year range slider, genre checkboxes, length range

### Movie Detail Modal/Page
- Large backdrop image header with gradient
- Two-column layout: Left (poster, add to watchlist), Right (details)
- Metadata chips: Genre tags, runtime badge, year badge
- Description: max-w-2xl for readability
- Similar movies section at bottom

---

## Images

**Hero Section**: 
- Ultra-wide movie backdrop images (16:9 ratio minimum)
- Dark gradient overlay from bottom (opacity 70-90%) for text readability
- High-resolution, cinematic shots

**Movie Cards**:
- Poster images (2:3 aspect ratio)
- Use movie poster URLs or placeholder images from TMDb style
- Consistent sizing across all cards

**Empty States**:
- Illustration for empty watchlist (minimalist, single-tone)
- Search with no results: Simple icon illustration

**Dashboard**:
- No images needed, focus on charts and data visualization

---

## Interaction Patterns

- Smooth page transitions (no animation overload)
- Card hover states: Subtle lift with shadow
- Loading states: Skeleton screens matching card layout
- Toast notifications: Top-right corner for add/remove actions
- Infinite scroll or pagination for browse section
- Modal transitions: Fade in with backdrop blur

---

## Responsive Breakpoints

- Mobile: Single column, stacked navigation
- Tablet (md): 3-column grid, condensed filters
- Desktop (lg): 4-5 column grid, full features
- Mobile hero: Reduce height to h-[60vh], smaller text

---

## Accessibility

- Focus states on all interactive elements
- Keyboard navigation for carousels
- Alt text for all movie images
- ARIA labels for icon buttons
- Color contrast meeting WCAG AA standards
- Form validation with clear error messages

---

This design creates a premium, image-forward experience that makes movie discovery delightful while maintaining usability and meeting all technical requirements.