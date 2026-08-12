# Postal Chess

A two-player chess game you play with a friend by trading a link — no server, no accounts, no database. The entire game state (every move played) lives in the page's URL fragment.

**[Play it here](https://teoswim.github.io/First-Claude-chess/)** *(once GitHub Pages finishes deploying)*

## How to play

1. Open the link above and make your move.
2. The page hands you an updated link — copy it and send it to your friend (text, email, whatever).
3. They open it, see the current position, and play their move.
4. Repeat. Whoever has the newest link has the current game.

## Features

- Full legal chess rules: castling, en passant, pawn promotion, check/checkmate/stalemate detection
- Draw detection: threefold repetition, the 50-move rule, insufficient material
- Legal-move highlighting, last-move and check highlighting, algebraic move list
- Flip board, new game, captured-piece tally, one-click copy for the share link
- Light/dark theme aware, works on phones
- Single self-contained `index.html` — no build step, no dependencies

## Running locally

Just open `index.html` in a browser, or serve the folder with any static file server.

---

🤖 Built with [Claude Code](https://claude.com/claude-code).
