# NexusArena — Online Gaming Website
## Task Instructions for Seller
**Task ID:** WD-OGW-001 | **Version:** 1.0 | **Date:** June 2026

---

## 1. Overview

You have been hired to design and develop **NexusArena**, a fictional online gaming website. This document provides all the instructions you need to complete and submit the task correctly.

Read this file in full before beginning work. All deliverables, formats, naming conventions, and quality standards are defined here.

---

## 2. Brand Identity

| Property       | Value                          |
|----------------|-------------------------------|
| Brand Name     | NexusArena                    |
| Tagline        | *"Enter the Arena. Own the Game."* |
| Primary Color  | Electric Violet — `#7B2FFF`  |
| Secondary Color| Cyan Glow — `#00E5FF`         |
| Background     | Deep Space Dark — `#0D0D14`  |
| Surface Color  | Card Dark — `#16161F`         |
| Text Primary   | `#FFFFFF`                     |
| Text Secondary | `#A0A0B8`                    |
| Font – Heading | **Orbitron** (Google Fonts)   |
| Font – Body    | **Inter** (Google Fonts)      |

> **Note:** Both fonts are free and open-source via Google Fonts. You may substitute with a similar free font if needed but must maintain the gaming / futuristic aesthetic.

---

## 3. Pages to Build

You must build **all 8 pages** listed below. Each page must be consistent in navigation, footer, and visual language.

### 3.1 Home Page (`index.html`)
- Full-width hero section with the NexusArena logo, tagline, and two CTA buttons: **"Browse Games"** and **"Sign Up Free"**
- Background of hero: a dark gradient or an original abstract game-themed visual (no copyrighted art)
- Featured games carousel — minimum **6 fictional game cards**
- Genre quick-filter bar below the carousel
- "Most Played Today" section — 4 game tiles with fake player count badges
- Standard footer

### 3.2 Game Lobby Page (`lobby.html`)
- Left sidebar: filter panel with checkboxes for Genre, Rating (1–5 stars), and Player Count range
- Main content area: responsive game grid (4 columns desktop, 2 tablet, 1 mobile)
- Each game card must include:
  - Game cover image (original/royalty-free)
  - Game title
  - Genre badge
  - Star rating display
  - Active player count
  - "Play" button
- Top bar: search input + sort dropdown (Trending, New, Top Rated)

### 3.3 Game Detail Page (`game-detail.html`)
- Large banner at top with game cover
- Game metadata: title, genre, rating, total plays, release date (all fictional)
- **"Play Now"** primary button + **"Add to Wishlist"** secondary button
- Screenshot gallery — minimum 3 image slots (use placeholder colors if no images)
- Game description paragraph (3–5 sentences, fictional)
- Player reviews section — minimum 3 static review cards (fictional names and text)
- "More Like This" horizontal scroll row — 4 related game cards

### 3.4 Registration Page (`register.html`)
- Centered card layout on dark background
- Fields: Full Name, Username, Email, Password, Confirm Password
- Password strength indicator bar
- Checkbox: "I agree to the Terms of Service" (link text only, no real page needed)
- Primary CTA: **"Create Account"**
- Footer link: "Already have an account? Log In"
- Social login row: Google and Discord placeholder buttons (non-functional)

### 3.5 Login Page (`login.html`)
- Centered card layout
- Fields: Email, Password
- "Remember Me" checkbox
- Primary CTA: **"Log In"**
- "Forgot Password?" link (no target page needed)
- Footer link: "Don't have an account? Sign Up"
- Same social login placeholders as registration

### 3.6 User Dashboard / Profile Page (`dashboard.html`)
- Left column: profile card with avatar placeholder, username (**NexusPlayer_01**), level badge, XP progress bar
- Right column (main area):
  - Stats row: Games Played, Total Wins, Hours Played, Global Rank — use fictional numbers
  - Achievements grid: 8 badge slots; at least 4 "earned" (colored), 4 "locked" (greyed out)
  - Recent Activity list: last 5–10 fictional activity items with timestamps
- "Edit Profile" button that opens an inline form (or new section) to change display name and bio

### 3.7 Leaderboard Page (`leaderboard.html`)
- Top section: Podium component showing Rank 1, 2, 3 with avatar, username, and score
- Tab switcher: **Global** | **Weekly** | **By Game**
- Leaderboard table (25 rows):
  - Columns: Rank | Avatar | Username | Score | Wins | Win Rate
  - All usernames and data must be fictional and original
  - Highlighted row for "current user" (e.g., row 14)
- Search bar above table: filter by username
- Pagination controls at bottom

### 3.8 Error / 404 Page (`404.html`)
- Large "404" text styled in accent color
- Subheading: *"You've wandered outside the arena."*
- Short message: *"The page you're looking for doesn't exist or has been moved."*
- CTA button: **"Back to Home"**
- Optional: a small pixel-art or geometric illustration (original only)

---

## 4. Navigation Bar (Global)

Must appear consistently on all pages:

```
[NexusArena Logo]   Home   Lobby   Leaderboard   [🔔 Bell]   [👤 Avatar / Login Button]
```

- Sticky on scroll
- On mobile: collapse to hamburger icon → slide-out drawer
- Active page link must have a distinct visual state (underline or color change)

---

## 5. Footer (Global)

Must appear on all pages:

```
[Logo]   |   About   |   Privacy Policy   |   Terms   |   Support
© 2026 NexusArena Interactive Ltd. All rights reserved.
[Social Icons: placeholder SVGs for Twitter/X, Discord, YouTube]
```

---

## 6. Fictional Game Data

Use the following fictional games as placeholder data throughout the site. Do **not** use real game titles, franchises, or characters.

| # | Game Title        | Genre    | Rating | Active Players |
|---|-------------------|----------|--------|----------------|
| 1 | Void Breakers     | Action   | 4.8    | 12,340         |
| 2 | StratoCommand     | Strategy | 4.6    | 8,210          |
| 3 | PuzzleCrypt       | Puzzle   | 4.5    | 5,670          |
| 4 | Realm Wardens     | RPG      | 4.9    | 21,990         |
| 5 | TurboBlitz Racing | Sports   | 4.3    | 9,450          |
| 6 | Neon Siege        | Action   | 4.7    | 15,820         |
| 7 | AstroColony       | Strategy | 4.4    | 6,300          |
| 8 | CipherQuest       | Puzzle   | 4.2    | 3,890          |

---

## 7. Fictional User Data (for Dashboard & Leaderboard)

Primary demo user:
- **Username:** NexusPlayer_01
- **Level:** 42
- **XP:** 87,450 / 100,000
- **Global Rank:** #14
- **Games Played:** 382
- **Total Wins:** 219
- **Hours Played:** 1,047

Sample leaderboard entries (top 5):
| Rank | Username       | Score     | Wins  | Win Rate |
|------|----------------|-----------|-------|----------|
| 1    | ZeroVoidX      | 2,840,500 | 1,204 | 78%      |
| 2    | ArcaneStrike   | 2,710,000 | 1,109 | 74%      |
| 3    | PhantomGrid    | 2,650,300 | 1,087 | 71%      |
| 4    | StarForgeKira  | 2,500,100 | 980   | 68%      |
| 5    | IronVortex99   | 2,380,900 | 945   | 66%      |

Generate 20 additional fictional entries to complete the leaderboard table.

---

## 8. Technical Requirements

- **HTML5** semantic structure (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- **CSS3** — use custom properties (CSS variables) for all brand colors and font sizes
- **JavaScript** — vanilla JS for interactive elements (tabs, carousel, hamburger, filters)
- **No jQuery** — modern JS only
- Minimum **1280px** wide desktop layout; fully responsive down to **320px**
- All images must have `alt` attributes
- No inline styles — all styling must be in `.css` files
- No external CSS framework required (Bootstrap etc. are allowed but not required)
- Code must be clean, indented, and commented at section level

---

## 9. Asset Rules

- All game cover images must be **original**, **AI-generated**, or sourced from **royalty-free** image providers (e.g., Unsplash, Pexels — for generic textures/backgrounds only)
- Do **not** use any images, icons, logos, or character art from existing games, franchises, or studios
- Icons must be from a free icon set (e.g., Heroicons, Feather Icons, Phosphor Icons) or original SVGs
- The NexusArena logo must be an original creation (text-based typographic logo is acceptable)

---

## 10. Folder Structure

Your submission must follow this exact folder structure:

```
nexusarena/
│
├── index.html
├── lobby.html
├── game-detail.html
├── register.html
├── login.html
├── dashboard.html
├── leaderboard.html
├── 404.html
│
├── css/
│   ├── global.css
│   ├── home.css
│   ├── lobby.css
│   └── (other page-specific stylesheets)
│
├── js/
│   ├── main.js
│   └── (other scripts)
│
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   ├── hero-bg.png
│   │   ├── game-cover-1.png
│   │   └── ... (all game covers)
│   └── icons/
│       └── (icon files)
│
└── README.md
```

---

## 11. README Requirements

Your `README.md` must include:
1. Project title and brief description
2. How to run the project locally (open in browser / local server command)
3. List of all pages with their filenames
4. List of all assets used and their sources
5. Any known limitations or browser compatibility notes

---

## 12. Submission Checklist

Before submitting, verify:

- [ ] All 8 HTML pages are present and open without errors
- [ ] Navigation works correctly on all pages
- [ ] Website is responsive at 320px, 768px, and 1280px
- [ ] All fictional data is used (no real game names, real usernames, real brands)
- [ ] No copyrighted assets used
- [ ] CSS variables are used for colors
- [ ] JavaScript features work (carousel, tabs, hamburger, filters)
- [ ] No console errors in browser DevTools
- [ ] README.md is complete
- [ ] Folder structure matches Section 10 exactly
- [ ] All images have `alt` attributes

---

## 13. Evaluation

Your submission will be scored against the rubrics defined in `rubrics.txt`. Key scoring areas:

1. Completeness (all pages present)
2. Visual Design Quality
3. Responsiveness
4. Code Quality
5. Functionality of Interactive Elements
6. Asset Originality Compliance
7. Naming & Folder Convention Adherence
8. README Quality

---

*End of Instructions — NexusArena Task WD-OGW-001*
