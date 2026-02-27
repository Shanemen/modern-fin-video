# Script: Financial Literacy Video
## Prototype — 3 Scenes

---

## Scene 00 — Title
**Type:** TITLE
**Duration:** 3 seconds
**Accent:** Indigo

**Visual:**
Mixed-weight sentence, centered, fades in on load.

```
"A few things          [bold white, large]
 I wish I knew."       [indigo, same size, next line]
```

Below, smaller muted text fades in slightly after:
```
"If I sent you this link, this is probably why."    [textMuted]
```

**Animation:** Text fades in with slight upward drift. Subtitle fades in 0.5s later.

---

## Scene 01 — Mistake 1: Mortgage Overpayment
**Type:** STAT
**Duration:** 4 seconds
**Accent:** Ice

**Visual:**
Stat card on surface layer.

```
// the mortgage company said: pay an extra $636/month, save big    [signal green mono]

$60,000 – $130,000     [ice, huge]

left on the table by investing that $636 instead                   [textMuted, small]
```

**Subtext below card** (textGhost, mono, small):
```
2.75% mortgage rate · 27 years remaining · 7% avg market return
```

**Animation:**
1. Card slides up and fades in
2. Mono comment appears
3. Number counts up from $0
4. Descriptor fades in
5. Subtext fades in last

---

## Scene 02 — Mistake 2: Idle Cash
**Type:** STAT
**Duration:** 4 seconds
**Accent:** Ice + Signal

**Visual:**
Two-part layout. Top: stat card. Bottom: mono annotation.

```
// cash sitting in a checking account earning 0.01% APY    [signal mono]

~2.5% / year                [ice, huge]

lost to inflation while the money sat idle                  [textMuted]
```

**Subtext below card** (textGhost, mono, small):
```
avg US inflation 2015–2024 · HYSA rates were available at 4–5% during same period
```

**Animation:** Same pattern as Scene 01 — card in, comment, number, descriptor, subtext.

---

## Notes for Implementation

- Use `@remotion/player` embedded in a single HTML page — viewer controls playback
- No audio in this prototype
- Scenes are separated by a brief black fade (0.3s)
- Player should show a simple progress bar and play/pause control
- Default player size: 1280×720
- All fonts loaded from Google Fonts: DM Sans + JetBrains Mono
