# BNB Betting Platform - Design Guidelines

## Design Approach
**Reference-Based: Binance Exchange Pattern**
Drawing from Binance's professional cryptocurrency exchange aesthetic, this design emphasizes high-contrast clarity, data-focused layouts, and financial credibility. The visual language combines sharp edges, precise data visualization, and clear hierarchies typical of professional trading platforms.

## Core Design Elements

### A. Color Palette

**Dark Mode Primary (Default)**
- Background Base: 14 6% 9% (deep charcoal)
- Surface Cards: 14 6% 12% (elevated cards)
- Surface Hover: 14 6% 15%
- Gold Primary: 45 96% 50% (#F0B90B - Binance gold)
- Gold Hover: 45 96% 45%
- Text Primary: 0 0% 98%
- Text Secondary: 0 0% 65%
- Success Green: 142 71% 45%
- Danger Red: 0 84% 60%
- Border: 0 0% 20%

**Light Mode** (for accessibility toggle)
- Background: 0 0% 98%
- Cards: 0 0% 100%
- Gold remains: 45 96% 50%
- Text: 0 0% 10%

### B. Typography
**Fonts:** Inter (primary), Manrope (headings) via Google Fonts
- Hero: text-5xl md:text-7xl, font-bold, tracking-tight
- Section Headers: text-3xl md:text-4xl, font-bold
- Card Titles: text-xl md:text-2xl, font-semibold
- Body: text-base, font-normal
- Data/Numbers: text-2xl md:text-3xl, font-bold, tabular-nums
- Small Labels: text-sm, uppercase, tracking-wider, text-secondary

### C. Layout System
**Spacing Primitives:** 2, 4, 6, 8, 12, 16, 20, 24 (tailwind units)
- Container: max-w-7xl with px-4 md:px-6 lg:px-8
- Section Padding: py-16 md:py-24
- Card Padding: p-6 md:p-8
- Grid Gap: gap-4 md:gap-6

### D. Component Library

**Navigation Bar**
Fixed header with dark background (14 6% 9%), gold logo, white text navigation links, "Connect Wallet" button (gold bg), minimal border-bottom

**Hero Section**
Full-width (min-h-[600px]) with dark gradient background, left-aligned content (60% width), right-aligned dashboard preview image (40%), large bold heading with gold accent text, sub-heading, dual CTAs (gold primary, outline secondary with backdrop-blur)

**Betting Cards**
Dark elevated cards (surface color) with rounded-xl borders, header with market title + live indicator (pulsing green dot), odds display in large tabular numbers, dual action buttons (green "Yes" / red "No"), footer with volume + end time stats, hover: subtle lift with border-gold glow

**Market Categories**
Horizontal scrollable tabs with gold active state underline, dark background pills, smooth scroll behavior

**Statistics Dashboard**
3-column grid (1 col mobile, 3 desktop) with metric cards showing: total volume, active markets, users. Each card: large number (gold), label below, small trend indicator

**Live Markets Grid**
2-column on tablet, 3-column desktop grid of betting cards, each showing market question, current odds visualization (horizontal bar gold/dark split), quick bet buttons, time remaining countdown

**Market Detail View**
Full-width chart area (TradingView-style candlestick aesthetic with dark theme), split layout: 70% chart + order history, 30% betting panel (sticky), probability distribution visual, bet size input with preset chips (10/25/50/100 BNB)

**Leaderboard Table**
Striped rows (subtle surface color alternating), columns: rank (gold for top 3), username, total bets, win rate (%), profit (green/red), avatar circle, sticky header on scroll

**Footer**
4-column grid (stack mobile): About links, Markets, Resources, Social icons. Dark background slightly lighter than body, gold accent on hover, copyright + legal links

### E. Animations
Minimal and purposeful only:
- Button hover: subtle scale (1.02)
- Card hover: lift with shadow increase
- Data updates: number counter animation
- Live indicators: subtle pulse
- No background animations, no parallax, no scroll-triggered effects

## Images

**Hero Background Image**
Abstract cryptocurrency/blockchain visualization - dark with gold particle effects, digital nodes/network pattern, positioned right side occupying 40% width on desktop (stack below on mobile). Image should have subtle gradient overlay fading to background color on left edge.

**Dashboard Preview**
Screenshot/mockup of betting interface showing active markets and charts, positioned in hero section, angled slightly (rotate-2), with subtle shadow and gold border accent.

**Market Category Icons**
Small SVG icons for each prediction market category (Sports, Politics, Crypto, Entertainment) - use Heroicons library, displayed in category tabs.

**Trust Indicators**
Partner/audit logo badges in footer section (Certik, ChainLink, Binance Smart Chain logos), grayscale with gold on hover.

**No large decorative images** - focus remains on data clarity and functional interfaces throughout the app.