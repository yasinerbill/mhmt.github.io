# Design Guidelines: Turkish Streaming Platform

## Design Approach

**Selected Approach:** Reference-Based (Streaming Platform Category)

**Primary References:** Netflix, Disney+, Spotify (video interface), YouTube

**Justification:** This is an entertainment-focused streaming platform where visual appeal, content discovery, and seamless playback experience are critical. The industry has established strong patterns that users expect and trust.

**Core Principles:**
- Content-first: Video thumbnails and live streams are the hero
- Dark-optimized: Reduce eye strain during extended viewing
- Thumb-friendly: Mobile navigation within easy reach
- Instant playback: Minimize friction between browsing and watching

## Color Palette

**Dark Theme (Primary):**
- Background Base: 220 15% 8% (deep charcoal)
- Surface: 220 12% 12% (elevated dark surface)
- Surface Elevated: 220 10% 16% (cards, modals)
- Border Subtle: 220 10% 22% (dividers)

**Brand Colors:**
- Primary: 10 80% 55% (vibrant red-orange, inspired by streaming platforms)
- Primary Hover: 10 80% 48%
- Accent: 200 95% 50% (electric blue for live indicators)

**Semantic Colors:**
- Live Indicator: 145 65% 45% (green)
- Text Primary: 220 10% 95% (nearly white)
- Text Secondary: 220 8% 70% (muted gray)
- Text Tertiary: 220 5% 50% (subtle gray)

## Typography

**Font Families:**
- Primary: 'Inter' (Google Fonts) - Clean, modern sans-serif for UI
- Display: 'Poppins' (Google Fonts) - Bold headings and category titles

**Type Scale:**
- Hero Title: Poppins 700, 2rem (mobile) / 2.5rem (desktop)
- Section Header: Poppins 600, 1.5rem
- Category Title: Poppins 600, 1.125rem
- Card Title: Inter 600, 0.9375rem
- Body: Inter 400, 0.875rem
- Caption: Inter 400, 0.75rem
- Bottom Nav: Inter 500, 0.6875rem

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16
- Micro spacing: p-2, gap-2 (8px)
- Standard: p-4, gap-4 (16px)
- Section padding: py-8, px-4 (mobile) / py-12, px-6 (desktop)
- Large gaps: gap-6, gap-8 for content grids

**Container System:**
- Mobile: Full width with px-4 gutters
- Horizontal scroll containers: No horizontal padding, edge-to-edge
- Bottom navigation: Fixed height h-16 with safe-area insets

**Grid Patterns:**
- Category content: Horizontal scroll (mobile), 2-4 column grid (tablet/desktop)
- Thumbnail aspect ratios: 16:9 for video content, 2:3 for posters

## Component Library

### Bottom Navigation Bar
- Fixed position at bottom (z-50)
- 5 category icons with labels
- Active state: Primary color + slightly larger icon
- Inactive: Text tertiary color
- Background: Surface with backdrop-blur-md
- Icons: Heroicons (outline for inactive, solid for active)
- Height: h-16 with py-2

### Video Player
- Full-width, 16:9 aspect ratio container
- Custom controls overlay (bottom gradient)
- Controls: Play/pause, progress bar, volume, fullscreen, live badge
- Background: Black during playback
- Loading state: Animated spinner on surface

### Content Cards (Channel/Stream Cards)
- Rounded corners: rounded-lg
- Thumbnail with 16:9 ratio
- Live badge (top-right): Red dot + "CANLI" text
- Title below thumbnail: 2 lines max, ellipsis
- Hover state (desktop): Scale 1.03, shadow elevation
- Background: Surface elevated

### Category Sections
- Section header with title + "Tümünü Gör" link
- Horizontal scroll on mobile (snap-x snap-mandatory)
- Grid on desktop (grid-cols-2 md:grid-cols-3 lg:grid-cols-4)
- Gap: gap-4

### Homepage Hero (Anasayfa)
- Featured content carousel: Auto-rotating every 6s
- Full-width, height: 60vh on mobile, 70vh on desktop
- Gradient overlay from transparent to background
- Content: Title, description, "İzle" CTA button
- Dots indicator for carousel position

### Loading States
- Skeleton screens matching content card dimensions
- Pulse animation on skeletons
- Shimmer effect for thumbnails loading

## Interaction & Animation

**Transitions:**
- Page transitions: Fade + slight slide (150ms ease-out)
- Category switching: Cross-fade between content (200ms)
- Card interactions: Transform scale on hover (200ms ease-out)
- Bottom nav active state: Smooth color transition (150ms)

**Scroll Behavior:**
- Horizontal scrollers: Smooth scroll with snap points
- Lazy load content as user scrolls
- Scroll-to-top button appears after 2 screen heights

## Images

**Hero Section:** Yes - Featured content banners
- Location: Top of Anasayfa (Homepage)
- Type: Wide format promotional images (1920x800)
- Treatment: Dark gradient overlay (bottom 50%)
- Content: Featured live stream, new content, or promotional banner

**Thumbnail Images:**
- Channel logos: Square 1:1 (256x256)
- Video thumbnails: 16:9 (640x360)
- Movie/series posters: 2:3 aspect (400x600)
- Placeholder: Subtle gradient on surface color with icon

**Image Strategy:**
- Use CDN-hosted images with lazy loading
- Blur-up technique for progressive loading
- WebP format with fallbacks

## Mobile-Specific Considerations

**Touch Targets:**
- Minimum 44x44px for all interactive elements
- Bottom navigation icons: Larger active state (scale 1.1)

**Viewport:**
- Header: Sticky with logo (h-14)
- Content area: calc(100vh - 3.5rem - 4rem) accounting for header + bottom nav
- Safe areas: Respected for notched devices

**Performance:**
- Virtual scrolling for long content lists
- Thumbnail optimization (max 640px width)
- Prefetch next category content on navigation hover

---

**Visual Identity:** Netflix-inspired professionalism meets Turkish streaming market expectations. Dark, immersive, content-forward design with vibrant accent colors for live content and calls-to-action.