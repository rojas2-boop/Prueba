---
name: Editorial Discount System
colors:
  surface: '#fff8f7'
  surface-dim: '#f1d3d2'
  surface-bright: '#fff8f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff0ef'
  surface-container: '#ffe9e8'
  surface-container-high: '#ffe1e0'
  surface-container-highest: '#f9dcda'
  on-surface: '#271717'
  on-surface-variant: '#5b403f'
  inverse-surface: '#3e2c2b'
  inverse-on-surface: '#ffedeb'
  outline: '#8f6f6e'
  outline-variant: '#e4bebc'
  surface-tint: '#bb152c'
  primary: '#b7102a'
  on-primary: '#ffffff'
  primary-container: '#db313f'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb3b1'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#5a5c5d'
  on-tertiary: '#ffffff'
  tertiary-container: '#737576'
  on-tertiary-container: '#fcfdfe'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3b1'
  on-primary-fixed: '#410007'
  on-primary-fixed-variant: '#92001c'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#fff8f7'
  on-background: '#271717'
  surface-variant: '#f9dcda'
  urgent-red: '#E63946'
  deep-onyx: '#121212'
  muted-silver: '#E5E5E5'
  success-green: '#2D6A4F'
  sale-gold: '#D4AF37'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 34px
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  price-display:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 24px
    letterSpacing: 0.02em
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-margin: 20px
  gutter-grid: 12px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 48px
---

## Brand & Style

The design system is built for a high-fashion discount aggregator in the Colombian market. The brand personality balances the **sophistication of a luxury fashion magazine** with the **high-energy urgency of a flash-sale platform**. 

The chosen style is **Minimalist Editorial with High-Contrast Accents**. It utilizes expansive white space, precise typography, and a "less is more" philosophy to prevent the UI from feeling like a cluttered "bargain bin." This premium framework is punctuated by aggressive, bold visual cues—specifically for price drops and call-to-actions—to drive conversion and communicate immediate value. The goal is to make a 70% discount feel like an exclusive invitation rather than a cheap clearance.

Targeting fashion-conscious consumers in Colombia, the UI evokes trust through structural clarity while maintaining a sense of excitement through vibrant highlights.

## Colors

The color palette is architected to prioritize content and photography.

- **Urgent Red (#E63946):** The primary driver for conversion. It is used sparingly but aggressively for discount percentages, "Price Drop" alerts, and primary "Redeem" buttons.
- **Deep Onyx (#121212):** Used for primary headings and background elements where high-fashion drama is required. It provides a grounded, premium contrast to the red.
- **Muted Silver & Tertiary White:** These neutrals form the "whitespace" of the application, ensuring that the interface remains breathable and that colorful clothing photography remains the focal point.
- **Color Mode:** This design system is natively `light` to emulate the feel of physical fashion catalogs and high-end editorial websites.

## Typography

The typography strategy employs a **Dual-Voice System**:

1.  **The Editorial Voice (Bodoni Moda):** A high-contrast, elegant serif used for main titles, brand names, and section headers. It communicates luxury and fashion authority.
2.  **The Functional Voice (Hanken Grotesk):** A sharp, modern sans-serif used for UI elements, prices, descriptions, and buttons. It ensures maximum legibility at small sizes, crucial for mobile-first discount browsing.

**Key Rules:**
- **Price Hierarchy:** Current discounted prices must use `price-display` in `Urgent Red`. Original prices should use `body-md` with a strikethrough in `muted-silver`.
- **Uppercase Labels:** Use `label-caps` for category tags (e.g., "NUEVA COLECCIÓN") to add a structured, professional feel to the metadata.

## Layout & Spacing

The layout utilizes a **Mobile-Optimized Fluid Grid** focused on vertical scrolling and rhythmic content discovery.

- **Grid Model:** 4-column fluid grid for mobile with 20px outer margins.
- **Vertical Spacing:** Generous 48px gaps between major sections (e.g., "Trending" vs "Your Favorites") to maintain the premium editorial feel.
- **Content Cards:** For product feeds, use a 2-column masonry or standard grid to allow images to be large enough for detail but compact enough for efficient "deal hunting."
- **Touch Targets:** All interactive elements maintain a minimum height of 48px to ensure accessibility for fast-paced browsing on mobile devices.

## Elevation & Depth

This design system avoids heavy drop shadows to stay true to a "flat editorial" aesthetic. Depth is communicated through:

- **Tonal Layers:** Product cards sit on a `#F8F9FA` surface against a `#FFFFFF` background, creating a very subtle distinction without the need for borders.
- **Ambient Shadows:** When shadows are used (specifically for high-priority floating action buttons or "Price Alert" modals), they are ultra-diffused: `0px 10px 30px rgba(0,0,0,0.05)`.
- **Contextual Overlays:** Use a soft 20% black backdrop for modals to keep focus on the information while maintaining visibility of the underlying fashion imagery.

## Shapes

The shape language is **Soft (0.25rem)**. 

While rounded "bubble" UI is popular in apps, this system uses a more architectural, sharp-edged approach to mirror the straight lines of high-fashion layouts. Small 4px corner radii are applied to cards and buttons to prevent the interface from feeling "hostile" while maintaining a sophisticated, crisp profile. Buttons are rectangular with minimal rounding, and product images should have no more than 4px of rounding to look like photos pinned to a board.

## Components

- **Product Cards:** The centerpiece. They must feature a large image ratio (3:4), a "discount badge" in the top-right corner using `Urgent Red`, and a clear price comparison. Shadows are minimal; focus is on the photo.
- **Buttons:** 
    - *Primary (Redeem/Shop):* Solid `Urgent Red` background, white uppercase text, 4px radius. 
    - *Secondary:* Ghost style (Onyx border, transparent background).
- **Price Drop Chips:** Small, high-contrast labels (e.g., "-40%") using the `label-caps` style.
- **Filters:** Horizontal scrolling chips with a `muted-silver` border that turns `onyx` when selected.
- **Price History Graph:** A simplified sparkline used in the Premium plan, rendered in `deep-onyx` to maintain a professional, analytical look.
- **Alert Modals:** Minimalist design with high-contrast typography. The "Activate Alert" button should be the only colorful element.