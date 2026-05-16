# Functional Design — Visual Redesign (3D Pieces & Board)

**Date**: 2026-05-16

---

## Board Perspective Technique

Apply CSS 3D perspective to a wrapper div containing the entire board+labels block.
Controls and status bar remain flat (outside the perspective wrapper).

```
#scene { perspective: 900px; perspective-origin: 50% -10%; }
#board-tilt { transform: rotateX(20deg); }
```

- `perspective-origin: 50% -10%` places the vanishing point slightly above center —
  makes far (Black) side recede naturally like viewing a table from sitting height
- `rotateX(20deg)` is subtle enough to keep all squares clickable and readable
- Click events: browsers compute hit-testing in transformed space, so accuracy is maintained

---

## Piece 3D Technique (CSS Layered text-shadow)

Unicode piece symbols rendered inside a `<span class="piece piece-w|piece-b">`.
Multiple stacked `text-shadow` offsets simulate an embossed 3D appearance:

**White (ivory)**
```css
color: #fffff0;
text-shadow:
  0  1px 0 #c8960a,   /* gold edge highlight */
  1px 2px 0 #a07830,  /* mid-depth shadow */
  2px 3px 0 #7a5820,  /* deep shadow */
  0  0 14px rgba(255,240,180,0.35); /* ivory inner glow */
filter: drop-shadow(2px 5px 5px rgba(0,0,0,0.55));
```

**Black (ebony)**
```css
color: #1a0800;
text-shadow:
  0  1px 0 #3a2010,
  1px 2px 0 #28120a,
  0  0  8px rgba(0,0,0,0.9);
filter: drop-shadow(2px 5px 5px rgba(0,0,0,0.85));
```

---

## Board Colors — Walnut & Maple Palette

| Element | Color | Notes |
|---|---|---|
| Light square | `#f0c070` → `#dda040` (gradient) | Maple heartwood |
| Dark square | `#8a4a24` → `#5a2e10` (gradient) | Walnut heartwood |
| Board frame | `#2a1205` border + `#7a4222` inner ring | Rosewood frame |
| Page background | `#100805` | Near-black mahogany |

Wood grain: subtle `repeating-linear-gradient` at 105° overlaid on base gradient.

---

## Highlight Colors (updated to complement wood)

| State | Color |
|---|---|
| Selected square | `rgba(212, 175, 55, 0.85)` (gold) |
| Legal move dot | `rgba(0, 0, 0, 0.28)` |
| Legal capture ring | `rgba(0, 0, 0, 0.28)` ring |
| In check | `#b22222` (dark red) |

---

## Board Frame

```css
#board {
  border: 18px solid #2a1205;
  box-shadow:
    0 0 0 2px #7a4222,
    0 0 0 4px #2a1205,
    8px 20px 50px rgba(0,0,0,0.75),
    inset 0 0 12px rgba(0,0,0,0.45);
}
```

---

## JS Change Required

`renderBoard`: change `sq.textContent = symbol` → `sq.innerHTML = '<span class="piece piece-{color}">' + symbol + '</span>'`
to allow CSS class targeting of the piece without affecting the square's layout class.
