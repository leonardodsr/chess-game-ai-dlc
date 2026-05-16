# Functional Design — Chess Game

**Date**: 2026-05-16
**Unit**: chess-game (index.html)

---

## Board Representation

- 2D array: `board[row][col]`, indices 0–7
- Row 0 = rank 8 (Black back rank); Row 7 = rank 1 (White back rank)
- Col 0 = file a; Col 7 = file h
- Each cell: `null` or `{ type, color }` where type ∈ {K,Q,R,B,N,P}, color ∈ {w,b}

### Starting Position (row → pieces)
```
Row 0: bR bN bB bQ bK bB bN bR
Row 1: bP bP bP bP bP bP bP bP
Rows 2–5: empty
Row 6: wP wP wP wP wP wP wP wP
Row 7: wR wN wB wQ wK wB wN wR
```

---

## Move Generation

### Pawn
- White: moves to row-1; Black: moves to row+1 (relative direction by color)
- Single step forward if destination empty
- Double step forward from starting rank (row 6 for White, row 1 for Black) if both squares empty
- Diagonal capture if enemy piece present

### Knight
- 8 fixed offsets: (±1,±2) and (±2,±1)
- Can jump over pieces; only blocked by own piece at destination

### Bishop
- 4 diagonal rays; slide until blocked or board edge
- Stop before own piece; include enemy piece (capture)

### Rook
- 4 orthogonal rays; same sliding logic as Bishop

### Queen
- 8 rays (Bishop + Rook combined)

### King
- 8 adjacent squares; filtered by own-piece occupancy
- Legality filter (cannot move into check) handled by `getLegalMoves`

### Legal Move Filter
```
getLegalMoves(state, row, col):
  pseudoMoves = getPseudoMoves(state, row, col)
  return pseudoMoves.filter(move =>
    !isInCheck(applyMove(cloneState(state), move), state.board[row][col].color)
  )
```

### Check Detection
```
isInCheck(state, color):
  kingPos = findKing(state.board, color)
  opponent = opposite(color)
  for each opponent piece on board:
    if kingPos ∈ getPseudoMoves(state, piece.row, piece.col):
      return true
  return false
```

### Checkmate / Stalemate
```
hasAnyLegalMove(state, color):
  for each piece of color on board:
    if getLegalMoves(state, row, col).length > 0: return true
  return false

afterMove(state):
  if isInCheck(state, state.turn):
    if !hasAnyLegalMove(state, state.turn): status = 'checkmate'
    else: status = 'check'
  else:
    if !hasAnyLegalMove(state, state.turn): status = 'stalemate'
    else: status = 'playing'
```

### Pawn Promotion
- Auto-promote to Queen when pawn reaches row 0 (White) or row 7 (Black)
- Applied inside `applyMove()`

---

## AI Engine

### Material Evaluation
```
Piece values: P=100, N=320, B=330, R=500, Q=900, K=20000

evaluate(state):
  score = 0
  for each piece on board:
    value = PIECE_VALUES[piece.type]
    score += piece.color === 'w' ? value : -value
  return score   // positive = White advantage
```

### Minimax with Alpha-Beta Pruning
```
minimax(state, depth, alpha, beta, maximizingPlayer):
  if depth === 0 or game over:
    return evaluate(state)

  if maximizingPlayer (White):
    maxEval = -Infinity
    for each legal move of White:
      eval = minimax(applyMove(clone, move), depth-1, alpha, beta, false)
      maxEval = max(maxEval, eval)
      alpha = max(alpha, eval)
      if beta <= alpha: break  // prune
    return maxEval

  else (Black — minimizing):
    minEval = +Infinity
    for each legal move of Black:
      eval = minimax(applyMove(clone, move), depth-1, alpha, beta, true)
      minEval = min(minEval, eval)
      beta = min(beta, eval)
      if beta <= alpha: break  // prune
    return minEval
```

### getBestMove
```
getBestMove(state, difficulty):
  depth = { easy: 1, medium: 3, hard: 5 }[difficulty]
  bestMove = null
  bestScore = +Infinity   // AI is Black = minimizing
  for each legal move of Black:
    score = minimax(applyMove(clone, move), depth-1, -Inf, +Inf, true)
    if score < bestScore:
      bestScore = score
      bestMove = move
  return bestMove
```

### Easy Difficulty Variant
- At depth 1, shuffle move list before evaluating → adds randomness so Easy feels natural

---

## Pawn Promotion (applyMove detail)
```
applyMove(state, move):
  clone = cloneState(state)
  piece = clone.board[move.from.row][move.from.col]
  clone.board[move.to.row][move.to.col] = piece
  clone.board[move.from.row][move.from.col] = null
  // Promotion check
  if piece.type === 'P':
    if (piece.color === 'w' && move.to.row === 0) piece.type = 'Q'
    if (piece.color === 'b' && move.to.row === 7) piece.type = 'Q'
  return clone
```
