---
version: alpha
name: Mahesh G
description: A dark, high-contrast personal portfolio with bold editorial typography and a vivid lime accent.
colors:
  primary: "#D2ED98"
  secondary: "#7C845C"
  tertiary: "#1D221D"
  neutral: "#353831"
  surface: "#1D221D"
  background: "#353831"
  on-surface: "#F3F2EB"
  text: "#F3F2EB"
  muted: "#BFC4B6"
  border: "#54594B"
  inverse: "#F3F2EB"
  error: "#E46B6B"
typography:
  headline-display:
    fontFamily: "__Inter_Tight_727f1d"
    fontSize: 280px
    fontWeight: 650
    lineHeight: 336px
    letterSpacing: -18.76px
  headline-xl:
    fontFamily: "__Inter_Tight_727f1d"
    fontSize: 132px
    fontWeight: 500
    lineHeight: 158px
    letterSpacing: -1.47px
  headline-lg:
    fontFamily: "__Inter_Tight_727f1d"
    fontSize: 63px
    fontWeight: 500
    lineHeight: 76px
    letterSpacing: -2.107px
  headline-md:
    fontFamily: "__Inter_Tight_727f1d"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: -1px
  headline-sm:
    fontFamily: "__Inter_Tight_727f1d"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.7px
  body-lg:
    fontFamily: "__Manrope_f524cf"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  body-md:
    fontFamily: "__Manrope_f524cf"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 26.6px
    letterSpacing: 0px
  body-sm:
    fontFamily: "__Manrope_f524cf"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "__Manrope_f524cf"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "__Manrope_f524cf"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: "__Manrope_f524cf"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 20px
  full: 9999px
spacing:
  xs: 4px
  sm: 12px
  md: 22px
  lg: 30px
  xl: 108px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.none}"
    padding: "17px 22px"
    height: "54px"
  button-primary-hover:
    backgroundColor: "{colors.inverse}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.none}"
    padding: "17px 22px"
    height: "54px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.none}"
    padding: "17px 22px"
    height: "54px"
  button-secondary-hover:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.none}"
    padding: "17px 22px"
    height: "54px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: "0px"
  chip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: "6px 10px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.none}"
    padding: "22px"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "14px 16px"
    height: "54px"
---

# Mahesh G

## Overview
This is a dark, editorial portfolio with a strong technical identity and a confident, minimalist tone. It feels modern and ambitious rather than playful, using oversized typography, tight hierarchy, and a single luminous accent to create impact. The layout is spacious and intentional, aimed at recruiters, collaborators, and visitors skimming for skills, experience, and work quality.

## Colors
- **Primary (#D2ED98):** A vivid lime green used as the signature accent for CTAs, status markers, and small highlights. It adds energy against the dark background without feeling neon or aggressive.
- **Background (#353831):** The main page canvas is a deep olive-charcoal that keeps the interface subdued and premium. It supports the dramatic contrast of the headline and makes the accent color pop.
- **Surface (#1D221D):** A darker near-black green used for layered elements and deeper tonal separation. It helps cards, nav items, and subtle UI details sit below the main page field.
- **On-surface / Text (#F3F2EB):** A warm off-white used for primary text, headings, and navigation. It reads softer than pure white, which fits the organic dark palette.
- **Secondary (#7C845C):** A muted olive pulled from the logo and supporting accents. Use it for tertiary emphasis, subtle labels, or decorative tonal contrast.
- **Border (#54594B):** A restrained green-gray used for dividers and hairline separators. It should remain quiet and supportive rather than visually dominant.
- **Muted (#BFC4B6):** A desaturated light green-gray for secondary copy and less important metadata. It preserves readability while reducing hierarchy weight.
- **Error (#E46B6B):** A restrained warm red for validation and destructive states, if needed. It should stay rare so the brand’s lime accent remains the primary signal color.

## Typography
The system relies on two fonts: a condensed editorial display face for headlines and a geometric sans for supporting text and controls. `__Inter_Tight_727f1d` gives the brand its dramatic, compressed, high-impact look in large sizes, while `__Manrope_f524cf` keeps body copy and buttons clean, highly legible, and functional.

Headlines are heavy, large, and tightly tracked, with strong negative spacing that makes the hero feel architectural. The display scale ranges from `headline-display` for the main name lockup down through smaller headline tiers for section titles and callouts.

Body styles are comparatively calm and readable, with moderate line height and no decorative casing. Labels and buttons use bold weights to feel crisp and purposeful, and small uppercase or near-uppercase treatments can be used sparingly for eyebrow text and section metadata.

## Layout
The composition is a wide, fixed-feeling editorial layout with generous outer margins and a large hero zone. Content is left-aligned and stacked with clear vertical separation, while the top navigation stays restrained and centered across the width.

Spacing is driven by a small rhythm: `xs` for tight gaps, `sm` and `md` for text and control spacing, and `lg` plus `xl` for major section breaks. Large sections should breathe heavily, with substantial whitespace around the hero, headlines, and CTA cluster.

Buttons and link groups sit in compact clusters rather than full-width rows. Use padding that feels tactile but disciplined, and preserve clear alignment between eyebrow text, headline, copy, and actions.

## Elevation & Depth
The interface is intentionally flat and tonal rather than shadow-heavy. Depth comes from contrast between the dark background, slightly darker surface layers, and fine horizontal rules instead of strong drop shadows.

Use color value separation and hierarchy, not elevation effects, to distinguish sections. The result should remain calm, modern, and premium, with only the CTA treatment drawing pronounced attention.

## Shapes
The shape language is sharp and architectural. Corners are mostly square, with `rounded.none` used for primary buttons and structured elements to reinforce precision and confidence.

When rounding is needed, keep it minimal and functional, such as pill shapes for chips or subtle softness for inputs. Avoid playful curves; the brand feels strongest when edges remain crisp.

## Components
**Buttons:** Primary buttons use `button-primary` with the lime `primary` background, dark text, bold label styling, and square corners. They should feel like the main action: compact, legible, and visually weighty. Secondary buttons use `button-secondary` as transparent or outlined actions with light text, matching the restrained resume link style. Hover states should shift subtly in tone or contrast rather than introducing motion-heavy effects.

**Links:** Text links and icon links should stay understated, using `button-link` behavior with minimal chrome. Underlines, thin rules, or small icons can indicate action without turning every link into a button.

**Hero treatment:** The main name lockup is the most expressive component in the system. It uses `headline-display` with very tight tracking and extreme scale, so any future hero titles should preserve this sense of compression and impact.

**Cards:** Cards should be flat, dark, and clean, using `card` with no heavy shadow. Keep internal padding generous and align content to the same left edge rhythm seen in the hero and nav.

**Inputs:** Inputs should follow the same square, understated language as buttons, with dark surfaces, light text, and clear focus contrast. Border treatment should be subtle and rely on the accent color or a brighter line only on interaction.

**Chips and tags:** Use `chip` for small metadata labels, skill tags, or filters. They should be compact, rounded, and high-contrast, with the lime accent reserved for key status or emphasis.

**Dividers:** Thin horizontal rules are important structural elements. They should use the border color quietly and span wide enough to organize sections without feeling ornamental.

## Do's and Don'ts
- Do keep the layout spacious and editorial, with large type and restrained clusters of actions.
- Do use the lime accent sparingly for primary CTAs and key highlights.
- Do preserve the dark, olive-leaning background and warm off-white text for the core brand feel.
- Do rely on typography contrast and spacing for hierarchy before adding shadows or decoration.
- Don't introduce bright, saturated secondary colors that compete with the primary lime.
- Don't round every component; the system depends on sharp edges and disciplined geometry.
- Don't use heavy shadows or glossy effects; the design should stay flat and tonal.
- Don't crowd the hero or navigation with too many actions, badges, or ornamental details.