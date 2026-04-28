---
name: Hsinchu North District Food Guide
colors:
  surface: '#fff8f5'
  surface-dim: '#e1d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2ed'
  surface-container: '#f5ece7'
  surface-container-high: '#efe6e2'
  surface-container-highest: '#e9e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#554337'
  inverse-surface: '#34302c'
  inverse-on-surface: '#f8efea'
  outline: '#887365'
  outline-variant: '#dbc2b1'
  surface-tint: '#934b00'
  primary: '#934b00'
  on-primary: '#ffffff'
  primary-container: '#f28c33'
  on-primary-container: '#5f2e00'
  inverse-primary: '#ffb781'
  secondary: '#0061a6'
  on-secondary: '#ffffff'
  secondary-container: '#69affe'
  on-secondary-container: '#004173'
  tertiary: '#486648'
  on-tertiary: '#ffffff'
  tertiary-container: '#8dae8c'
  on-tertiary-container: '#254227'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc4'
  primary-fixed-dim: '#ffb781'
  on-primary-fixed: '#301400'
  on-primary-fixed-variant: '#703800'
  secondary-fixed: '#d2e4ff'
  secondary-fixed-dim: '#a0c9ff'
  on-secondary-fixed: '#001c37'
  on-secondary-fixed-variant: '#00497f'
  tertiary-fixed: '#c9ecc6'
  tertiary-fixed-dim: '#aecfab'
  on-tertiary-fixed: '#04210a'
  on-tertiary-fixed-variant: '#304d32'
  background: '#fff8f5'
  on-background: '#1e1b18'
  surface-variant: '#e9e1dc'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: BeVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: BeVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: WorkSans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: WorkSans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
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
  margin: auto
---

## Brand & Style

The brand personality centers on "Modern Heritage"—a bridge between Hsinchu’s rich culinary traditions and a contemporary, tech-forward urban lifestyle. This design system seeks to evoke the warmth of a local kitchen while maintaining the clarity of a high-end editorial guide. The target audience includes both locals seeking daily inspiration and visitors looking for authentic, trustworthy recommendations.

The visual style is **Minimalist with Tactile accents**. It prioritizes heavy whitespace and clean layouts to allow food photography to shine, while using "wood-tone" neutrals and organic color pops to ground the experience in a physical, appetizing reality. The goal is to feel professional and organized, yet warm and inviting like a well-lit neighborhood bistro.

## Colors

The palette is a sophisticated blend of high-fidelity brand markers and appetizing natural tones. 

- **Primary (Soft Orange):** A warm, citrus-inspired orange used for primary actions, highlights, and icons to stimulate appetite and energy.
- **Secondary (Trust Blue):** Retained from the source identity (#1E73BE) to establish institutional trust and link back to the regional map heritage. Used for links and secondary informational elements.
- **Tertiary (Moss Green):** A desaturated, woody green that evokes freshness and local ingredients.
- **Neutral (Charcoal & Off-white):** We replace pure black with a warm Charcoal (#2D2926) for better readability of Traditional Chinese characters. The off-white (#F6F6F6) provides a soft, paper-like background for secondary containers, reducing eye strain.

## Typography

This design system utilizes a tiered typographic approach to balance modern flair with high legibility for Traditional Chinese characters. 

- **Headlines (Epilogue):** Chosen for its geometric character and distinctive personality. It provides an editorial feel that makes food reviews look premium.
- **Body (BeVietnamPro):** A friendly and contemporary typeface that excels in readability. Its open counters ensure that complex Traditional Chinese strokes remain clear at standard reading sizes.
- **Labels (WorkSans):** Used for navigation, metadata (like price ranges or districts), and buttons. It provides a grounded, functional contrast to the more expressive headline font.

## Layout & Spacing

The layout utilizes a **Fixed Grid** model for desktop (12 columns, 1200px max-width) to maintain a curated, magazine-like structure. On mobile, it transitions to a fluid single-column layout with 20px side margins.

The spacing rhythm is built on an 8px baseline grid to ensure mathematical harmony. We use generous "Extra Large" (80px) vertical padding between major homepage sections to create a sense of breathing room and premium quality, preventing the content from feeling cluttered—a common pitfall for local food directories.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**. Instead of harsh borders, we use subtle depth to separate "discovery" content from the background.

- **Surface Levels:** The main background is white. Secondary content cards use a soft grey (#F6F6F6).
- **Shadows:** We use extra-diffused, low-opacity shadows (Opacity: 4%, Blur: 20px) with a slight warm tint to make food cards appear as if they are resting gently on a wooden table.
- **Depth Interaction:** On hover, cards should subtly lift (increased shadow spread) to provide tactile feedback, emphasizing the "appetizing" and "clickable" nature of the entries.

## Shapes

The shape language is **Rounded**, reflecting a friendly and approachable local guide. 

- **Standard Corners (8px):** Used for input fields and secondary buttons.
- **Large Corners (16px):** Used for food category cards and restaurant image containers to soften the visual impact.
- **Pill Shapes:** Reserved exclusively for status indicators (e.g., "Open Now," "Must Try") and primary navigation chips to create a distinct visual language for interactive metadata.

## Components

### Buttons
Primary buttons use the Primary Orange with white text and a slightly heavier weight. Secondary buttons use the Trust Blue in an "outline" style. All buttons feature a 0.2s transition for hover states.

### Food Cards
The cornerstone of this design system. Cards feature a full-bleed top image, followed by a padded section containing the title (Headline-md), a secondary blue link for the specific North District sub-locality, and a Tertiary Green "Freshness" tag.

### Search & Filters
Input fields should use a 1px border in #A1A1A1, softening to the Primary Orange upon focus. Search bars should be prominent, featuring a subtle ambient shadow to denote their importance as the primary tool for discovery.

### Chips & Tags
Used for cuisine types (e.g., "Rice Noodles," "Traditional"). These use light tinted backgrounds of the Tertiary Green or Secondary Blue with high-contrast text to ensure accessibility without overwhelming the page visually.

### Local Map Integration
A specific component designed for Hsinchu North District navigation. Maps should use a custom-styled "Light" mode with Primary Orange pins to indicate food locations, maintaining the design system's aesthetic consistency.