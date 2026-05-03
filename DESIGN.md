# [PROJECT NAME] — Design System

> 9-section template optimized for Claude Design + Claude Code handoff.
> Source: https://github.com/VoltAgent/awesome-claude-design (68 proven design systems).

## 1. Visual Theme & Atmosphere

**Goal**: [What's the user feeling we want? What does the product *do for users*?]

**Atmosphere**: [Mood: minimalist / energetic / corporate / playful / luxurious / brutalist…]

**Density**: [Generous whitespace / compact / data-dense?]

**Reference sites** (study, don't copy):
- [URL] — [what we like about it]
- [URL] — [what we like about it]
- [URL] — [what we like about it]

## 2. Color Palette & Roles

```css
:root {
  /* Primary — main brand */
  --color-primary: #?;
  --color-primary-hover: #?;
  --color-primary-foreground: #?;

  /* Accent — focal points, CTAs */
  --color-accent: #?;
  --color-accent-hover: #?;
  --color-accent-foreground: #?;

  /* Surfaces */
  --color-background: #?;
  --color-foreground: #?;
  --color-muted: #?;
  --color-muted-foreground: #?;

  /* Semantic */
  --color-success: #?;
  --color-warning: #?;
  --color-destructive: #?;

  /* Borders */
  --color-border: #?;
  --color-input: #?;
}

.dark {
  /* Override here for dark mode */
}
```

**Rationale**: [Why this palette? What colors mean what.]

## 3. Typography Rules

```css
--font-display: '?', serif/sans;
--font-body: '?', sans-serif;
--font-mono: '?', monospace;
```

**Scale** (mobile / desktop):
- H1: ?px / ?px, weight ?, tracking ?, line-height ?
- H2: ?px / ?px
- H3: ?px / ?px
- Body: ?px / ?px
- Small: ?px
- Caption: ?px

**Rationale**: [Why this typography. What makes it ours, not generic.]

## 4. Component Stylings

### Button (Primary)
```
- Background: var(--color-primary) → hover: ...
- Foreground: var(--color-primary-foreground)
- Padding: ?
- Border-radius: ?
- Font: ?
- Transition: ?
- Focus: ring ? var(--color-accent)
- Active: scale(?)
- Disabled: opacity ?, cursor ?
```

### Button (Secondary / Accent / Ghost)
[Define each variant]

### Card
[Define]

### Input
[Define]

### Badge / Tag
[Define]

[Add more components as needed: Modal, Toast, Tabs, Tooltip, etc.]

## 5. Layout Principles

- **Container max-width**: ?px, centered
- **Section padding**: py-? desktop / py-? mobile
- **Grid**: ? cols desktop, ? cols mobile, gap-?
- **Spacing scale**: 4 / 8 / 16 / 24 / 32 / 48 / 64 / 96 / 128 (px)
- **Whitespace philosophy**: [centered uniform / asymmetric / staggered]

## 6. Depth & Elevation

```css
--shadow-sm: ?;
--shadow-md: ?;
--shadow-lg: ?;
```

**Rule**: [Subtle / dramatic / no shadows / glassmorphism?]

**Surface hierarchy**:
- Background plat
- Card = ?
- Elevated card (modal, dropdown) = ?

## 7. Do's and Don'ts

✅ **Do**:
- [Specific things to do]
- [Animation philosophy]
- [Imagery type — photos? illustrations? abstract?]
- [Iconography — line/filled, library]

❌ **Don't**:
- [Specific things to avoid]
- [Clichés we reject]
- [Patterns that don't fit our brand]

## 8. Responsive Behavior

**Breakpoints**:
- Mobile: 0-640px
- Tablet: 641-1024px
- Desktop: 1025px+

**Touch targets**: 44px minimum

**Collapse rules**:
- [How does each section adapt?]

## 9. Agent Prompt Guide

Reusable prompts for generating new screens/components later:

**New component**:
> "Crée un composant [X] selon le design system [PROJECT NAME]. Utilise les tokens CSS définis. [Specific instructions for this design.]"

**New page**:
> "Crée une page [X] dans le style [PROJECT NAME]. [Specific instructions.]"

**New variant**:
> "Crée une variante [X] du composant [Y] dans le style [PROJECT NAME]. [Specific instructions.]"
