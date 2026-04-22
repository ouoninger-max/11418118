---
name: Coastal Hearth & Harvest
colors:
  surface: '#f4fafd'
  surface-dim: '#d4dbdd'
  surface-bright: '#f4fafd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef5f7'
  surface-container: '#e8eff1'
  surface-container-high: '#e2e9ec'
  surface-container-highest: '#dde4e6'
  on-surface: '#161d1f'
  on-surface-variant: '#424750'
  inverse-surface: '#2b3234'
  inverse-on-surface: '#ebf2f4'
  outline: '#727781'
  outline-variant: '#c2c6d1'
  surface-tint: '#27609d'
  primary: '#003461'
  on-primary: '#ffffff'
  primary-container: '#004b87'
  on-primary-container: '#8abcff'
  inverse-primary: '#a3c9ff'
  secondary: '#645e4f'
  on-secondary: '#ffffff'
  secondary-container: '#e8dfcc'
  on-secondary-container: '#696253'
  tertiary: '#611b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#872a00'
  on-tertiary-container: '#ffa282'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d3e4ff'
  primary-fixed-dim: '#a3c9ff'
  on-primary-fixed: '#001c38'
  on-primary-fixed-variant: '#004882'
  secondary-fixed: '#ebe1cf'
  secondary-fixed-dim: '#cfc6b3'
  on-secondary-fixed: '#1f1b10'
  on-secondary-fixed-variant: '#4c4638'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59c'
  on-tertiary-fixed: '#380c00'
  on-tertiary-fixed-variant: '#822800'
  background: '#f4fafd'
  on-background: '#161d1f'
  surface-variant: '#dde4e6'
typography:
  headline-xl:
    fontFamily: beVietnamPro
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: beVietnamPro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: beVietnamPro
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: beVietnamPro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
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
  gutter: 24px
  margin: 32px
---

## Brand & Style

The visual identity of this design system centers on the intersection of rugged coastal life and modern hospitality. It evokes the feeling of a sun-drenched Taiwanese harbor: honest, hardworking, and deeply connected to the sea. The emotional response is one of trust and freshness—as if the user is stepping into a clean, well-organized specialty market by the docks.

The design style is **Tactile Minimalism**. It maintains the high-end clarity of a modern digital experience while introducing subtle organic textures. By balancing whitespace with physical metaphors—such as shell-like curves and net-inspired grids—the UI feels grounded and artisanal rather than corporate.

## Colors

The palette is derived directly from the Taiwanese coastline. 
- **Deep Ocean Blue** serves as the primary anchor, used for headers, primary actions, and brand-heavy moments. 
- **Sandy Beige** provides a warm, rustic alternative to pure white, serving as the main background color to reduce eye strain and enhance the "coastal" atmosphere. 
- **Coral Accents** are used sparingly for highlights, call-to-actions, and notifications to provide a vibrant, organic contrast.
- **Surface Neutrals** utilize a soft slate for text and a "sea-foam" light grey for borders and secondary containers.

## Typography

This design system utilizes **beVietnamPro** for all levels to maintain a cohesive, friendly, and approachable voice. The typeface’s open apertures and contemporary proportions ensure legibility even in busy store environments or mobile browsing. 

Headlines use a tighter letter-spacing and heavier weights to command attention, while body text is given generous line height to maintain the "clean" aspect of the brand’s rustic-clean aesthetic. Label styles are set in uppercase with slight tracking to provide a rhythmic contrast for metadata and categories.

## Layout & Spacing

The layout philosophy follows a **fixed-fluid hybrid grid**. Content is contained within a maximum width of 1280px on desktop to ensure an organized, boutique feel. 

The spacing rhythm is built on an 8px base unit. A 12-column grid is used for desktop layouts, transitioning to a 4-column grid for mobile. Large "coastal" margins (32px minimum) are required to prevent the UI from feeling cramped, reinforcing the clean, airy nature of the design.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** rather than aggressive shadows. Surfaces use subtle shifts in the Beige and Blue palette to denote stacking. 

When depth is necessary (e.g., for modals or floating carts), use **Ambient Shadows**. These should be low-opacity (10%), highly diffused (24px+ blur), and tinted with the Primary Ocean Blue color to prevent the UI from looking "muddy." Subtle 1px borders in a slightly darker shade of the background color are preferred over shadows for standard card elements to maintain a flat, rustic aesthetic.

## Shapes

The shape language reflects the organic nature of shells and smoothed sea glass. A **rounded (0.5rem)** base corner radius is applied to buttons, inputs, and cards. Larger containers, like featured product cards, use **rounded-lg (1rem)** to emphasize their importance. Wave patterns should be used as background masks on section dividers, utilizing a soft, asymmetrical sine wave to avoid a repetitive, mechanical appearance.

## Components

- **Buttons:** Primary buttons are solid Deep Ocean Blue with white text. Secondary buttons use an Ocean Blue outline on Sandy Beige. All buttons should have a generous horizontal padding (2.5x height) to feel substantial and welcoming.
- **Chips:** Used for seafood categories (e.g., "Daily Catch," "Dried Goods"). These use a Coral Accent background with low opacity and high-contrast Coral text.
- **Cards:** Product cards use a Sandy Beige background with a 1px "Sea-foam" border. Images should have a subtle 4px corner radius to nestle within the card frame.
- **Input Fields:** Clean, minimal fields with a 1px border. On focus, the border thickens to 2px in Ocean Blue. Labels are always positioned above the field in the Label-MD typography style.
- **Fishing Net Overlays:** A subtle, low-opacity geometric mesh pattern should be used sparingly as a background decorative element in the footer or header hero sections.
- **Wave Dividers:** Section transitions should use organic wave shapes rather than straight horizontal lines to break up the grid.