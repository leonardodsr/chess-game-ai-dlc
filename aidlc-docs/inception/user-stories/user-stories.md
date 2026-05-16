# User Stories — Chess Game

**Date**: 2026-05-16
**Depth**: Minimal (single persona, clear requirements)

---

## Persona

**The Chess Player**
A casual to intermediate chess player who wants to practice or play chess in the browser without installing anything. Values simplicity and a responsive experience.

---

## Stories

### US-01: Start a Game
**As a** chess player,
**I want to** select a difficulty level and start a new game,
**So that** I can play against an AI opponent suited to my skill level.

**Acceptance Criteria**:
- Difficulty selector (Easy / Medium / Hard) is visible before/at game start
- "New Game" resets the board to the starting position
- Board is displayed with pieces in starting positions

---

### US-02: Make a Move
**As a** chess player,
**I want to** click a piece to see my legal moves and then click a destination to execute the move,
**So that** I can play without needing to memorize every rule.

**Acceptance Criteria**:
- Clicking a white piece highlights all legal destination squares
- Clicking a highlighted square executes the move
- Clicking elsewhere or an illegal square deselects the piece
- After my move, the AI responds automatically

---

### US-03: See Game Status
**As a** chess player,
**I want to** know whose turn it is and whether I'm in check,
**So that** I can plan my next move appropriately.

**Acceptance Criteria**:
- Turn indicator shows "Your turn" or "AI thinking..."
- If the player is in check, a visible "Check!" indicator appears
- Check/checkmate/stalemate is announced clearly

---

### US-04: Win or Lose
**As a** chess player,
**I want to** be notified when the game ends (checkmate or stalemate),
**So that** I know the outcome and can start a new game.

**Acceptance Criteria**:
- Checkmate displays "Checkmate — [Winner] wins!"
- Stalemate displays "Stalemate — Draw!"
- Option to start a new game is presented

---
