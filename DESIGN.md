<!-- SEED: re-run /impeccable document once there's code to capture the actual component tokens and interaction patterns. -->

---
name: Regentar
description: Regulatory affairs consulting for Paraguay — authoritative, restrained, conversion-focused.
colors:
  navy: "#1D355E"
  navy-deep: "#0F1F3D"
  navy-ink: "#0A1624"
  orange: "#DB6015"
  orange-deep: "#B84D0F"
  ink: "#0F1822"
  ink-muted: "#5B6978"
  surface: "#FFFFFF"
  surface-tinted: "#F4F6F9"
  border: "#DDE1E8"
typography:
  display:
    fontFamily: "'Josefin Sans', system-ui, sans-serif"
    fontSize: "clamp(2.25rem, 5vw, 3.75rem)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "'Josefin Sans', system-ui, sans-serif"
    fontSize: "clamp(1.5rem, 3vw, 2.25rem)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "'Josefin Sans', system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "normal"
  body:
    fontFamily: "'Josefin Sans', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 300
    lineHeight: 1.65
    letterSpacing: "0.01em"
  label:
    fontFamily: "'Josefin Sans', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.08em"
rounded:
  none: "0"
  sm: "4px"
  md: "8px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "32px"
  lg: "64px"
  xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.orange}"
    textColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    padding: "14px 40px"
  button-primary-hover:
    backgroundColor: "{colors.orange-deep}"
    textColor: "{colors.surface}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.navy}"
    rounded: "{rounded.sm}"
    padding: "13px 39px"
  button-ghost-hover:
    backgroundColor: "{colors.surface-tinted}"
    textColor: "{colors.navy-deep}"
---

# Design System: Regentar

## 1. Overview

**Creative North Star: "The Regulatory Architect"**

Regentar navigates Paraguay's regulatory landscape the way a seasoned architect reads a building code: with deep expertise, total precision, and no wasted gestures. The visual system reflects this. It is controlled and intentional — dark navy authority balanced against clean white space, with a single burnt-orange accent that means business and nothing else. Nothing decorates for decoration's sake.

The design draws from two reference poles: BCG's editorial restraint (type-forward, institutional, confident) and Ocean Conservancy's purposeful clarity (strong color blocks, crisp photography, mission-driven hierarchy). The result is a site that feels like it was built by people who've been doing this for decades — not one that's trying to prove it belongs in the room.

This system explicitly rejects the three traps the brief named: the generic Latin American government portal (heavy, cluttered, decade-stale); the warm-and-friendly small business site (beige, approachable, amateur); and the startup SaaS aesthetic (gradient-heavy, purple-adjacent, impermanent). The tone is formal Spanish, usted-addressed, and earned.

**Key Characteristics:**
- Deep midnight navy as the primary brand surface — carries authority, not coldness
- Burnt orange appears only where it matters: CTAs, active states, key highlights
- Josefin Sans in two weights (600 display / 300 body) — no second typeface
- White and lightly blue-tinted surfaces for reading comfort; no warm creams or beige
- Flat-by-default layout; tonal layering communicates depth, not shadows
- Motion is responsive, not performative — the site breathes, it doesn't dance

## 2. Colors: The Navy and Ember Palette

A restrained two-anchor palette. Navy carries the institution; orange marks the moment.

### Primary
- **Midnight Navy** (`#1D355E`): The brand's dominant surface color. Used for hero backgrounds, section dividers, footer, navigation on scroll, and any block that needs institutional weight. Never used on small UI elements — only at scale, where it can read as confident rather than heavy.
- **Deep Navy** (`#0F1F3D`): The darkened derivative. Hover state for navy backgrounds, overlaid panels, and the darkest text on light surfaces where extra contrast is needed.
- **Navy Ink** (`#0A1624`): Near-black with blue character. Section backgrounds at maximum depth, rarely used.

### Secondary
- **Burnt Orange** (`#DB6015`): The single accent. Used exclusively for: primary CTA buttons, active nav states, hover underlines on key links, step numbers in process sections, and iconographic highlights. Its rarity is the point. If it appears more than twice on any given screen section, reconsider.
- **Deep Ember** (`#B84D0F`): The hover/pressed state of orange. Never used decoratively — only as a state transition.

### Neutral
- **True Ink** (`#0F1822`): Body text on light surfaces. Near-black with a subtle blue undertone that harmonizes with the navy palette without being blue.
- **Muted Ink** (`#5B6978`): Secondary text, captions, meta labels, placeholder text. A blue-gray that reads as neutral but stays on-brand.
- **White** (`#FFFFFF`): Primary reading surface. Content sections, card backgrounds, input fields.
- **Tinted Surface** (`#F4F6F9`): Alternating section backgrounds — barely perceptible blue tint derived from the navy's hue. Distinguishes sections without adding visual noise.
- **Border** (`#DDE1E8`): Dividers, card outlines, input strokes. Light blue-gray; structurally present but visually recessive.

### Named Rules
**The One Ember Rule.** Orange is used on ≤10% of any given screen. A page where the accent appears on every section, every icon, and every heading is a page where the accent means nothing. Reserve it for the moments that convert: the CTA button, the active link, the one number worth highlighting.

**The No Warm Neutral Rule.** All neutrals derive their tint from the navy's blue hue, not from warmth. `#F4F6F9`, not `#FAF8F3`. "Off-white" means blue-cool here — not cream, not paper, not sand. The warm-neutral band is the anti-reference; don't approach it.

## 3. Typography: The Josefin Sans System

**Display / Body Font:** Josefin Sans (600 + 300), Google Fonts, system-ui fallback
**No second typeface.** Contrast comes from weight, size, spacing, and case — not from pairing.

**Character:** Josefin Sans is geometric with a slightly tall x-height and elegant horizontal stroke terminals. At large sizes and heavy weight it reads as architectural — precise, structured, deliberate. At light weight and small size it's quietly readable. The single-family approach keeps the system coherent; the weight contrast (600 vs. 300) is dramatic enough that no serif is needed for hierarchy.

### Hierarchy
- **Display** (600, `clamp(2.25rem, 5vw, 3.75rem)`, line-height 1.05, -0.02em tracking): Hero headings and section anchors. Never more than one per viewport. `text-wrap: balance` required.
- **Headline** (600, `clamp(1.5rem, 3vw, 2.25rem)`, line-height 1.2, -0.01em tracking): Section headings, card titles, modal headers. `text-wrap: balance` required.
- **Title** (600, `1.125rem`, line-height 1.3): Sub-section labels, form group headings, sidebar items.
- **Body** (300, `1rem`, line-height 1.65, +0.01em tracking): All running prose. 65–75ch max line length. The light weight combined with generous leading gives reading rooms to breathe.
- **Label** (600, `0.75rem`, line-height 1.4, +0.08em tracking, UPPERCASE): Navigation items, form labels, tag pills, metadata. Uppercase is used sparingly — only at this scale where it provides structural clarity.

### Named Rules
**The Two-Weight Rule.** The system uses exactly two weights of Josefin Sans: 600 and 300. No 400, no 700, no mixing in a third weight "just this once." The contrast between the two is the typographic system; adding intermediate weights collapses the distinction.

**The No-Serif Rule.** No second typeface is ever introduced for "editorial warmth" or "headline personality." Josefin Sans at 600 is the display font. The temptation to add a serif for authority is the anti-pattern; this system achieves authority through spacing, weight contrast, and color — not font mixing.

## 4. Elevation

This system is flat by default. Surfaces are separated by color and tonal shift, not by shadow. The alternation between `#FFFFFF` and `#F4F6F9` section backgrounds, and between white cards against the navy hero, provides depth without drop shadows.

When elevation is used, it is ambient and minimal — conveying hover state feedback, not dramatic three-dimensionality.

### Shadow Vocabulary
- **Hover lift** (`0 4px 16px rgba(15, 24, 34, 0.10)`): Applied to cards and interactive surfaces on hover only. Subtle, cool-tinted. Not a default rest state — elevation is earned by interaction.
- **Modal backdrop** (`0 8px 40px rgba(15, 24, 34, 0.18)`): For dialogs and floating panels. Still restrained.

### Named Rules
**The Flat-By-Default Rule.** No surface carries a shadow at rest. Shadows appear only in response to hover, focus, or modal state. A page where every card has a drop shadow is a page that looks like a 2018 SaaS dashboard, not a 2026 consulting firm.

## 5. Components

### Buttons
Clean, sharp, weight-forward. Buttons rely on color and padding for click affordance, not on rounded corners or shadow.

- **Shape:** Slightly rounded corners (4px radius, `{rounded.sm}`). Not pill, not square — a controlled curve that reads as precise.
- **Primary:** Orange (`#DB6015`) background, white Josefin Sans 600 label (0.08em tracked, uppercase), 14px × 40px padding. The only orange element that ever sits on white.
- **Primary Hover:** Background shifts to Deep Ember (`#B84D0F`). Subtle `translateY(-1px)` lift. Transition: 150ms ease-out.
- **Ghost / Secondary:** Transparent background, navy (`#1D355E`) border (1.5px), navy text. Used for secondary actions alongside a primary button. Never used alone as a page's main CTA.
- **Ghost Hover:** Background fills to `#F4F6F9` (tinted surface). Border darkens to `#0F1F3D`.
- **Disabled:** 40% opacity, no cursor change.

### Cards / Containers
- **Corner Style:** 8px radius (`{rounded.md}`) for content cards. 4px (`{rounded.sm}`) for compact items (tags, chips).
- **Background:** White (`#FFFFFF`) on tinted-surface sections; `#F4F6F9` on white sections.
- **Shadow Strategy:** None at rest. Hover lift only (see Elevation).
- **Border:** 1px solid `#DDE1E8` (border token). Present but visually quiet.
- **Internal Padding:** 32px (md spacing) standard; 24px for compact card variants.

### Inputs / Fields
- **Style:** White background, 1px `#DDE1E8` border, 8px radius.
- **Placeholder text:** `#5B6978` (muted ink). Must meet 4.5:1 contrast against white — verify; the default browser muted-gray fails here.
- **Focus:** Border shifts to `#1D355E` (navy), no glow ring. Clean and direct.
- **Error:** Border and label turn `#CC2200` (standard error red). Error message below field in 0.875rem body weight.

### Navigation
- **Desktop:** White horizontal bar, Josefin Sans 600 0.75rem uppercase labels, `#0F1822` ink. On scroll, a 1px `#DDE1E8` bottom border appears. Active item: `#DB6015` orange underline (2px, offset 4px below baseline).
- **Mobile:** Off-canvas slide-in. Navy background, white labels, orange active state.

### Service Cards (Signature Component)
The six "rubro" cards are the site's core service communication surface and deserve a defined pattern.
- Card with top image, title (Title weight, navy or ink), body copy (Body weight, muted ink), and a hover reveal of an orange bottom border or icon accent.
- Hover: `translateY(-4px)` lift + hover shadow. Orange accent reveals.
- Cards sit in a `repeat(auto-fit, minmax(280px, 1fr))` grid — no fixed breakpoints.

## 6. Do's and Don'ts

### Do:
- **Do** use `#DB6015` (orange) exclusively for CTAs, active states, and singular highlights. Reserve it; spend it deliberately.
- **Do** derive all neutral tints from the navy's blue hue (`F4F6F9`, `DDE1E8`). If a neutral drifts warm, replace it.
- **Do** use Josefin Sans 600 for all headings and labels; 300 for all body copy. Two weights, always.
- **Do** apply `text-wrap: balance` to all Display and Headline elements.
- **Do** cap body line length at 65–75ch on content sections.
- **Do** use the `#F4F6F9` tinted surface to alternate section backgrounds without adding visual weight.
- **Do** verify 4.5:1 contrast on all body text, placeholder text, and muted labels — especially `#5B6978` on white (it passes; `#8899AA` does not).
- **Do** use `prefers-reduced-motion` — transitions fall back to instant for users who need it.

### Don't:
- **Don't** let the site look like a generic Latin American government portal: no heavy dark blue borders around everything, no cluttered nav with 10 items, no dated table layouts, no serif body text with poor tracking.
- **Don't** use warm neutrals, beige, cream, sand, or paper backgrounds. The anti-reference is the warm-friendly small business site. Warmth lives in the orange accent and photography, not in the background color.
- **Don't** use purple gradients, neon accents, glassmorphism, or hero-metric templates. Startup SaaS aesthetic is an anti-reference.
- **Don't** use `border-left` as a colored accent stripe on cards or callouts. Rewrite with background tints or icon anchors.
- **Don't** use gradient text (`background-clip: text`). A single solid color is always more authoritative.
- **Don't** put the orange on more than 10% of any screen section. One ember is the rule.
- **Don't** introduce a second typeface "for variety." Josefin Sans at two weights is the system.
- **Don't** add drop shadows to cards or sections at rest. Flat is the default; elevation is earned.
- **Don't** use uppercase labels at heading scale — only at label scale (0.75rem). Large uppercase Josefin 600 reads as shouting.
