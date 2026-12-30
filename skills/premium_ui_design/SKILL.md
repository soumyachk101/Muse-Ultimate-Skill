# Premium UI Design

Distilled 2026-12-25 from sources the user supplied (summarised, not copied):
emilkowalski/skills, Leonxlnx/taste-skill, nextlevelbuilder/ui-ux-pro-max-skill,
nutlope/hallmark, Chrome Modern Web Guidance, google-gemini/demolab
gemini-frontend-design, vercel-labs/skills, miqdadbadjuber/anti-slop.
Full URLs at the end. Apply on every UI build/redesign, first draft.

## the user's non-negotiables

- Premium Apple/macOS look: black/neutral surfaces, one restrained accent
  (the user's tokens: primary #0066cc, focus #0071e3, primary-on-dark #2997ff,
  ink #1d1d1f, muted #cccccc, hairline #e0e0e0, canvas #ffffff,
  parchment #f5f5f7, pearl #fafafc, tiles #272729/#2a2a2c/#252527,
  black #000000). No neon, no glow, no purple/pink AI gradient — neon
  reads as AI slop and kills the premium feel.
- Sidebar with counts, copy-ready/actionable items up front. Sidebar is
  FIXED in the viewport (full height, position sticky/fixed) with its own
  independent scroll; main content scrolls separately. Never let the
  sidebar scroll away with the page. Mobile: sticky blurred top bar /
  collapsible picker, list scrolls under it.
- Easy access is part of premium: next action in one glance, filters
  combine (e.g. organization + status), counts on every filter.
- Look at the existing asset before replacing it; never downgrade a
  premium asset without checking visually. Fix from the user's specific
  correction, don't redesign on speculation.

## Anti-slop floor (never ship)

- No eyebrow/kicker above every heading, no tracked ALL-CAPS micro-labels,
  no decorative chips/badges, no 01/02 numbering, no one-coloured-word
  headline, no card trios, no nested cards, no button walls, no fake
  stats/telemetry/LIVE dots, no invented facts, no emoji as icons
  (use one-colour SVG icons), no sparkle logo, no hero KPI strip.
- Contrast >= 4.5:1 body text, visible focus states, keyboard works,
  prefers-reduced-motion respected, phone layout never broken/clipped.
  These are floor gates, not polish.
- Copy plain and direct: say what it does. Cut seamless/elevate/
  reimagined, stacked adjectives, manifesto filler.
- Direction before decoration: derive palette/type/layout from the
  subject's real material, not category reflexes (beige+terracotta,
  dark+neon purple). One subject or typographic idea dominates; offer
  and next step clear in 3 seconds.

## Layout

- Dashboards/tools/docs open directly into live content — no marketing
  hero. Hero only when earned (brand/product/portfolio), then full-width,
  <=25 words support, one primary CTA, no 50/50 split template.
- Group with whitespace, 1px hairlines, surface tint — not bordered
  cards inside cards. At most one primary CTA per section; choices use
  segmented control/tabs/radio, not clusters of bordered buttons.
- Responsive check at 375 / 768 / 1024 / 1440. Text, chips, badges
  reflow without clipping; single-line overflow truncates gracefully.
- Scroll affordance: fade/shadow edges only where more content exists;
  sticky headers gain separation (blur/shadow/hairline) when stuck.

## Typography

- Max 2 font families; system font for product UI. tabular-nums for
  counts/prices instead of a third mono font (unless code/terminal tool).
- Max 3 body size steps; differentiate with weight/colour, not invented
  intermediate sizes. Sentence case labels. Body <=65ch, line-height
  ~1.5; display tracking tight (-0.02em to -0.05em), text-wrap balance
  on headings, pretty on body. No text under 13px above the fold.
- Fluid type with clamp where it scales; stable font fallbacks so swap
  doesn't shift layout.

## Colour and surfaces

- Define tokens up front: bg, secondary surface, primary text, muted
  text (AA), one accent; status colours only for genuine state.
- Dark mode respects user preference and themes browser UI
  (color-scheme, scrollbars, form controls, selection).
- Translucent materials (backdrop blur) for sticky bars/sidebars over
  scrolling content; layered soft shadows, no harsh drop shadows.

## Motion (Emil / Apple)

- Feedback on pointer-down, not release: :active scale(0.97), 100ms.
- Frequency decides: 100+/day actions (keyboard, palette) no animation;
  tens/day (hover, list nav) minimal; occasional (modal/drawer/toast)
  standard; rare (onboarding) may delight. Never animate keyboard actions.
- Every animation needs a purpose: spatial consistency, state, feedback,
  preventing jarring change. "Looks cool" + seen often = don't animate.
- Enter/exit ease-out, move/morph ease-in-out, never ease-in, never
  transition: all — name exact properties. 140-240ms, cubic-bezier
  (0.22,1,0.36,1). Animate transform/opacity/clip-path only.
- Nothing appears from scale(0): start scale(0.95)+opacity 0. Popovers
  scale from trigger origin; modals stay centred.
- Gesture UI: 1:1 tracking, interruptible, springs from current value
  with velocity carried through reversal; never lock input in transition.
- Reduced motion: go straight to result.

## Modern web platform (Chrome guidance)

- Prefer native: dialog/popover (light-dismiss, Esc), details/accordion,
  scroll-driven animations, view transitions, anchor positioning for
  tooltips/menus, container queries for cards, :has where it simplifies.
- Skeleton loading reserving space; no layout shift (reserve image/
  embed aspect ratios, font fallbacks).
- Icons crisp at any size, CSS-parameterised, aria-hidden when decorative.
- Tables keep header semantics and stay readable on small screens.

## Process

- Pre-flight: read project tokens/fonts/framework, ask once for real
  material (photos, screenshots, numbers). Nothing invented.
- Build the opening/sidebar first, render and review cold, then rest.
- Verify in a real browser at desktop + mobile widths, scroll the main
  pane and confirm sidebar stays pinned; check console, overflow,
  contrast, focus. Screenshot and look before calling it done; invite
  the user's verdict instead of assuming it landed.
- Review findings as Before / After / Why table, biggest issue first.

## Sources

- https://github.com/emilkowalski/skills
- https://github.com/Leonxlnx/taste-skill
- https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- https://github.com/nutlope/hallmark
- https://developer.chrome.com/docs/modern-web-guidance/guides
- https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design
- https://github.com/vercel-labs/skills (npx skills installer ecosystem)
- https://github.com/miqdadbadjuber/anti-slop
