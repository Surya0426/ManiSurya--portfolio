---
name: Neural Gradient
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#8c909f'
  outline-variant: '#424754'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e6a'
  primary-container: '#4d8eff'
  on-primary-container: '#00285d'
  inverse-primary: '#005ac2'
  secondary: '#d0bcff'
  on-secondary: '#3c0091'
  secondary-container: '#571bc1'
  on-secondary-container: '#c4abff'
  tertiary: '#bec6e0'
  on-tertiary: '#283044'
  tertiary-container: '#8990a8'
  on-tertiary-container: '#22293d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#d0bcff'
  on-secondary-fixed: '#23005c'
  on-secondary-fixed-variant: '#5516be'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  display:
    fontFamily: Geist
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  code:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system is engineered for the high-end AI professional. The personality is "Enterprise-Futuristic"—balancing the technical rigor of machine learning with the sleek, polished aesthetic of premium software. It targets a high-stakes audience of technical recruiters and venture capitalists who value both innovation and reliability.

The visual style is **Glassmorphism**, characterized by deep-layered depth, translucency, and light-refracting surfaces. The UI should evoke the feeling of a sophisticated terminal or a luxury heads-up display. High-tech accents are achieved through fine-line strokes and gradient glows rather than heavy textures, ensuring the interface remains lightweight and responsive.

## Colors

The palette is built on a "Deep Space" foundation. The primary background uses a deep charcoal-navy (`#0F172A`), providing a high-contrast base for the electric accents.

- **Primary (Electric Blue):** Used for primary actions, success states, and key data points.
- **Secondary (Violet):** Used for creative highlights, secondary actions, and as a gradient pair with Electric Blue.
- **Gradients:** Use a linear 135-degree gradient from Primary to Secondary for high-impact elements like hero headlines, primary buttons, and active status indicators.
- **Surface Tints:** Use low-opacity versions of the accent colors (5–10%) for glass background blurs to maintain color harmony across layers.

## Typography

The system utilizes **Geist** for its technical, monolinear precision in headlines and UI labels, paired with **Inter** for optimized body readability. 

Headlines use tight letter spacing and heavy weights to command attention. Display text should often utilize the primary-to-secondary gradient to reinforce the brand identity. Labels are set in Geist with slight tracking to evoke a "code-like" or "system-output" feel. Body text remains clean and spacious to ensure technical documentation and case studies are easily digestible.

## Layout & Spacing

This design system uses a 12-column fluid grid for desktop and a single-column stack for mobile. 

- **Grid:** On desktop, use 24px gutters. Content should be centered within a 1280px max-width container.
- **Spacing Rhythm:** All margins and paddings must be multiples of 8px. Use `stack-lg` for section spacing and `stack-md` for component grouping.
- **Safe Areas:** Maintain a minimum 64px horizontal margin on desktop and 20px on mobile to ensure the glass containers don't feel cramped against the viewport edges.
- **Reflow:** On mobile, complex card grids (3 or 4 columns) must reflow into a vertical stack or a horizontally scrollable carousel to maintain legibility.

## Elevation & Depth

Depth is established through **Backdrop Blurs** and **Tonal Layering** rather than traditional black shadows.

1.  **Level 0 (Base):** Deep Navy background (#0F172A).
2.  **Level 1 (Cards):** Surface color at 4% white opacity with a 12px backdrop blur. Border is 1px solid white at 10% opacity.
3.  **Level 2 (Modals/Popovers):** Surface color at 8% white opacity with a 24px backdrop blur. Border is 1px solid white at 20% opacity. Add a subtle 40px spread "glow" shadow using the Primary color at 15% opacity.
4.  **Accents:** Use "Inner Glows" (1px inside strokes) on buttons to give them a glass-etched appearance.

## Shapes

The design system uses a pronounced roundedness to soften the technical aesthetic. 

- **Standard Elements:** Use `rounded-lg` (1rem) for standard inputs and small containers.
- **Primary Containers:** Use `rounded-xl` (1.5rem) for cards and sections.
- **Interactive Elements:** Buttons and tags should utilize a `rounded-full` (pill) or `rounded-xl` shape to feel approachable and modern. 
- **Strokes:** All borders should be 1px or 1.5px. Avoid thick borders which break the glass effect.

## Components

- **Buttons:** Primary buttons use the Electric Blue to Violet gradient. On hover, increase the brightness and add a subtle outer glow. Ghost buttons use a 1px white (15% opacity) border.
- **Glass Cards:** Cards must feature a `backdrop-filter: blur(12px)`. Borders should be "light-reactive"—using a top-left to bottom-right gradient border (white at 20% to white at 0%).
- **Inputs:** Dark backgrounds (nearly black) with a subtle 1px border. On focus, the border transitions to the Primary Blue with a soft outer glow.
- **Timeline:** A vertical 2px line using a dimmed gradient. Timeline nodes are glowing 8px circles.
- **Chips/Tags:** Small, pill-shaped elements with a low-opacity Primary color background (10%) and high-contrast text.
- **Progress Bars/Metrics:** High-contrast bars using the Primary Blue. For AI "confidence" or "skill" metrics, use a subtle pulse animation on the gradient fill.