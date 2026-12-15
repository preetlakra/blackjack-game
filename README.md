# Blackjack

A simple browser-based Blackjack game built with HTML, CSS and vanilla JavaScript.

**Play it live:** https://preetlakra.github.io/blackjack-game/

## How to play

1. Click **START GAME** to get two random cards.
2. Click **NEW CARD** to draw another card.
3. Hit exactly **21** to get Blackjack. Go over 21 and you're out of the round.
4. Click **START GAME** again to play a new round.

Card values:

| Card | Value |
| --- | --- |
| Ace | 11 |
| 2–10 | Face value |
| Jack, Queen, King | 10 |

## Tech stack

- HTML
- CSS
- JavaScript (no frameworks)
- [Vite](https://vitejs.dev/) for the local dev server

## Project structure

```
.
├── index.html      # Page markup
├── index.css       # Styles
├── index.js        # Game logic
├── images/
│   └── table.png   # Table background
├── vite.config.js
└── package.json
```

## Run locally

You need [Node.js](https://nodejs.org/) installed.

```bash
npm install
npm start
```

Then open the URL Vite prints (usually http://localhost:5173).

Because the game has no build step, you can also just open `index.html` in a browser.

## Deployment

The site is served with GitHub Pages straight from the repository's files.

## Roadmap

- [ ] Redesign the UI
- [ ] Add a dealer and betting with chips
- [ ] Treat Aces as 1 or 11
