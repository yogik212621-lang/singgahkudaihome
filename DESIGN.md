---
name: Heritage Hearth
colors:
  surface: '#fff8f6'
  surface-dim: '#efd4cd'
  surface-bright: '#fff8f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff1ed'
  surface-container: '#ffe9e4'
  surface-container-high: '#fde2db'
  surface-container-highest: '#f8ddd6'
  on-surface: '#261814'
  on-surface-variant: '#5a413a'
  inverse-surface: '#3d2d28'
  inverse-on-surface: '#ffede8'
  outline: '#8e7068'
  outline-variant: '#e2bfb5'
  surface-tint: '#af3000'
  primary: '#ab2f00'
  on-primary: '#ffffff'
  primary-container: '#d04415'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb59f'
  secondary: '#635d57'
  on-secondary: '#ffffff'
  secondary-container: '#eae1d9'
  on-secondary-container: '#69635d'
  tertiary: '#005da6'
  on-tertiary: '#ffffff'
  tertiary-container: '#0076d0'
  on-tertiary-container: '#fdfcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb59f'
  on-primary-fixed: '#3a0a00'
  on-primary-fixed-variant: '#862300'
  secondary-fixed: '#eae1d9'
  secondary-fixed-dim: '#cdc5be'
  on-secondary-fixed: '#1f1b16'
  on-secondary-fixed-variant: '#4b4640'
  tertiary-fixed: '#d3e3ff'
  tertiary-fixed-dim: '#a3c9ff'
  on-tertiary-fixed: '#001c39'
  on-tertiary-fixed-variant: '#004882'
  background: '#fff8f6'
  on-background: '#261814'
  surface-variant: '#f8ddd6'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system establishes a "Modern Traditional" aesthetic for a South Sumatran culinary experience. It balances the timeless elegance of Indonesian heritage with the clean usability of a contemporary digital product. The personality is warm, authentic, and professional, aiming to evoke the comfort of a family meal served with artisanal care.

The style leverages **Minimalism** as a structural foundation—using generous whitespace and clean layouts—but enriches it with **Tactile** elements. This is achieved through subtle geometric patterns inspired by *Songket* textiles and a palette rooted in earth tones, ensuring the UI feels grounded and inviting rather than clinical.

## Colors

The palette is inspired by the natural materials and ingredients of South Sumatra.

- **Primary (Orange Terakota):** Used for primary actions, branding, and highlighting key culinary offerings. It represents warmth and the traditional clay pottery used in local cooking.
- **Secondary (Cream):** Used for card backgrounds and section flooding to soften the high contrast of pure white, providing a "paper-like" tactile quality.
- **Accent (Hijau Daun):** Used sparingly for "freshness" indicators, vegetarian options, or success states, mirroring the banana leaves used in food presentation.
- **Neutral (Dark Brown):** Replaces pure black for all typography and borders to maintain a soft, organic feel.
- **Background (White):** Ensures the interface remains clean and legible across mobile and web platforms.

## Typography

The typography strategy pairs a high-contrast Serif with a friendly, contemporary Sans-Serif. Note: **Be Vietnam Pro** is used for body copy to provide a warm, approachable feel that complements the Indonesian context better than standard geometric sans-serifs.

- **Playfair Display** is reserved for headlines and titles to convey a sense of history, tradition, and culinary authority.
- **Be Vietnam Pro** handles all functional text, menu descriptions, and labels. Its slightly rounded terminals echo the friendly brand personality.
- Maintain a high contrast ratio between the Dark Brown text and Cream/White backgrounds for optimal legibility.

## Layout & Spacing

The layout follows a **Fluid Grid** system designed to accommodate high-quality food photography and storytelling.

- **Desktop:** 12-column grid with 24px gutters and 64px side margins.
- **Mobile:** 4-column grid with 16px gutters and 16px side margins.
- **Rhythm:** An 8px linear scale is used for all internal spacing. Content sections are separated by `lg` or `xl` spacing to create a sense of breathability and "premium" pacing.
- **Songket Accents:** Subtle horizontal dividers can incorporate a 2px-high repeating geometric *Songket* pattern in a light tint of the Primary color to separate major sections.

## Elevation & Depth

To maintain a "Modern Traditional" feel, depth is achieved through **Tonal Layers** rather than heavy shadows.

- **Surface Levels:** The main background is White. Cards and content containers use the Secondary (Cream) color to create a soft separation.
- **Shadows:** When necessary (e.g., floating action buttons or active card states), use very soft, diffused shadows: `box-shadow: 0 4px 20px rgba(74, 44, 26, 0.08);`. The shadow color is a tint of the Dark Brown text color to keep the palette cohesive.
- **Outlines:** Use 1px solid borders in a lightened version of Dark Brown for input fields and buttons to give them a structured, professional appearance.

## Shapes

The design uses **Rounded** geometry to evoke a friendly, family-oriented atmosphere. 

- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) corner radius.
- **Containers:** Large image containers or featured sections use a 1rem (16px) radius to feel more inviting.
- **Iconography:** Icons should feature rounded caps and corners, avoiding sharp points to stay consistent with the brand's warmth.

## Components

- **Buttons:**
  - **Primary:** Solid Terakota with White text. Bold, 16px padding (top/bottom) and 32px (left/right).
  - **Secondary:** Outline in Dark Brown with Dark Brown text. Use for less critical actions.
- **Cards:**
  - Used for menu items. Background in Cream. Feature high-quality imagery with rounded corners at the top. Price points should be highlighted in Primary Terakota.
- **Chips/Tags:**
  - Used for food categories (e.g., "Pedas", "Favorit"). Use a light tint of Accent Green with Dark Green text for health/freshness, or Light Terakota for spiciness.
- **Input Fields:**
  - Clean, bordered boxes with 8px radius. Floating labels using the Label-MD typography style.
- **Songket Dividers:**
  - Custom horizontal rules that utilize a simplified, vector-based South Sumatran textile pattern to denote transitions between different menu categories.