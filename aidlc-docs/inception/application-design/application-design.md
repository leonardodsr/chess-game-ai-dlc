# Application Design — Chess Game

**Date**: 2026-05-16
**Deliverable**: Single `index.html` file (embedded CSS + JS)

---

## Logical Module Structure

All modules live within a single `<script>` block in `index.html`. No imports, no bundler.

```
index.html
├── <style>          CSS — board layout, piece styling, highlighting, UI controls
└── <script>
    ├── Constants     Piece codes, color codes, board dimensions, Unicode symbols
    ├── BoardState    Board representation, position tracking, game status flags
    ├── MoveGenerator Legal move calculation per piece type, check detection
    ├── AIEngine      Evaluation function, minimax + alpha-beta pruning, difficulty config
    ├── GameController Orchestrates turn flow, check/checkmate/stalemate logic
    └── UIRenderer    DOM rendering, event handlers, highlighting, status messages
```

---

## Data Models

### Piece Representation
```
EMPTY = 0
Piece = { type: 'K'|'Q'|'R'|'B'|'N'|'P', color: 'w'|'b' }
```

### Board
```
board[row][col]  — 8x8 array, row 0 = rank 8 (Black back rank), row 7 = rank 1 (White back rank)
Each cell: null (empty) or Piece object
```

### GameState Object
```
{
  board: Piece[8][8],
  turn: 'w' | 'b',
  status: 'playing' | 'check' | 'checkmate' | 'stalemate',
  selected: { row, col } | null,   // currently selected piece
  legalMoves: [{ row, col }],      // legal destinations for selected piece
  difficulty: 'easy' | 'medium' | 'hard'
}
```

### Move Object
```
{
  from: { row, col },
  to:   { row, col },
  promotion: 'Q' | null   // always 'Q' for auto-promotion
}
```

---

## Module Responsibilities

### Constants
- Unicode symbols map: `{ wK: '♔', wQ: '♕', wR: '♖', wB: '♗', wN: '♘', wP: '♙', bK: '♚', ... }`
- Difficulty → search depth: `{ easy: 1, medium: 3, hard: 5 }`
- Board coordinate utilities: `inBounds(row, col)`

### BoardState
- `initBoard()` → sets all pieces to starting positions, resets flags
- `applyMove(state, move)` → returns new state after move (immutable-style clone)
- `cloneState(state)` → deep copy for AI tree search

### MoveGenerator
- `getPseudoMoves(state, row, col)` → all geometrically possible moves (may include moves into check)
- `getLegalMoves(state, row, col)` → filters pseudo-moves by checking none leave own king in check
- `isInCheck(state, color)` → true if `color`'s king is attacked
- `hasAnyLegalMove(state, color)` → used for checkmate/stalemate detection

### AIEngine
- `evaluate(state)` → material score (positive = White advantage)
  - Piece values: P=100, N=320, B=330, R=500, Q=900, K=20000
- `minimax(state, depth, alpha, beta, maximizing)` → returns best score
- `getBestMove(state, difficulty)` → returns Move with highest score for Black

### GameController
- `handleSquareClick(row, col)` → selection logic → move execution → AI trigger
- `afterMove(state)` → updates status (check/checkmate/stalemate), switches turn
- `triggerAI()` → `setTimeout(() => { ... getBestMove ... applyMove ... render }, 50)`

### UIRenderer
- `renderBoard(state)` → rebuilds DOM board grid
- `highlightSquares(legalMoves)` → adds CSS class to legal destination squares
- `updateStatusBar(state)` → updates turn / check / game-over text
- `renderDifficultySelector()` → dropdown bound to state.difficulty

---

## Key Interfaces Between Modules

```
UIRenderer ──click──▶ GameController ──getLegalMoves──▶ MoveGenerator
GameController ──applyMove──▶ BoardState
GameController ──getBestMove──▶ AIEngine ──(cloneState + applyMove)──▶ BoardState
GameController ──render──▶ UIRenderer
```

---

## CSS Layout
- CSS Grid for 8x8 board (64 cells)
- Light square: `#f0d9b5`, Dark square: `#b58863`
- Selected square highlight: `#7fc97f`
- Legal move dot: `rgba(0,0,0,0.2)` circle overlay
- Responsive: `min(80vw, 560px)` board size
