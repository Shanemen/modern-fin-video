# Design System: Platinum Cool

Inspired by Stripe's visual language. Tech-forward, data-driven, polished without being corporate.

## Color Tokens

```ts
export const colors = {
  // Backgrounds — 3 depth layers, always use in order
  bg:      '#141b38',  // base — never place content directly here
  surface: '#1e2a4a',  // mid layer
  card:    '#243356',  // card surface — primary content container

  // Text
  text:        '#f0f4f8',  // primary         contrast: 15:1 on bg ✓
  textMuted:   '#7a8fa6',  // secondary        contrast: 5:1 on bg ✓
  textGhost:   '#6b8faa',  // annotations      contrast: 4.9:1 on bg ✓

  // Accents — ONE per scene, never two competing
  ice:    '#7eb8d4',  // stats, highlights   contrast: 7.8:1 ✓
  signal: '#4ade80',  // code labels, data   contrast: 9.7:1 ✓
  indigo: '#818cf8',  // narrative emphasis  contrast: 5.7:1 ✓

  // Border
  border: '#2e4068',
}
```

## Typography

```ts
export const fonts = {
  primary: '"DM Sans", Helvetica, sans-serif',   // headlines, body
  mono:    '"JetBrains Mono", monospace',         // data, annotations, code
}

export const type = {
  // Stat display — extreme contrast is intentional (Stripe technique)
  statNumber:  { fontSize: 80, fontFamily: fonts.primary, fontWeight: 700, color: colors.ice },
  statLabel:   { fontSize: 14, fontFamily: fonts.primary, color: colors.textMuted },
  statComment: { fontSize: 11, fontFamily: fonts.mono,    color: colors.signal },

  // Title scenes
  hookBold:    { fontSize: 48, fontFamily: fonts.primary, fontWeight: 700, color: colors.text },
  hookAccent:  { fontSize: 48, fontFamily: fonts.primary, fontWeight: 400, color: colors.indigo },

  // Body
  body:        { fontSize: 16, fontFamily: fonts.primary, color: colors.text },
  mono:        { fontSize: 13, fontFamily: fonts.mono,    color: colors.signal },
}
```

## Scene Types

### TITLE
Mixed-weight sentence. Bold white hook + indigo regular elaboration.
No card — text directly on base background.
```
"The mistake."  [bold white]  +  "I paid extra on my mortgage every month."  [indigo]
```

### STAT
Stat card with left accent bar. Three-part structure:
1. Signal green mono comment line (context/annotation)
2. Huge Ice number (the stat) — with text-shadow glow
3. Muted descriptor below

### LIST
Items stagger in one at a time. Mono number on left, body text right.

### COMPARE
Two cards side by side. Left = the mistake (muted accent bar). Right = the fix (Ice accent bar).

## Depth System
Every element must sit on a layer — never float on base:
```
bg (#141b38)
  └── surface (#1e2a4a)
        └── card (#243356)
              └── content
```

## Stat Card Component Pattern
```tsx
// Left accent bar: 4px wide, full height, color.ice, with box-shadow glow
// Border: 1px solid colors.border
// Border radius: 12px
// Padding: 28px 32px
// Comment line → huge number → small descriptor
```

## Design Rules
1. One accent per scene — Ice for stats, Signal for code/data, Indigo for narrative
2. Extreme typographic contrast — stat numbers 6–7× larger than descriptors
3. Background has hue — base is indigo-navy, not black
4. Three layers of depth — bg → surface → card, always
5. Mixed-weight sentences — bold white hook + indigo elaboration
6. Mono font for data only — never for storytelling prose
7. Soft glow on key numbers — text-shadow rgba(126,184,212,0.3)
