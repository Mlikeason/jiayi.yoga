---
name: Zen Modern Yoga
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#424845'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#727875'
  outline-variant: '#c2c8c4'
  surface-tint: '#4e635a'
  primary: '#4e635a'
  on-primary: '#ffffff'
  primary-container: '#8da399'
  on-primary-container: '#263932'
  inverse-primary: '#b5ccc1'
  secondary: '#6a5d43'
  on-secondary: '#ffffff'
  secondary-container: '#f0debd'
  on-secondary-container: '#6e6147'
  tertiary: '#5c5e63'
  on-tertiary: '#ffffff'
  tertiary-container: '#9c9ea3'
  on-tertiary-container: '#33363a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d1e8dd'
  primary-fixed-dim: '#b5ccc1'
  on-primary-fixed: '#0b1f18'
  on-primary-fixed-variant: '#374b43'
  secondary-fixed: '#f3e0c0'
  secondary-fixed-dim: '#d6c4a5'
  on-secondary-fixed: '#231a06'
  on-secondary-fixed-variant: '#51452d'
  tertiary-fixed: '#e1e2e7'
  tertiary-fixed-dim: '#c4c6cb'
  on-tertiary-fixed: '#191c20'
  on-tertiary-fixed-variant: '#44474b'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Noto Serif
    fontSize: 36px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-padding: 120px
---

## Brand & Style
The design system is built upon the "Zen Modern" philosophy—a fusion of traditional mindfulness and contemporary precision. It is designed to evoke a sense of immediate tranquility, professional reliability, and spatial clarity. 

The target audience ranges from high-net-worth professionals in Singapore seeking private instruction to dedicated practitioners looking for a deeper, more personal practice. The aesthetic utilizes **Minimalism** as its core framework, characterized by expansive whitespace and a focus on "Ma" (the space between things). Subtle **Glassmorphism** is used sparingly to represent the clarity of breath, while **Tactile** soft-focus shadows provide a sense of physical presence and grounding.

## Colors
The palette is inspired by the natural elements of a serene yoga shala. 
- **Sage Green (Primary):** Used for primary actions and brand highlights, symbolizing growth and renewal.
- **Warm Sand (Secondary):** Employed for secondary backgrounds and supportive elements, providing a soft, human warmth.
- **Charcoal (Tertiary/Grounding):** Reserved for typography and structural accents to provide weight and authority.
- **Off-White/Cream (Neutral Surface):** The canvas of the design system. Avoid pure white (#FFFFFF) to prevent eye strain and maintain a premium, organic feel.

## Typography
The typographic hierarchy creates a dialogue between wisdom (Serif) and modern accessibility (Sans-serif). 
- **Noto Serif** is used for all major headlines and pull-quotes. It should be typeset with generous leading to let the words "breathe."
- **Manrope** handles all functional and long-form text. Its balanced proportions ensure readability and a professional, tech-forward tone.
- Use **Label-MD** for navigation and small headers, applying slight letter-spacing to emphasize the premium, curated nature of the brand.

## Layout & Spacing
This design system utilizes a **Fixed Grid** for desktop and a **Fluid Grid** for mobile devices. 
- **Desktop:** A 12-column grid with a 1200px max-width, centered on the viewport. 
- **Spacing Rhythm:** Based on an 8px base unit. Section vertical padding is intentionally large (120px+) to maintain the "Zen" feel and prevent the UI from feeling cluttered.
- **Mobile:** Transition to a 4-column grid. Increase margins to 20px to ensure touch targets and content do not feel cramped against the screen edges.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Ambient Shadows** rather than harsh borders.
- **Surface Levels:** The base level is the Neutral Surface (#F9F7F2). Floating cards or modals use a pure white background with a very soft, diffused shadow (Blur: 30px, Opacity: 4%, Color: Charcoal).
- **Glassmorphism:** For sticky navigation bars or overlays, use a background blur (12px) with a semi-transparent Sage Green or Cream tint to maintain context of the content underneath.
- **Interactions:** On hover, elements should lift slightly using a subtle increase in shadow spread, mimicking a gentle "inhale" of the UI.

## Shapes
Shapes in this design system follow a **Rounded** logic (0.5rem base) to avoid the aggression of sharp corners. 
- **Organic Accents:** While structural elements use the standard roundedness, decorative background elements and image masks should utilize asymmetrical, organic "blob" shapes to mimic natural forms like stones or leaves.
- **Buttons:** Use fully rounded corners (pill-shaped) for primary call-to-actions to emphasize a friendly and welcoming "Mindful" approach.

## Components
- **Buttons:** Primary buttons use a solid Sage Green background with Charcoal text. Secondary buttons use a Charcoal outline with a transparent background. All buttons have a pill-shaped radius.
- **Cards:** Cards should have no border, utilizing a subtle ambient shadow and a slightly different background tint (Sand or White) to differentiate from the main surface.
- **Input Fields:** Use a "warm sand" bottom border or a very light background fill. Focus states should transition the border to Sage Green with a soft outer glow.
- **Chips/Tags:** Used for categorizing yoga styles (e.g., Vinyasa, Yin). These should be small, pill-shaped, with a light Sand fill and Charcoal text.
- **Lists:** Use custom icons for bullets, such as a simple charcoal dot or a minimalist lotus flower, to maintain the brand narrative.
- **Booking Calendar:** A critical component for Jiayi’s practice. It should be minimalist, using Sage Green to indicate available dates and Charcoal for selected states, with plenty of whitespace between date cells.