# NicoleCodeGirl — Projects

Hi, I'm Nicole — a self-taught coder. I design and build my own website and a memory game, end to end: the frontend, the backend, the database, and the deployment. This wiki showcases what I built and how I built it, for developers.

## My Website — nicolecodegirl.com

![NicoleCodeGirl website](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/website-home-real.png)

My personal website, hand-built with Vite and React and hosted on Cloudflare Pages. It has my blog, my gaming page, a catalog and showcase of my work, and links to everything I make — including the memory game.

- **Live site:** https://nicolecodegirl.com
- **Built with:** Vite, React, Cloudflare Pages

## My Memory Game — memory-game.nicolecodegirl.com

![Memory Game](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/game-picker-real.png)

[![Watch the memory game promo video](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/promo-video-thumbnail.png)](https://raw.githubusercontent.com/nicoleCodeGirl/nicoleCodeGirl/main/images/memory-game-promo.mp4)

A memory matching card game I built from scratch. It's a chill game — no accounts, no login, no timer pressure. You enter a name, pick a theme, and match the pairs. It has flip-to-zoom on cards, a completion badge, an email signup with double opt-in for game updates, a Recent Games page, and Cloudflare Web Analytics.

- **Live game:** https://memory-game.nicolecodegirl.com
- **Built with:** React + Vite (frontend), Node.js + Express (backend), MySQL on Railway, Cloudflare Pages (frontend hosting)

### Themes

**Jack & Jill's World** — 18 pairs drawn at random from 63 photos of my cats Jack and Jill, family pets, and other cute animals.

![Jack & Jill's World](https://memory-game.nicolecodegirl.com/photos/previews/jack-jills-world-preview.png)

**Zodiac Cats** — 13 pairs, one for each zodiac sign including Ophiuchus, the thirteenth sign. The art is by Sarah.

![Zodiac Cats](https://memory-game.nicolecodegirl.com/photos/previews/zodiac-cats-preview.png)

### How it's built (for developers)

- **Frontend:** React + Vite. The game logic, card dealing, flip-to-zoom, and completion badge are client-side.
- **Backend:** Node.js + Express. It serves the game and exposes the API: `/api/photos` (theme photo lists), `/api/scores`, and `/api/email` (double opt-in signup).
- **Database:** MySQL on Railway. It stores game scores, badge records, and the theme photo lists.
- **Email:** Double opt-in signup stored in Airtable. Confirm link, welcome email, and unsubscribe are handled by an Express API route.
- **Analytics:** Cloudflare Web Analytics (beacon) on the game subdomain.
- **Hosting:** Railway (Express + MySQL), fronted by Cloudflare.

## Tech Stack

Vite, React, Node.js, Express, MySQL, Railway, Cloudflare, Airtable, JavaScript, HTML, CSS.