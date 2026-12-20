# Geometry — coordinates, spacing, and collision rules

The canvas is a fixed-size absolutely-positioned coordinate system (default 1000px wide; height as needed). Nodes are `position:absolute` divs; edges live in one SVG overlay with the same viewBox as the canvas size. Because everything is hand-placed, the collision rules below are what keep the result clean.

## The node box

```
left = centerX - width / 2   (default width 132, text centered)
tile: 60x60, top of node div (tile spans centerX±30, topY..topY+60)
name: ~13px display font at topY+68
role: ~10px mono at topY+86
node box bottom ≈ topY + 100
```

Use **132w × 100h** for initial layout only. A wider node, a resized tile or wrapped text changes the actual bounds.

## Spacing constants

- Horizontal: ≥140px between node centers on the same row (labels are 132 wide — closer and they touch)
- Vertical: 140px between tile tops of consecutive rows (leaves ~40px clear between one row's box bottom and the next row's tile)
- Groups, left/right: edges 24px outside the outermost node *boxes*. Measure from the full label width. For default nodes use `leftmost centerX − 90` and `rightmost centerX + 90`.
- Groups, top/bottom: top edge = first tile top − 60 (the group label lives in that band); **bottom edge ≥ last tile top + 150** so node text stays inside the box
- Group label: inside the top-left corner (`top:12px; left:12px`, no background), so the border stays unbroken. Keep edges out of that corner.
- Nested group: inset ≥24px from the parent on the sides and bottom, and start ≥48px below the parent's top edge (under the parent's label)

## Edge anchoring — the rule that prevents text collisions

Give each node or group a unique `id`. On each path set `data-from="id:side"` and `data-to="id:side"`. Choose sides that face the route. The template measures the rendered border boxes and maps their side midpoints into SVG coordinates, including nested offsets, borders and canvas zoom. Supply all coordinates in unscaled canvas units.

- **Left, right and top** use the visible tile. For the default tile, left and right are at `(centerX ± 30, topY + 30)` and top is at `(centerX, topY)`.
- **Bottom** uses the full node including the name and role, so vertical arrows clear wrapped text. For a group or a box without a tile, all four sides use its own border box.
- **Orthogonal routes** between facing sides bend halfway across the gap if the centers differ. Perpendicular sides use one elbow. To choose a clear corridor, set `data-via` to absolute SVG moves from the source, e.g. `H240` for a left/right pair or `V290` for a top/bottom pair. The renderer completes the last two legs. Check that the route leaves and enters the chosen sides from outside. For shared sides, use a common centered segment.
- **Arrowheads** touch the boundary at the path endpoint. Both markers use `refX="10"` at the painted tip. Leave zero gap. The optional `d` is a static fallback. Paths with only `d` keep their hand-placed coordinates.

Two layers of defense are built into the template — keep them:
1. Edge labels use `paint-order: stroke` with a paper-colored stroke (halo), so lines under them stay readable.
2. Node name/role text is wrapped in `<span>`s with paper background, so an unavoidable crossing line disappears behind the text instead of striking through it.

## Edge classes and labels

Use `e` for the primary flow, `n` for internal connections and `n dash` for development or deployment.

```html
<path class="e" data-from="client:right" data-to="app:left" d="M142 150 H312" marker-end="url(#ar)"/>
<path class="n" data-from="api:bottom" data-to="store:top" marker-end="url(#ar)"/>
<path class="n dash" data-from="tool2:left" data-to="tool1:right" d="M324 380 H202" marker-end="url(#ar)"/>
<text class="el a" x="227" y="142" text-anchor="middle">HTTPS</text>
```

The arrowhead marker is `#ar`. It fills with `context-stroke`, so it takes the color of whichever line uses it, in both themes — don't add per-color markers. AWS diagrams use `#open`, the same way.

- Horizontal edge label: centered above the line, `y = lineY - 8`
- Vertical edge label: right of the line, `x = lineX + 10`, vertically mid-segment
- Use `.el.a` (accent) for labels on accent edges, `.el` for the rest
- Keep labels to 1–2 short words; the role text under nodes carries the detail

## Worked example (the template's sample)

Canvas 1000×540. Row 1 tiles at top=120: User(cx 112), App(cx 342), API(cx 487). Row 2 tiles at top=350: Tool One(cx 172), Tool Two(cx 354). Vendor group around App and API `left:252 top:60 w:325 h:210` (342−90 → 487+90; top 120−60; bottom 270 = 120+150); tooling group `left:82 top:290 w:362 h:210` (172−90 → 354+90; top 350−60; bottom 500 = 350+150).

```
user→app        M142 150 H312      (112+30 → 342−30)   label "HTTPS" at (227, 142)
app→api         M372 150 H457      (342+30 → 487−30)
tool2→tool1     M324 380 H202      (354−30 → 172+30)   label "pre-commit" at (263, 372)
```

A vertical edge from `api:bottom` to `store:top` at cx 487 in row 2 starts at the measured bottom of API’s role line and ends at `(487, 350)`.

Sanity-check your plan by listing every vertical/elbow segment and asking: which node boxes does this x-corridor pass through between y1 and y2? The answer must be none.
