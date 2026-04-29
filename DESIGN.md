# Design System Strategy: The Kinetic Flavor Lab

## 1. Overview & Creative North Star: "Hyper-Social Vibrancy"
This design system rejects the "dusty pantry" aesthetic of traditional biscuit brands in favor of a **Kinetic Flavor Lab** approach. The North Star for this system is "Digital Energy Made Tangible." We are building an experience that feels as crisp as a fresh biscuit and as fluid as a social media feed.

To break the "template" look, we employ **Intentional Asymmetry**. Forget rigid, centered grids. This system thrives on "off-beat" layouts: oversized typography that bleeds off the edge of the screen, overlapping image containers that break container boundaries, and a "gravity-defying" layering system. It is designed to be "Instagrammable" by default—every screen should feel like a curated composition, not a database.

## 2. Colors: High-Voltage Tonal Logic
Our palette is a high-energy conversation between warm coral-reds, electric blues, and sunny yellows. 

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections. We define boundaries through **Tonal Shifting**. 
*   Transitioning from `surface` (#fff4f4) to `surface-container-low` (#ffecee) provides a sophisticated, "barely-there" structural change that maintains the "vibrant" energy without the clutter of lines.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of vibrant materials. Use the `surface-container` tiers to create depth:
*   **Level 0 (The Canvas):** `surface` or `background`
*   **Level 1 (The Content Block):** `surface-container`
*   **Level 2 (The Interactive Element):** `surface-container-highest` or `surface-container-lowest` (white) for maximum pop.

### The "Glass & Gradient" Rule
To elevate the "youth-centered" feel, we move beyond flat color. 
*   **CTAs & Heros:** Use subtle gradients transitioning from `primary` (#b0222a) to `primary-container` (#ff7672). This adds a "backlit" quality common in high-end digital editorial.
*   **Glassmorphism:** Use floating elements (like navigation bars or snack alerts) with a background of `surface_variant` at 60% opacity and a `backdrop-blur` of 20px. This allows the vibrant brand colors to "bleed" through the interface, creating an integrated, liquid feel.

## 3. Typography: The Bold Modernist
The typographic voice is loud, proud, and impeccably clean.

*   **Display & Headlines (Plus Jakarta Sans):** These are the "hooks." Use `display-lg` for hero statements. Tighten the letter-spacing (kerning) by -2% to -4% to give the headers a "compressed," high-impact look.
*   **Body & Labels (Be Vietnam Pro):** Chosen for its high x-height and geometric clarity. It balances the "fun" of the display face with professional legibility. 
*   **Hierarchy as Identity:** We use extreme scale shifts. A `display-lg` headline paired with a `label-md` metadata tag creates a high-contrast, editorial tension that feels "premium-fun."

## 4. Elevation & Depth: Tonal Layering
We do not use generic shadows. We use **Ambient Chromatic Depth**.

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-lowest` card on a `surface-container-high` background. The natural contrast creates a crisp "lift."
*   **Ambient Shadows:** When a shadow is non-negotiable (e.g., a floating "Add to Cart" button), the shadow color must be a tinted version of `on-surface` (#4d212a) at 6% opacity with a blur of 40px. Never use pure grey.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke, use `outline-variant` at 20% opacity. It should be felt, not seen.

## 5. Components

### Buttons
*   **Primary:** `primary` background, `on-primary` text. Shape: `full` roundedness (Pill shape). No shadow; use a subtle `primary-container` bottom-aligned inner glow for a "3D" tactile feel.
*   **Secondary:** `secondary` background (#0846ed) for that "Electric Blue" pop. Use for social actions.

### Cards & Lists
*   **Forbid Dividers:** Use `surface-container-low` background shifts or `1.5rem` (md) vertical white space to separate list items. 
*   **Image Treatments:** Biscuit imagery should "break out" of the card container using negative margins to create a 3D, overlapping effect.

### Interactive Chips
*   **Filter Chips:** Use `secondary-container` with `on-secondary-container` text. When selected, shift to `secondary` with a slight `lg` (2rem) rounded corner.

### Input Fields
*   **Styling:** Use `surface-container-highest` as the background. No border. On focus, the background stays the same, but the `outline` token appears at 100% opacity.

### Featured Component: "The Flavor Carousel"
A custom component for this brand. A horizontal scroll of large-scale biscuit photography where the `background` color of the entire section dynamically shifts to the `tertiary_container` (Sunny Yellow) based on the active product.

## 6. Do’s and Don’ts

### Do
*   **Do** lean into the `lg` and `xl` roundedness tokens. This is a biscuit brand—nothing should feel sharp or "corporate."
*   **Do** use asymmetrical margins. A hero image aligned to the right should have text offset to the left with a generous 10% horizontal gutter.
*   **Do** use the "Electric Blue" (`secondary`) as a high-contrast accent for interactive states to guide the eye.

### Don’t
*   **Don’t** use a 100% black (#000000) for text. Always use `on-surface` (#4d212a) to maintain the warm, "bready" undertone of the palette.
*   **Don’t** use standard 8px grids for layout. Use a "Fluid Spacing" approach where padding is defined by the `roundedness` scale to ensure visual harmony.
*   **Don’t** use "heritage" elements like ribbons, crests, or serif fonts. If it looks like it belongs in a Victorian bakery, delete it.