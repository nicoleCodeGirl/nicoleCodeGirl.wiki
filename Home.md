# NicoleCodeGirl — Projects

Hi, I'm Nicole — a self-taught coder. I design and build my own website and a memory game, end to end: the frontend, the backend, the database, and the deployment. This wiki showcases what I built and how I built it, for developers.

## My Website — nicolecodegirl.com

![NicoleCodeGirl website](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/website-home-real-2026.png)

My personal website and shop, hand-built with Vite and React and hosted on Cloudflare Pages with Cloudflare Functions. It has my blog, my gaming page, a product catalog with digital downloads, a showcase of my work, custom order requests, a contact page, and custom social-share previews for every page.

- **Live site:** https://nicolecodegirl.com
- **Built with:** Vite, React, Cloudflare Pages + Functions

## My Memory Game — memory-game.nicolecodegirl.com

![Memory Game](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/game-picker-real-2026.png)

[![Watch the memory game promo video](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/promo-video-thumbnail.png)](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/memory-game-promo.mp4)

A memory matching card game I built from scratch. It's a chill game — no accounts, no login, no timer pressure. You enter a name, pick a theme, and match the pairs. It has flip-to-zoom cards, a live leaderboard, a Recent Games page, achievement badges, Jack's House (a pet-care mini-game), and an email signup with double opt-in for game updates.

- **Live game:** https://memory-game.nicolecodegirl.com
- **Built with:** Built with: React + Vite (frontend), Cloudflare Pages + Functions (backend), D1 (SQLite) database. Originally built on Railway with Express and MySQL; I migrated it in December 2026, preserving all 323 leaderboard games and existing badge/email links.

### Themes

**Jack & Jill's World** — 18 pairs drawn at random from 63 photos of my cats Jack and Jill, family pets, and other cute animals.

![Jack & Jill's World](https://memory-game.nicolecodegirl.com/photos/previews/jack-jills-world-preview.png)

**Zodiac Cats** — 13 pairs, one for each zodiac sign including Ophiuchus, the thirteenth sign.

![Zodiac Cats](https://memory-game.nicolecodegirl.com/photos/previews/zodiac-cats-preview.png)

### How it's built (for developers)

- **Frontend:** React + Vite. The game logic, card dealing, flip-to-zoom, and completion badge are client-side.
- **Backend:** Cloudflare Pages Functions. They expose the API: /api/leaderboard, /postScore, /api/photos (theme photo lists), /api/badge, and /api/game-updates (double opt-in email signup with confirm and unsubscribe).
- **Database:** Cloudflare D1 (SQLite). It stores game scores and badges.
- **Email:** Double opt-in signup via /api/game-updates, with confirm and unsubscribe handled by Pages Functions and Airtable.
- **Analytics:** Cloudflare Web Analytics (beacon) on the game subdomain.
- **Hosting:** Cloudflare Pages, with the custom domain memory-game.nicolecodegirl.com.

## Tech Stack

Vite, React, Cloudflare Pages, Pages Functions, D1, SQLite, Airtable, JavaScript, HTML, CSS. Originally: Node.js, Express, MySQL, Railway.
