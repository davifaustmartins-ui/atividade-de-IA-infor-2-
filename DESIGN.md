---
name: Front-End Academy
colors:
  surface: '#f8f9ff'
  surface-dim: '#d0dbed'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dee9fc'
  surface-container-highest: '#d9e3f6'
  on-surface: '#121c2a'
  on-surface-variant: '#444653'
  inverse-surface: '#27313f'
  inverse-on-surface: '#eaf1ff'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#585f6c'
  on-secondary: '#ffffff'
  secondary-container: '#dce2f3'
  on-secondary-container: '#5e6572'
  tertiary: '#003272'
  on-tertiary: '#ffffff'
  tertiary-container: '#00489e'
  on-tertiary-container: '#9cbbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#dce2f3'
  secondary-fixed-dim: '#c0c7d6'
  on-secondary-fixed: '#151c27'
  on-secondary-fixed-variant: '#404754'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#f8f9ff'
  on-background: '#121c2a'
  surface-variant: '#d9e3f6'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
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
    lineHeight: '1.5'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.6'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  container-max: 1280px
---

## Brand & Style

The brand personality for the design system is authoritative yet encouraging, functioning as a premium educational resource for developers. It targets aspiring and professional front-end engineers who value clarity, modern standards, and technical precision.

The design style is **Corporate / Modern** with a strong emphasis on **Minimalism**. The interface relies on generous whitespace to reduce cognitive load during complex learning tasks. It utilizes high-contrast ratios to ensure accessibility and a structured hierarchy that mirrors the logical nature of programming. Visual interest is generated through crisp typography and subtle micro-interactions rather than heavy decorative elements.

## Colors

This color palette is engineered for high legibility and professional appeal. 

- **Primary (#1E40AF):** Used for core navigational elements, primary actions, and branding. It establishes trust and authority.
- **Tertiary/Highlight (#3B82F6):** A more vibrant blue used for secondary actions, links, and progress indicators. It provides a focal point against the deeper primary blue.
- **Neutral/Main Text (#1F2937):** A high-contrast dark gray for optimal body text readability.
- **Secondary (#6B7280):** A muted gray for metadata, placeholder text, and supportive icons.
- **Background (#F3F4F6):** A soft, cool gray used for page backgrounds and container differentiation to reduce eye strain compared to pure white.

## Typography

The typography system uses **Inter** for all UI and prose elements to maintain a modern, systematic feel. It scales from heavy display weights for impact to highly legible body sizes. 

For technical context, **JetBrains Mono** is introduced as a label and code font. This distinction helps students immediately identify syntax, terminal commands, and technical metadata. Line heights are purposefully generous (1.5 to 1.6 for body text) to assist with the reading of long-form educational content.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop to maintain optimal line lengths for reading code and documentation. 

- **Desktop (1280px+):** 12-column grid with 24px gutters and 48px margins.
- **Tablet (768px - 1279px):** 8-column grid with 24px gutters and 32px margins.
- **Mobile (Below 768px):** 4-column grid with 16px gutters and 16px margins.

Spacing follows a strict 4px/8px baseline rhythm. Use `lg` (48px) and `xl` (80px) vertical spacing between major content sections to emphasize the "clean and professional" brand personality.

## Elevation & Depth

This design system uses **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows to maintain a flat, modern aesthetic. 

- **Level 0 (Background):** The primary background color (#F3F4F6).
- **Level 1 (Cards/Surface):** White (#FFFFFF) surfaces with a 1px solid border in a lightened version of the secondary color (#E5E7EB).
- **Level 2 (Hover/Overlay):** A very soft, diffused shadow (0px 4px 12px rgba(0, 0, 0, 0.05)) is applied only during hover states to provide tactile feedback without cluttering the static UI.
- **Interactive Depth:** Buttons use a subtle 1px inset border on the bottom to simulate a very slight physical press when active.

## Shapes

The shape language is **Soft** and disciplined. A 0.25rem (4px) base radius is applied to standard components like input fields and buttons, providing a modern touch without appearing overly "bubbly" or informal. 

Larger containers such as cards or educational modules utilize `rounded-lg` (8px) to create a clear visual distinction between the page structure and the content inside. Code blocks and syntax containers should follow the 8px radius to feel like distinct, contained modules.

## Components

### Buttons
Primary buttons use the Deep Blue (#1E40AF) background with white text. Secondary buttons use a ghost style (transparent background) with a 1px border in Vibrant Blue (#3B82F6). All buttons feature a 200ms ease-in-out transition on hover, shifting the background color slightly darker.

### Input Fields
Inputs feature a white background with a 1px border (#D1D5DB). On focus, the border shifts to Vibrant Blue (#3B82F6) with a 2px "ring" (halo) of the same color at 20% opacity.

### Cards
Cards are the primary container for course modules. They must have a white background, the 1px light border, and `rounded-lg` corners. On hover, the card should lift slightly using the Level 2 shadow.

### Code Blocks
Essential for a front-end site, code blocks use a dark theme (Neutral #1F2937 background) even in the light mode design system. This provides a clear visual break from the educational prose. Use the `code-sm` typography level and 16px internal padding.

### Chips/Tags
Used for indicating technology (e.g., "React", "CSS"). These are small, pill-shaped elements with a light tint of the primary color and a slightly darker text version for contrast.