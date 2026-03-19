# Design System Document: Aura Horizon

## 1. Overview & Creative North Star: "The Ethereal Monolith"

This design system is engineered to evoke the sensation of a private gallery opening at midnight. Our Creative North Star, **"The Ethereal Monolith,"** rejects the cluttered density of traditional real estate portals in favor of expansive, high-contrast storytelling. 

To achieve "Luxo Supremo," we move beyond standard web grids. We embrace **intentional asymmetry**, where large serif typography bleeds off-canvas, and high-fashion editorial layouts allow images of the horizon to breathe. We treat the screen not as a UI, but as a physical sheet of obsidian glass—heavy, premium, and deeply reflective. By layering gold-etched details over absolute blacks, we create a sense of "quiet luxury" that prioritizes negative space as much as the content itself.

---

## 2. Colors: The Alchemist’s Palette

The palette is anchored in depth and illumination. We avoid the "flatness" of digital interfaces by using a tiered black-to-charcoal scale and metallic accents.

### Color Tokens (Material Design Convention)
*   **Surface (Base):** `#131313` (The depth of night)
*   **Primary (Gold):** `#F2CA50` (The glint of light)
*   **Primary Container:** `#D4AF37` (The metallic weight)
*   **Surface Container (Low to High):** `#1B1B1B` to `#353535` (For layering depth)
*   **On-Surface:** `#E2E2E2` (Soft white for readability)

### The "No-Line" Rule
Traditional 1px solid borders for sectioning are strictly prohibited. Section transitions must be achieved through:
1.  **Tonal Shifts:** Transitioning from `surface` to `surface-container-low`.
2.  **Vertical Space:** Utilizing the `20` (7rem) or `24` (8.5rem) spacing tokens to create clear mental breaks between content blocks.

### The "Glass & Gradient" Rule
To mimic a luxury brochure, use **Glassmorphism** for all floating UI elements (navigation bars, modal overlays). Apply `surface-container-highest` at 40% opacity with a `backdrop-filter: blur(20px)`. 

### Signature Textures
Main CTAs should never be flat. Use a linear gradient from `primary` (`#F2CA50`) to `primary-container` (`#D4AF37`) at a 45-degree angle to simulate the way light hits physical gold leaf.

---

## 3. Typography: Editorial Authority

The hierarchy is designed to mirror a high-end print magazine. We contrast the timeless authority of the serif with the modern precision of the sans-serif.

*   **Display (Noto Serif):** Used for "Aura Horizon" branding and hero headlines. It should feel monumental. Large tracking (letter-spacing) of -0.02em adds a sense of "tailored" design.
*   **Headline (Noto Serif):** Used for section titles. These are the anchors of the page.
*   **Body (Manrope):** A geometric sans-serif that ensures maximum legibility against the dark background. Use `body-lg` (1rem) as the standard to maintain a premium feel; never crowd the text.
*   **Labels (Manrope):** Small-cap styling for secondary metadata to create a "technical luxury" aesthetic.

---

## 4. Elevation & Depth: Tonal Layering

In this system, depth is not "added"; it is "carved" out of the darkness.

*   **The Layering Principle:** Instead of shadows, use the surface hierarchy. Place a `surface-container-highest` card inside a `surface-container-low` section. The contrast in "blackness" provides enough visual separation to denote a lift.
*   **Ambient Shadows:** For elements that must float (e.g., a luxury unit floorplan viewer), use an ultra-diffused shadow: `box-shadow: 0 40px 80px rgba(0, 0, 0, 0.6)`. The shadow is a darker tint of the background, not a gray smudge.
*   **The "Ghost Border" Fallback:** If a container needs a hard edge (like a bespoke button or form field), use a "Ghost Border": `outline-variant` (`#4D4635`) at 20% opacity. This creates a whisper of an edge that catches the light like a thin gold wire.

---

## 5. Components: The Bespoke Collection

### Buttons
*   **Primary:** A "Gold Leaf" gradient. No border. Text in `on-primary` (`#3C2F00`). Sharp 0px corners.
*   **Secondary:** A "Ghost Border" (Gold at 20% opacity) with `on-surface` text. On hover, the border opacity increases to 100%.
*   **Tertiary:** Text-only in `primary-fixed-dim`, using the `1` (0.35rem) spacing for a subtle gold underline.

### Input Fields
*   **Styling:** Background-less. A single 1px `outline-variant` line at the bottom. The label (Manrope) sits above in `label-sm`. Focus state transitions the bottom line to `primary` (Gold).

### Cards & Lists
*   **The Rule of Zero Dividers:** Never use horizontal lines to separate list items. Use vertical padding (`spacing-4`) and background shifts. 
*   **Interactive Cards:** When hovering over a property card, the background should shift from `surface` to `surface-container-low` with a slow 500ms ease-in-out transition.

### Bespoke Component: The "Horizon Scroller"
A full-width image carousel where the navigation is a minimalist gold line (the "horizon") that grows in length as the user scrolls, acting as both a progress bar and a navigation element.

---

## 6. Do's and Don'ts

### Do
*   **DO** use extreme white space. If you think there is enough space, double it.
*   **DO** use "Cinzel" for large, atmospheric numbers (e.g., "01", "02" for step processes).
*   **DO** ensure all imagery is high-contrast and professionally color-graded to lean into deep blacks and warm highlights.

### Don't
*   **DON'T** use rounded corners (`0px` radius is mandatory). Sharpness equals precision and luxury.
*   **DON'T** use pure `#FFFFFF` for long-form body text. Use `on-surface` (`#E2E2E2`) to prevent visual vibration on the absolute black background.
*   **DON'T** use "Standard" icons. Icons should be custom-drawn with thin (1px) gold strokes to match the "Ghost Border" aesthetic.