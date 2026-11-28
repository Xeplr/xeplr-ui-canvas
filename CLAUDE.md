# @xeplr/ui-canvas — map

One free-placement canvas for every xeplr builder: move, resize, snap-to-align, marquee select, stacking, px or
fraction units, and bezier edges between items. BI's dashboard builder uses the hooks with its own design; workflow /
dataset canvases use `<XeplrCanvas>`. Not a layout grid and not a diagram model: items and edges are the caller's data.
Props: see README → `<XeplrCanvas>` props, Edge.

## Where things are
MVC: model `src/geometry.js`, `src/edges.js`, `src/frameStore.js`, `src/press.js` (no React) · controllers `src/use*.js` ·
designs `src/designs/*.jsx` + `canvas.css` · ready-made `src/pages.jsx`. Subpath exports `./geometry`, `./edges` (package.json `exports`).
- `src/index.js` — public exports.
- `src/geometry.js` — `rectOf`, `pixelRect`, `moveRect` (snapping, `SNAP_TOLERANCE`), `resizeRect` (`RESIZE_HANDLES`,
  `MIN_WIDTH`/`MIN_HEIGHT`), `canvasBounds`, `restack`/`bringToFront` (`STACK_MOVES`), `alignItems` (`ALIGN_EDGES`),
  `matchSize`, `inStackOrder`, `toFraction`/`toPixels` (`DEFAULT_FRACTION`), `hits`, `overlaps`, `GRID`, `DEFAULT_SIZE`.
- `src/edges.js` — `anchorOf(rect, side)`, `bezierPath`, `midpoint`, `edgeEnds(edge, rectById, itemById, getAnchor)`.
- `src/frameStore.js` — `createFrameStore()`: per-frame gesture state for `useSyncExternalStore` subscribers.
- `src/press.js` — `NOT_A_DRAG` selector list, `startsADrag(target)`: presses on controls inside an item are not drags.
- `src/useCanvasDrag.js` — pointer lifecycle for move/resize: document listeners, rAF-coalesced, writes DOM directly,
  publishes guides to a frame store, calls `onUpdate(id, patch)` in px once on drop. `ITEM_ID_ATTR` = `data-canvas-item-id`.
- `src/useMarquee.js` — rubber-band selection (`onSelect`/`onClear`), `SWEEPING_CLASS` on `<body>` while sweeping.
- `src/useCanvasSize.js` — `[measured, ref]` for fraction units.
- `src/useCanvasController.js` — `DEFAULT_FEATURES` (`drag`, `snap`, `grid` on; `resize`, `marquee` off), selection
  (controlled via `selection` or owned), click vs drag (`CLICK_THRESHOLD`), fraction conversion, inner size from `canvasBounds`.
- `src/validateCanvas.js` — `validateCanvasProps()`: throws on non-array `items`, missing `renderItem`, missing/duplicate ids, bad `units`.
- `src/designs/CanvasSample.jsx` — layers: underlay → `EdgeLayer` → items (with `ResizeHandles`) → `DragGuides` + `MarqueeBox` → overlay.
  `designs/index.js` imports `canvas.css` (all `xeplr-canvas-*` classes).
- `src/pages.jsx` — `XeplrCanvas` = `validateCanvasProps` + `useCanvasController` + `CanvasSample`.

## Flow
`<XeplrCanvas items renderItem onItemChange>` → `validateCanvasProps()` → `useCanvasController` → item mousedown →
`startsADrag()` → `useCanvasDrag` begin → each rAF: `moveRect()`/`resizeRect()` against other rects → DOM transform +
`frameStore.publish({guides, patches})` → `DragGuides`/`EdgeLayer` re-render only → drop → `onUpdate` → controller converts
(`toFraction` when `units='fraction'`) → `props.onItemChange(id, patch)`; under threshold → `onItemClick`.

## To change X, edit Y
- Snapping, resize limits, stacking, align/match size → `geometry.js` (`moveRect`, `resizeRect`, `restack`, `alignItems`, `matchSize`).
- Edge curve shape or anchors → `edges.js` (`bezierPath`, `anchorOf`, `edgeEnds`); drawing/labels → `designs/EdgeLayer.jsx`.
- Which presses inside an item start a drag → `press.js` → `NOT_A_DRAG` (or mark the element `data-canvas-no-drag`).
- Drag lifecycle / performance → `useCanvasDrag.js`; marquee → `useMarquee.js`.
- A new feature flag or selection rule → `useCanvasController.js` → `DEFAULT_FEATURES`.
- A new required prop check → `validateCanvas.js`.
- Look of guides, handles, marquee → `designs/*.jsx` + `designs/canvas.css`.

## Rules and traps
- Nothing re-renders during a gesture: live positions go to DOM + frame store; React state changes only on drop. Don't put per-frame state in React.
- `onItemChange`/`onSelectionChange` are read through `propsRef`, so inline handlers don't rebuild gestures.
- Items are found by `data-canvas-item-id` inside the canvas root; a custom design must set `ITEM_ID_ATTR` on each item element.
- `useCanvasDrag` reports px; fraction conversion is the caller's (the controller does it for `XeplrCanvas`).
- Fraction units need a measured canvas; `pageAspect` makes height = width × aspect.
- Design-level checks are prop checks that throw (`validateCanvasProps`), not a DOM required-element validator.

## Test
- `npm test` = `for f in test/*.test.js; do node "$f" || exit 1; done` — plain node, no install or env needed.
- `test/geometry.test.js`: geometry (snap, resize, fractions, hits, edges). `test/drag.test.js`: `press.js` with stand-in DOM nodes.
