# Build & Test — Chess Game

**Date**: 2026-05-16
**Deliverable**: index.html (self-contained)

---

## Build Instructions

No build step required. The game is a single static HTML file.

**To open**:
```bash
# Option A — direct file open
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows

# Option B — local dev server (avoids any file:// quirks)
python3 -m http.server 8080
# then open http://localhost:8080 in a browser
```

---

## Test Checklist (Manual, Browser)

### Startup
- [ ] Board renders with all 32 pieces in correct starting positions
- [ ] Rank labels (1–8) and file labels (a–h) visible
- [ ] Difficulty selector defaults to Medium
- [ ] Status bar shows "Your turn — White"

### Piece Selection & Move Highlighting
- [ ] Clicking a White piece highlights all legal destination squares
- [ ] Dots appear on empty legal squares; ring outline on capturable enemy squares
- [ ] Clicking a non-highlighted square deselects the piece
- [ ] Clicking another White piece re-selects it

### Piece Movement
- [ ] Pawn moves forward one square
- [ ] Pawn moves two squares from starting rank
- [ ] Pawn captures diagonally
- [ ] Knight L-shape moves and jumps over pieces
- [ ] Bishop diagonal sliding
- [ ] Rook orthogonal sliding
- [ ] Queen (both Bishop + Rook rays)
- [ ] King one-square moves
- [ ] Illegal move (moving into check) is NOT offered as a legal move

### AI Opponent
- [ ] After player's move, status shows "AI is thinking..."
- [ ] AI makes a move automatically
- [ ] Easy: AI makes reasonable but sometimes random moves
- [ ] Medium: AI plays noticeably better
- [ ] Hard: AI plays defensively / aggressively

### Check & Endgame
- [ ] When player is in check, status shows "Check! Your move."
- [ ] Player's king square turns red when in check
- [ ] Checkmate triggers overlay "You lose! / Checkmate — the AI wins."
- [ ] Stalemate triggers overlay "Draw! / Stalemate..."
- [ ] If AI is mated by player, overlay shows "You win!"

### Pawn Promotion
- [ ] Moving a White pawn to row 8 auto-promotes it to a Queen symbol
- [ ] Moving a Black pawn to row 1 auto-promotes it to a Queen symbol

### New Game
- [ ] "New Game" button resets board fully
- [ ] "Play Again" button in overlay resets board fully
- [ ] Difficulty change takes effect on next new game

---

## Known Limitations (by design)
- Castling not implemented
- En passant not implemented
- Pawn promotes only to Queen (no choice)
- AI runs on main thread (may feel slightly laggy at Hard on slow machines)
