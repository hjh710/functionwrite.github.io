---
name: Mad Math Lab
colors:
  surface: '#101415'
  surface-dim: '#101415'
  surface-bright: '#363a3b'
  surface-container-lowest: '#0b0f10'
  surface-container-low: '#191c1e'
  surface-container: '#1d2022'
  surface-container-high: '#272a2c'
  surface-container-highest: '#323537'
  on-surface: '#e0e3e5'
  on-surface-variant: '#bbc9cd'
  inverse-surface: '#e0e3e5'
  inverse-on-surface: '#2d3133'
  outline: '#859397'
  outline-variant: '#3c494c'
  surface-tint: '#2fd9f4'
  primary: '#8aebff'
  on-primary: '#00363e'
  primary-container: '#22d3ee'
  on-primary-container: '#005763'
  inverse-primary: '#006877'
  secondary: '#ddb7ff'
  on-secondary: '#490080'
  secondary-container: '#6f00be'
  on-secondary-container: '#d6a9ff'
  tertiary: '#ffd0e3'
  on-tertiary: '#620040'
  tertiary-container: '#ffa6cf'
  on-tertiary-container: '#8f1e62'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#a2eeff'
  primary-fixed-dim: '#2fd9f4'
  on-primary-fixed: '#001f25'
  on-primary-fixed-variant: '#004e5a'
  secondary-fixed: '#f0dbff'
  secondary-fixed-dim: '#ddb7ff'
  on-secondary-fixed: '#2c0051'
  on-secondary-fixed-variant: '#6900b3'
  tertiary-fixed: '#ffd8e7'
  tertiary-fixed-dim: '#ffafd3'
  on-tertiary-fixed: '#3d0026'
  on-tertiary-fixed-variant: '#85145a'
  background: '#101415'
  on-background: '#e0e3e5'
  surface-variant: '#323537'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 16px
  container-max-width: 1280px
---

## Brand & Style

The design system is built upon the "Mad Math Lab" narrative—a high-energy, experimental environment where precision meets chaos. It targets a developer-centric or data-intensive audience that appreciates technical depth and futuristic aesthetics. 

The visual style is a hybrid of **Glassmorphism** and **High-Contrast Cyberpunk**. It utilizes deep layers of transparency, frosted glass effects, and vibrant neon accents to simulate a digital heads-up display (HUD). Subtle background grid patterns and light-leak blurs reinforce the laboratory atmosphere, creating an interface that feels like a powerful, proprietary research tool.

## Colors

This design system utilizes a "Deep Space" palette characterized by high-luminance accents against a near-black foundation.

- **Background & Surface:** The foundation is built on `#0f172a` (Midnight), with `#1e293b` (Slate-800) used for primary UI containers.
- **Accents:** Neon Cyan (`#22d3ee`) is used for primary actions and "active" states, signifying data flow. Electric Purple (`#a855f7`) serves as the secondary accent for highlights and specialized functions.
- **Utility:** Support for "Experimental Pink" (`#f472b6`) is included for warnings or tertiary categories.
- **Contrast:** Text is kept at high-contrast White (`#f8fafc`) to ensure legibility against dark backgrounds. Use 50-70% opacity for secondary metadata.

## Typography

The typography strategy emphasizes a "geeky" yet professional hierarchy.

- **Headlines:** **Space Grotesk** provides a technical, geometric flair for large headings. Its futuristic letterforms lean into the "Lab" theme.
- **Body:** **Geist** (as a substitute for Pretendard/Modern Sans) offers high legibility and a clean, systematic feel for density-heavy content.
- **Labels & Data:** **JetBrains Mono** is used for all metadata, code snippets, and button labels to reinforce the "Math Lab" Monospace aesthetic.

*Note: For Korean text, map "Geist" to "Pretendard" to maintain the modern, technical weight.*

## Layout & Spacing

The design system employs a **Fluid Grid** model based on a 4px baseline unit. 

- **Desktop:** A 12-column grid with 24px gutters. Content should be contained within a 1280px max-width wrapper, centered.
- **Mobile:** A 4-column grid with 16px margins. 
- **Rhythm:** Use multiples of 4px for all padding and margins (8, 16, 24, 32, 64).
- **Subtle Grids:** Backgrounds should feature a repeating 32px square dot-grid or line-grid pattern in 5% opacity Cyan to simulate graph paper or engineering blueprints.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Luminescence** rather than traditional shadows.

- **Surfaces:** Use `#1e293b` with a 0.5px Cyan border at 20% opacity for primary containers.
- **Glassmorphism:** Overlays (Modals, Popovers) use a background blur of 12px and a semi-transparent fill (`#1e293b` at 70% opacity).
- **Glow:** "Active" or "Focused" elements should emit a soft outer glow (drop-shadow) using the primary color (`#22d3ee`) with a blur radius of 15px and 30% opacity.
- **Depth:** Higher elevation levels are indicated by increasing the brightness of the border and the intensity of the background blur, not by adding dark shadows.

## Shapes

The shape language is **Technical and Crisp**. 

- **Base Radius:** A subtle 0.25rem (4px) corner radius is used for most components to maintain a modern, precise look.
- **Large Components:** Cards and Modals use 0.5rem (8px).
- **Interactivity:** Buttons and Tags maintain the 4px radius; avoid pill shapes to keep the aesthetic feeling "constructed" rather than "soft."
- **Geometric Accents:** Use 45-degree clipped corners (beveled) for high-level decorative elements or specialized header tags to evoke a military/sci-fi hardware feel.

## Components

- **Buttons:** Primary buttons use a solid Neon Cyan fill with JetBrains Mono (Bold) text in Midnight Blue. Secondary buttons are "Ghost" style with a Cyan border and Cyan text.
- **Input Fields:** Dark background (#0f172a) with a 1px Slate border. On focus, the border glows Cyan and a subtle 2% Cyan tint fills the input.
- **Cards:** Utilize the glassmorphic style. 1px border (#ffffff at 10% opacity) and a background blur. For "Mad Math" flair, add a small Monospaced "ID Number" (e.g., [REF-001]) in the top-right corner of cards.
- **Chips/Badges:** Small, rectangular, with a 2px Electric Purple left-border. Use Monospace font for the content.
- **Checkboxes:** Square with a "crosshair" checkmark instead of a standard tick to reinforce the lab/aiming theme.
- **Progress Bars:** Use a striped "hazard" pattern for the fill, alternating between Cyan and a slightly darker Cyan.