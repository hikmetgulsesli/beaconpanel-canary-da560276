---
name: BeaconPanel Canary
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed01b'
  on-secondary-container: '#6f5900'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#001a42'
  on-tertiary-container: '#3980f4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#ffe083'
  secondary-fixed-dim: '#eec200'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  title-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-caps:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  mono-data:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  container-margin: 24px
---

## Brand & Style

The design system is engineered for high-stakes monitoring and technical oversight. It prioritizes reliability and calm under pressure, evoking the feeling of a modern mission control center. The visual style is **Corporate / Modern** with a lean towards **Technical Minimalism**, focusing on information density without cognitive overload. 

The aesthetic is characterized by precision, utilizing a "Utility-First" philosophy where every pixel serves a functional purpose. Surfaces are clean and muted to allow vibrant status indicators to command immediate attention. The overall atmosphere is professional, stable, and authoritative, designed specifically for expert users who require rapid data synthesis.

## Colors

The palette is anchored by **Deep Navy (#0F172A)** for primary text and core structural elements, ensuring maximum contrast and a sense of groundedness. The primary surface uses a sophisticated **Slate/Light-Gray (#F8FAFC)** to reduce eye strain during long sessions.

**Canary Yellow (#FACC15)** acts as the primary "Alert" and "Attention" accent, used sparingly for active states or critical highlights. **Electric Blue (#3B82F6)** serves as the primary action color for links and interactive buttons. Status indicators follow a strict semantic protocol: Emerald for health, Amber for caution, and Rose for critical failure.

## Typography

This design system utilizes **Inter** for its exceptional legibility in high-density interfaces. To support the technical nature of the product, **JetBrains Mono** is introduced for data-heavy strings, IDs, and timestamps, providing a clear distinction between prose and system data.

Typography is scaled for density; body text defaults to 14px, while 13px is used for secondary metadata. Letter spacing is slightly tightened on headlines for a compact, "engineered" look, while labels use increased tracking and uppercase styling to provide structural hierarchy in complex forms and table headers.

## Layout & Spacing

A strict **4px/8px grid system** governs all spatial relationships. The layout follows a **Fixed-Fluid Hybrid** model: sidebars and utility panels maintain fixed widths (typically 240px or 64px collapsed), while the primary data stage expands fluidly to maximize horizontal real estate for tables and dashboards.

Padding within components (like table cells and inputs) is kept tight (8px horizontal, 4px vertical) to maximize information density. Breakpoints are optimized for desktop-first workflows, with a primary focus on 1440px and 1920px resolutions. On smaller screens, sidebars transition to an overlay model to preserve the integrity of data columns.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** supplemented by subtle **Ambient Shadows**. Instead of dramatic depth, this design system uses "Surface Tiers":
1.  **Level 0 (Background):** Slate-50 (#F8FAFC) — The canvas.
2.  **Level 1 (Cards/Panels):** White (#FFFFFF) — The primary container, featuring a 1px border (#E2E8F0) and a very soft 2px blur shadow.
3.  **Level 2 (Popovers/Modals):** White (#FFFFFF) — Distinct elevation with a 12px blur shadow, 10% opacity navy tint.

Shadows must be neutral and crisp. High-contrast outlines are used for interactive elements like input focus and button hovers to ensure clarity in bright environments.

## Shapes

The shape language is disciplined and geometric. A consistent **4px to 6px corner radius** is applied to all UI elements. This "Soft" rounding maintains a professional, technical edge while feeling more modern and accessible than perfectly sharp corners. 

Buttons, input fields, and status badges use the 4px radius. Larger containers like cards and modals may use the 6px radius to subtly distinguish them from smaller UI components. Status dots and avatars are the only exceptions, utilizing full 100% circular rounding for instant recognition.

## Components

### Data Tables
Tables are the heart of the design system. They feature a 32px row height for high density. Headers use `label-caps` with a subtle gray background. Rows use a 1px bottom border rather than zebra striping to maintain a clean aesthetic.

### Status Badges
Badges are compact with a low-opacity background tint of the status color and a high-contrast label. For example, a "Warning" badge uses a light yellow fill with Deep Navy text.

### Buttons
- **Primary:** Deep Navy fill with White text.
- **Secondary:** White fill with Slate-200 border and Navy text.
- **Action:** Electric Blue for primary call-to-actions within workflows.
- **Ghost:** No fill or border, used for utility actions in toolbars.

### Input Fields
Inputs use a 1px border (#CBD5E1). On focus, the border transitions to Electric Blue with a subtle 2px blue "glow" (outer shadow). Placeholder text is Slate-400.

### Navigation Panels
The side navigation uses a dark theme (#0F172A) even in light mode, creating a strong structural "anchor" on the left side of the screen. Active states are indicated by a 3px Canary Yellow vertical bar on the left edge.