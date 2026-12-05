---
name: Veraniya Luxury Mobile
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434655'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#747686'
  outline-variant: '#c4c5d7'
  surface-tint: '#2151da'
  primary: '#0037b0'
  on-primary: '#ffffff'
  primary-container: '#1d4ed8'
  on-primary-container: '#cad3ff'
  inverse-primary: '#b7c4ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#7f2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#a73400'
  on-tertiary-container: '#ffc9b7'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b7c4ff'
  on-primary-fixed: '#001551'
  on-primary-fixed-variant: '#0039b5'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59c'
  on-tertiary-fixed: '#390c00'
  on-tertiary-fixed-variant: '#832700'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Outfit
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Outfit
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Outfit
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Outfit
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Outfit
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Outfit
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  title-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.06em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

This design system establishes an editorial luxury mobile ecommerce experience for **VERANIYA MOBILE STORE**, tailored for discerning smartphone buyers who value authenticity, craftsmanship, and effortless digital shopping. The interface evokes trust, precision, and quiet prestige—positioning flagship mobile devices as curated luxury objects rather than commodity electronics.

The visual language blends **Minimalism** with **Modern Editorial** sensibilities:
- **Crisp, gallery-like surfaces:** Pure white and soft alabaster backgrounds create generous breathing room around high-resolution device photography.
- **Confident royal accents:** Deep royal blue CTAs and interactive states command attention without visual noise.
- **Tactile elevation:** Softly shadowed product cards and pill-shaped actions invite touch on mobile viewports while maintaining sharp, structured hierarchy on desktop.

## Colors

The palette pairs gallery-grade light neutrals with authoritative royal blue accents and high-contrast charcoal typography.

- **Backgrounds & Surfaces:** Pure crisp white (`#FFFFFF`) serves as the primary surface for elevated product cards, modals, and sticky navigation bars. Soft alabaster (`#F8FAFC`) provides a subtle, calming canvas for page backgrounds and secondary sections.
- **Primary Accent:** Deep Royal Blue (`#1D4ED8`) drives primary actions, active navigation states, and key interactive highlights. Use `#0F34A6` for hover, pressed, and active states to provide clear tactile feedback.
- **Text & Ink:** High-contrast charcoal (`#0F172A`) is used for primary headings, product titles, and PKR pricing. Use muted slate (`#475569`) for secondary descriptions and metadata.
- **Borders & Dividers:** Subtle slate (`#E2E8F0`) defines card boundaries, input outlines, and structural dividers without adding visual weight.

## Typography

The typographic hierarchy pairs **Outfit**—a bold, geometric sans-serif—for editorial headings with **Inter** for crisp UI copy, technical specifications, and pricing.

- **Brand Wordmarks:** Apply `label-md` or `label-sm` in uppercase with wide letter spacing (`0.08em`–`0.12em`) for the **VERANIYA** wordmark, category kickers, and luxury collection labels.
- **PKR Pricing & Numerals:** All Pakistani Rupee (`PKR`) prices, installment breakdowns, and storage capacities must use `font-variant-numeric: tabular-nums` in **Inter** (`title-lg` or `title-md`) so figures align cleanly across product grids and checkout summaries.
- **Responsive Scaling:** Display and large headline roles automatically step down to their `-mobile` counterparts below `768px` to preserve scannability and prevent awkward line wrapping on handheld screens.

## Layout & Spacing

This design system uses a **12-column fluid grid** on desktop and tablet viewports, collapsing to a **4-column fluid grid** on mobile devices. Generous whitespace frames each device, allowing product photography to breathe.

- **Mobile (`< 768px`):** 4-column grid with `1rem` (`16px`) gutters and `1rem` (`16px`) outer margins. Product grids display 2 columns (`2-up`) for scannable browsing, or 1 column for featured flagship launches.
- **Tablet (`768px – 1023px`):** 8-column grid with `1.25rem` (`20px`) gutters and `1.5rem` (`24px`) outer margins. Product grids display 3 columns.
- **Desktop (`>= 1024px`):** 12-column grid with `1.5rem` (`24px`) gutters and `2rem` (`32px`) outer margins, capped at a `1360px` max-width container. Product grids display 4 columns.
- **Rhythm:** Use `space-sm` (`0.5rem`) for tight label-to-value pairs, `space-md` (`1rem`) for internal card padding, and `space-xl` (`2rem`) or multiples thereof for vertical section separation.

## Elevation & Depth

Visual hierarchy relies on a combination of **low-contrast slate outlines** and **soft ambient shadows** to separate interactive product surfaces from the alabaster canvas.

- **Resting Cards:** Product cards sit on pure white (`#FFFFFF`) with a subtle `1px solid #E2E8F0` border and a soft ambient shadow (`0 4px 20px -2px rgba(15, 23, 42, 0.05)`).
- **Hover & Interactive Lift:** On pointer hover, product cards elevate smoothly with a deeper diffused shadow (`0 12px 28px -4px rgba(15, 23, 42, 0.09)`) and a subtle border shift toward `#CBD5E1`.
- **Sticky Navigation & Overlays:** Top headers and sticky mobile checkout bars use `#FFFFFF` at `95%` opacity with a `12px` backdrop blur and a crisp `1px solid #E2E8F0` bottom/top border to maintain separation while scrolling.

## Shapes

The shape language is **Rounded** (`0.5rem` base radius), balancing modern geometric precision with approachable, tactile softness.

- **Cards & Containers:** Product cards and feature panels use `1rem` (`rounded-lg`) corners, while larger promotional banners use `1.5rem` (`rounded-xl`).
- **Inputs & Controls:** Form fields, dropdowns, and variant selectors use `0.5rem` (`rounded`) corners.
- **Pill-Shaped Actions:** Primary royal blue CTAs, quick-add buttons, and status badges use full pill rounding (`9999px`) to create unmistakable, thumb-friendly touch targets.

## Components

- **Buttons:**
  - *Primary CTA:* Pill-shaped (`9999px`), filled with Deep Royal Blue (`#1D4ED8`), white `label-lg` text, minimum height `44px` for mobile touch ergonomics. Transitions to `#0F34A6` on hover/press.
  - *Secondary / Ghost:* Pill-shaped with `#FFFFFF` fill, `1px solid #E2E8F0` border, and `#0F172A` text.
- **Status Badges & Chips:**
  - Pill-shaped (`9999px`) with `label-sm` uppercase text. Use soft alabaster (`#F8FAFC`) with `#0F172A` text for storage/color specs, and tinted royal blue (`#EFF6FF` background, `#1D4ED8` text) for "PTA Approved", "Official Warranty", or "New Arrival" badges.
- **Elevated Product Cards:**
  - Pure white (`#FFFFFF`) surface, `1rem` corner radius, `1px solid #E2E8F0` border, and soft ambient shadow.
  - Contains a centered 4:5 or 1:1 device image container on `#F8FAFC`, followed by brand kicker (`label-sm` uppercase), device title (`title-md`), key spec summary (`body-sm`), and `PKR` price in tabular numerals (`title-lg`).
- **Input Fields:**
  - `44px` height, `0.5rem` corner radius, `#FFFFFF` background, `1px solid #E2E8F0` border. Focus state shifts border to `#1D4ED8` with a `3px` soft royal blue ring (`rgba(29, 78, 216, 0.15)`).
- **Checkboxes & Radio Buttons:**
  - `20px` touch-friendly controls with `1px solid #CBD5E1` borders. Selected states fill with `#1D4ED8` and a crisp white checkmark or inner dot.
- **Lists & Spec Rows:**
  - Clean horizontal rows separated by `1px solid #E2E8F0` dividers, pairing muted slate (`#475569`) labels on the left with `#0F172A` tabular values on the right.
- **Sticky Mobile Checkout Bar:**
  - Fixed bottom bar on mobile viewports displaying the selected device's `PKR` total in tabular numerals alongside a full-height pill-shaped royal blue "Add to Bag" or "Checkout" CTA.