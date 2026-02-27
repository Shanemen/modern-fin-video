# Project: Financial Literacy Video

## What This Is
An animated video built with Remotion, embedded via `@remotion/player` as an interactive web presentation. The viewer controls playback speed themselves — think slides, but with motion and animation.

The content is a personal story about financial planning mistakes and how to find a good advisor. The audience is high-earning friends in their 30s–40s (tech, finance, bio-pharm). Tone is direct, honest, and a little self-deprecating — not preachy.

## Who You're Working With
Sicong is a designer whose core strength is research, synthesis, and distilling complex information into clear, bite-size narratives. He writes the script and makes all design and content decisions. Your job is technical execution and first-draft implementation.

**Working style:**
- Sicong reviews and approves before you make design decisions that aren't already in the design system
- Don't invent content — follow the script exactly
- When something is ambiguous, ask rather than assume
- Propose options when there are meaningful tradeoffs

## Tech Stack
- Remotion + `@remotion/player` (embedded player, not exported video)
- React + TypeScript
- Node.js (already installed)
- No narration audio in this prototype — visual only

## Project Structure
```
/
├── CLAUDE.md
├── design-system.md
├── script.md
├── src/
│   ├── Root.tsx          # Remotion composition root
│   ├── Player.tsx        # @remotion/player embed
│   ├── scenes/
│   │   ├── TitleScene.tsx
│   │   ├── StatScene.tsx
│   │   └── ...
│   └── components/
│       ├── StatCard.tsx
│       ├── MonoLabel.tsx
│       └── ...
└── public/
```

## Key Constraints
- All visual decisions must follow `design-system.md` exactly
- One accent color per scene — never two competing
- No hardcoded colors anywhere — always use design system tokens
- Fonts loaded via Google Fonts (JetBrains Mono + DM Sans)
