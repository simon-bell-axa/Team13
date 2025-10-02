# Mahjong Browser Game Feature Template

## Overview
A classic Mahjong game playable in modern web browsers. The game should provide an engaging, interactive, and visually appealing experience for single players.

---

## Core Features

### 1. Game Board
- Render a standard Mahjong tile layout (e.g., Turtle, Dragon, etc.)
- Responsive design for desktop and mobile browsers
- Highlight selectable/free tiles

### 2. Tiles
- 144 Mahjong tiles with traditional suits and honors
- Tile images or SVGs for crisp rendering
- Shuffle and randomize tile placement at game start

### 3. Gameplay Mechanics
- Select and match pairs of free tiles
- Remove matched pairs from the board
- Prevent selection of blocked tiles (not free)
- Win detection (all tiles cleared)
- Lose detection (no more available moves)

### 4. User Interface
- Start, restart, and shuffle buttons
- Move counter and timer display
- Undo/redo last move(s)
- Hint system (highlight a possible match)
- Sound effects (optional/mute toggle)
- Score calculation (optional)

### 5. Animations & Effects
- Smooth tile selection and removal animations
- Visual feedback for invalid moves

### 6. Accessibility
- Keyboard navigation support
- High-contrast mode or colorblind-friendly palette

### 7. Persistence (Optional)
- Save and resume game state (local storage)
- Track best times and scores

### 8. Help & Instructions
- In-game help modal or overlay
- Brief rules and controls explanation

---

## Technical Requirements

- Runs in all major browsers (Chrome, Firefox, Edge, Safari)
- Built with HTML5, CSS3, and vanilla JS
- No server-side dependencies required

---

## Stretch Goals

- Multiple tile layouts
- Custom themes/skins
- Leaderboards (local or online)
- Multiplayer or challenge mode

---

## Example User Stories

- As a player, I want to match pairs of free tiles so that I can clear the board.
- As a player, I want to undo my last move so that I can correct mistakes.
- As a player, I want to see a hint if I am stuck so that I can continue playing.
- As a player, I want the game to work on my phone and computer.

---