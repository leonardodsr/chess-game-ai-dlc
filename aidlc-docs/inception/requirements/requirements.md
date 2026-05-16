# Requirements — Chess Game (HTML5/JS)

**Date**: 2026-05-16
**Type**: Greenfield
**Depth**: Standard

---

## Functional Requirements

### FR-01: Game Modes
- The game SHALL support Human vs AI gameplay only
- The player always controls White; the AI controls Black

### FR-02: AI Opponent
- The AI SHALL support three selectable difficulty levels: Easy, Medium, Hard
- Easy: shallow search (depth 1–2), random move selection from candidates
- Medium: minimax with alpha-beta pruning at depth 3
- Hard: minimax with alpha-beta pruning at depth 5+
- Difficulty selection SHALL be available before/at game start

### FR-03: Board & Pieces
- An 8x8 chess board SHALL be rendered using HTML/CSS
- Pieces SHALL be displayed using Unicode chess symbols (no external assets)
- Board SHALL use alternating light/dark square colors (classic style)
- Rank and file labels (1–8, a–h) SHALL be displayed

### FR-04: Legal Move Highlighting
- When a piece is clicked/selected, all legal destination squares SHALL be highlighted
- Clicking a highlighted square SHALL execute the move
- Clicking elsewhere SHALL deselect

### FR-05: Chess Rules
- All standard piece movement rules SHALL be implemented:
  - Pawn (forward move, diagonal capture, initial two-square advance)
  - Rook, Bishop, Queen, King, Knight
- Check detection SHALL be implemented (cannot move into check)
- Checkmate detection SHALL end the game and announce the winner
- Stalemate detection SHALL end the game and announce a draw
- Pawn promotion SHALL auto-promote to Queen (simplified)
- Castling and en passant are OUT OF SCOPE for v1 (keep it simple)

### FR-06: Game State & UI
- Current player turn SHALL be displayed
- Check status SHALL be displayed when applicable
- A "New Game" button SHALL reset the board
- Difficulty selector SHALL be available in the UI

---

## Non-Functional Requirements

### NFR-01: Platform
- Pure HTML5 + vanilla JavaScript + CSS (no frameworks, no build tools)
- Single file delivery preferred (index.html with embedded JS and CSS) OR minimal files

### NFR-02: Performance
- AI move calculation SHALL complete within 3 seconds for Hard difficulty in typical positions
- UI SHALL remain responsive during AI thinking (use setTimeout or Web Workers if needed)

### NFR-03: Compatibility
- SHALL work in modern browsers (Chrome, Firefox, Safari, Edge)

---

## Out of Scope (v1)
- Castling
- En passant
- Move history / notation
- Online/network multiplayer
- Save/load game
- Timer / clock
- Human vs Human mode
