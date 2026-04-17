# Design System Document: The Editorial Architect

## 1. Overview & Creative North Star: "The Digital Curator"
The Creative North Star for this design system is **"The Digital Curator."** This system rejects the "cookie-cutter" portfolio template in favor of a high-end editorial experience that bridges the gap between strategic brand storytelling and data-driven content management. We move beyond standard grids by using **intentional asymmetry** and **tonal depth**. The aesthetic is defined by "Organic Brutalism"—where the structural logic of data and SEO (the "Architect") meets the fluid, empathetic storytelling of brand identity (the "Curator"). 

By utilizing oversized typography, layered surfaces, and "ghost" containers, we create a space that feels both mathematically sound and creatively inspired. We are not just displaying work; we are framing a professional narrative.

---

## 2. Colors: Tonal Depth & Atmospheric UI
The palette balances the deep, authoritative tones of strategy with the electric vibrancy of modern digital media.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Traditional lines create a "boxed-in" feel that is antithetical to this system. Boundaries must be defined solely through background color shifts. 
* *Implementation:* A `surface-container-low` (#131b2e) section should sit directly on a `surface` (#0b1326) background to define its start and end.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers, like stacked sheets of frosted glass.
* **Base:** `surface` (#0b1326) for the primary background.
* **Mid-Layer:** `surface-container` (#171f33) for secondary content blocks.
* **Highest Elevation:** `surface-container-highest` (#2d3449) for the most prominent interactive elements.

### The "Glass & Gradient" Rule
To add "soul" to the analytical palette, use **Glassmorphism** for floating elements (navbars, modals). Apply `surface-variant` (#2d3449) at 60% opacity with a `20px` backdrop-blur. 
* **Signature Textures:** Use subtle linear gradients for CTAs, transitioning from `primary` (#44d8f1) to `primary-container` (#004e59) at a 135-degree angle.

---

## 3. Typography: The Editorial Voice
Our type system uses a dual-personality approach: **Space Grotesk** (The Strategy) and **Manrope** (The Narrative).

* **Display & Headlines (Space Grotesk):** Used for large-scale storytelling. The geometric, analytical nature of Space Grotesk nods to the data and metrics side of content. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for hero statements to command authority.
* **Body & Titles (Manrope):** A modern sans-serif that ensures high readability (WCAG compliant). It balances the "strategy" side by feeling approachable, human, and perfectly suited for newsletters and articles. Use `body-lg` (1rem) for long-form case studies to ensure cognitive ease.
* **Labels (Inter):** Used for metadata, SEO tags, and micro-copy. Inter provides the technical precision required for the "Content Analyst" persona.

---

## 4. Elevation & Depth: Tonal Layering
We achieve hierarchy through **Tonal Layering** rather than traditional structural shadows.

* **The Layering Principle:** Depth is achieved by "stacking" surface tiers. Place a `surface-container-lowest` card on a `surface-container-low` section to create a soft, natural "recessed" look.
* **Ambient Shadows:** When a floating effect is mandatory, shadows must be "Atmospheric." Use a `32px` blur with 6% opacity, using the `on-surface` color (#dae2fd) as the shadow tint rather than pure black.
* **The "Ghost Border" Fallback:** If a container requires definition for accessibility, use a "Ghost Border": the `outline-variant` (#40484c) at **15% opacity**. This creates a suggestion of a container without breaking the editorial flow.

---

## 5. Components: Precision & Purpose

### Buttons
* **Primary:** Gradient fill (`primary` to `primary-container`), `md` (0.375rem) roundedness. No border. Text in `on-primary` (#00363e).
* **Secondary:** Ghost style. No fill, `Ghost Border` (15% opacity `outline-variant`). On hover, transition to 10% `primary` fill.
* **Tertiary:** Text-only with a 2px `secondary` (#cdbdff) underline that expands on hover.

### Cards & Case Studies
* **Rule:** Forbid the use of divider lines. 
* **Design:** Use a `surface-container-low` background. Use `display-sm` for titles. Content is separated by 48px of vertical whitespace. Incorporate an editorial-style label (e.g., `// Case Study 01`) in `tertiary` (#55de9e) using the `label-md` font.

### Inputs & Forms
* **Style:** Minimalist. Bottom-border only using `outline` (#8a9296) at 40% opacity. Upon focus, the border transitions to `primary` (#44d8f1) and glows slightly using a soft ambient shadow.

### Analytics & Tech Fragments (Signature Component)
To nod to the analytical and technical edge (SEO, HTML for CMS, GA4), use `surface-container-lowest` (#060e20) blocks to wrap "Content Strategy Snippets" or "Performance Metrics." Use `tertiary` (#55de9e) for data highlights and `secondary` (#cdbdff) for strings/keywords.

---

## 6. Do’s and Don'ts

### Do
* **Do** use asymmetrical layouts where the text is offset from the grid center to create an editorial, magazine-like feel.
* **Do** use `secondary` (#cdbdff) as an accent for "Creative/Storytelling" highlights and `tertiary` (#55de9e) for "Metrics/SEO" highlights.
* **Do** ensure all text/background combinations meet a 4.5:1 contrast ratio (WCAG AA) using the provided `on-surface` tokens.

### Don’t
* **Don’t** use 100% opaque borders or dividers. They clutter the sophisticated depth.
* **Don’t** use standard "Material Design" drop shadows. Stick to tonal shifts and ambient, tinted blurs.
* **Don’t** center-align long-form content. Keep storytelling left-aligned for professional readability and a "newsletter" editorial vibe.
* **Don’t** use the `error` color (#ffb4ab) for anything other than critical destructive actions or form failures.