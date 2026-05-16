# NFR Design — Chess Game

**Date**: 2026-05-16

---

## NFR-01: UI Responsiveness During AI Thinking

**Problem**: Minimax at depth 5 can block the browser's main thread for 1–3 seconds, freezing the UI.

**Solution**: Wrap AI call in `setTimeout(..., 50)` with a minimum delay before execution.

```javascript
function triggerAI(state) {
  updateStatus('AI thinking...');
  setTimeout(() => {
    const move = getBestMove(state, state.difficulty);
    if (move) {
      const newState = applyMove(cloneState(state), move);
      gameState = afterMove(newState);
    }
    renderBoard(gameState);
    updateStatus(gameState);
  }, 50);
}
```

- The 50ms gap lets the browser paint the "AI thinking..." message before blocking
- For Hard difficulty on slow machines, this is sufficient for UX feedback
- Web Workers are NOT used (out of scope for single-file simplicity)

---

## NFR-02: Performance — Move Generation Efficiency

- `cloneState` performs a shallow clone of the 2D array using `map(row => [...row])`
- Piece objects are re-referenced (not deep-cloned) since `applyMove` always writes new objects to changed cells
- Alpha-beta pruning reduces Hard depth-5 search from ~35^5 to roughly 35^3 effective nodes

---

## NFR-03: Browser Compatibility

- No ES modules, no optional chaining, no nullish coalescing — use ES5/ES6 compatible syntax
- CSS Grid used for board layout (supported in all modern browsers since 2017)
- Unicode chess symbols supported in all modern browsers
