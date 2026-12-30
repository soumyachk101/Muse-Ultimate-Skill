---
name: premium_ui_libraries
description: Apply apple.com-level interaction patterns from 9 audited UI libraries (Affect UI, NumberFlow, Magic UI, Liquid Glass, dnd kit, Bezier Easing, Motion, React Bits, Animate UI) to any UI build, redesign, Muse Space rebuild, dashboard, or portfolio. Use with premium_ui_design on every UI task; recreates patterns in vanilla CSS/JS for self-contained spaces, installs packages only in real React projects with a package manager.
---

# Premium UI Libraries (the user)
Adapted 2026-12-30 from Ethan @Ethanm876's X list (2026-12-30), audited live same day. Instruction-only: no package, CLI, MCP, or script from these repos was installed. This skill is the saved reference so the patterns are reused next time without re-researching. Always pair with `premium_ui_design` (tokens, anti-slop floor, layout) and `ui_ux_pro_max`; where they conflict, the user's tokens and no-neon rule win.

## the user's tokens (non-negotiable)
primary #0066cc · primary-focus #0071e3 · primary-on-dark #2997ff · ink/body #1d1d1f · body-muted #cccccc · hairline #e0e0e0 · canvas #ffffff · parchment #f5f5f7 · pearl #fafafc · tiles #272729 / #2a2a2c / #252527 · black #000000. Black/neutral surfaces, one restrained blue accent. **No neon, no glow, no purple/pink AI gradient, no glassmorphism-for-decoration.** Sidebar with counts, fixed full-height with own scroll; copy-ready/actionable items up front; icon-only where asked; one-colour SVG icons, never emoji icons.

## Audit table (checked live 2026-12-30; recheck stars/licence before quoting)
| Library | Repo | Stars | Licence | What it offers | Upstream install | Risk / note |
|---|---|---|---|---|---|---|
| Affect UI | flohoeller/affectui | 3,103 | MIT | Agent UI: tool-call cards, decision inbox, thinking loader, reaction bar, filter menu, empty states; one .tsx file each, styles inside, no Tailwind needed; morphs, staggered reveals, rolling numbers, reduced-motion respected | shadcn CLI registry or copy file; React 19 | Young repo (Oct 2026), Pro items not in repo; MCP server exists — do not connect unasked |
| NumberFlow | barvian/number-flow | 8,255 | MIT | Animated odometer numbers, accessible, React/Vue/Svelte/vanilla | npm package per framework | Small, focused; only for numbers that actually change |
| Magic UI | magicuidesign/magicui | 24,922 | MIT | Animated components/effects copy-paste: marquee, bento, text effects, backgrounds, buttons | shadcn registry copy-paste, Tailwind + Motion | Many effects read as AI slop (sparkles, beams, gradients) — cherry-pick restrained ones only; MCP/skill exists, not connected |
| Liquid Glass React | rdev/liquid-glass-react | 7,248 | MIT | Apple liquid-glass refraction, edge bending, elasticity, chromatic aberration | npm `liquid-glass-react` | Safari/Firefox partial (no displacement); heavy effect, tiny repo (16 commits); glass only where it earns it (floating bar/dock), never whole UI |
| dnd kit | clauderic/dnd-kit | 18,252 | MIT | Drag & drop toolkit: sortable lists/grids, multi-container, keyboard/touch/pointer sensors, ARIA live regions | npm `@dnd-kit/*` packages | Mature; only add drag where reordering is a real user job, always with keyboard alternative |
| Bezier Easing | gre/bezier-easing | 1,873 | MIT | JS cubic-bezier solver matching CSS timing functions | npm `bezier-easing` | Micro-lib; in vanilla spaces just use CSS cubic-bezier directly |
| Motion | motiondivision/motion | 37,879 | MIT (Motion+ paid extras) | Springs, layout transitions, gestures, scroll-linked effects, timelines; React/JS/Vue | npm `motion`, import `motion/react` | The reference for spring values; do not run `npx motion-ai` or connect its MCP unasked; paid Motion+ not needed |
| React Bits | DavidHDev/react-bits | 55,548 | MIT + Commons Clause | 220+ animated components: text animations, cursor/hover, cards/nav/carousels, micro buttons/toggles, backgrounds | shadcn/jsrepo CLI or copy; JS/TS × CSS/Tailwind flavours | Commons Clause: use in products fine, do not sell/redistribute components themselves; backgrounds/particles usually slop for the user — use micro/text patterns sparingly |
| Animate UI | imskyleen/animate-ui | 5,707 | MIT + Commons Clause | Animated drop-in primitives for Radix/Base UI/React Aria (accordion, dialog, toggles, buttons) built with Motion | swap import or `@animate-ui/cli` | Same Commons Clause limit; never run its CLI `animate all` blindly |

## Routing: which pattern for which job
- Counts/stats that change (PR counts, post counts, followers) → NumberFlow pattern: digit rolls, tabular-nums, no layout shift.
- Agent/run/tool-call/status surfaces, decision/approval rows, filter menus, empty states → Affect UI patterns: one-line tool-call card, decision inbox with two quick answers, calm list, staggered reveal.
- Marketing/landing moments only → Magic UI / React Bits restrained picks: marquee, blur-fade reveal, number ticker, subtle border beam in #2997ff at low opacity. Never sparkles, meteors, neon beams, animated gradient text.
- Floating toolbar, dock, sticky pill nav over content → Liquid Glass pattern: backdrop blur + saturate, hairline edge highlight, slight elasticity on press. Fallback must look finished without displacement (Safari/Firefox).
- Reorderable queues/lists (draft queue, pinned items) → dnd kit pattern: drag handle, lift shadow, placeholder gap, keyboard reorder, ARIA announcements.
- Any JS-driven animation timing → Bezier Easing curves below; prefer CSS transitions first.
- Layout changes, shared-element moves, gesture/drag physics, exit animations → Motion spring values below.
- Accordion/dialog/toggle/switch/button micro-interactions → Animate UI pattern: height/opacity morph, thumb slide with spring, icon morph (plus→check, copy→check).

## Spaces rule: recreate, don't install
Muse Spaces/artifacts are self-contained (no package manager). **Never blindly install these packages into a space, never load them from a CDN.** Recreate the pattern in vanilla CSS/JS:
- NumberFlow → per-digit column translateY roll, or count-up with tabular-nums and reserved width.
- Motion springs → CSS `cubic-bezier` approximations below, or WAAPI `element.animate()` with the same easing; FLIP technique for layout moves.
- Liquid Glass → `backdrop-filter: blur(20px) saturate(180%)`, translucent black/white surface, 1px inset highlight `box-shadow: inset 0 1px 0 rgba(255,255,255,.12)`, hairline border. No SVG displacement filters in spaces (perf + Safari).
- dnd kit → Pointer Events drag with transform, placeholder element, Esc cancel, arrow-key reorder on focused handle.
- Magic UI/React Bits effects → rebuild only the specific effect in CSS; if it needs canvas/particles to look right, it is slop for the user — skip it.
Real React project with package manager (portfolio, your private project, your job-search tool site): installing `motion`, `@dnd-kit/*`, NumberFlow, or copy-paste shadcn components is fine after checking bundle cost; keep licence attribution; Commons Clause components never resold/redistributed as a library.

## Easing, timing, springs (the values that make it feel Apple)
- Press feedback: pointer-down `:active { transform: scale(0.97) }`, 100ms. Hover lift max translateY(-1px), never scale cards on hover.
- Enter/exit: 140–240ms, `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out-expo feel). Move/morph: `cubic-bezier(0.65, 0, 0.35, 1)`. Popover/menu: `cubic-bezier(0.16, 1, 0.3, 1)`, 160ms, scale from trigger origin, start scale(0.95)+opacity 0, never scale(0).
- Drawer/sheet: 320–420ms `cubic-bezier(0.32, 0.72, 0, 1)`. Modal: 200ms ease-out, centred, backdrop fade 200ms.
- Stagger: 30–50ms per item, max ~8 items staggered, then rest appear together. List item enter: opacity + translateY(6px), 200ms.
- Springs (Motion values, for React or WAAPI recreation): snappy UI `stiffness 500, damping 40, mass 1`; gentle layout `stiffness 300, damping 35`; bouncy only for rare delight `stiffness 400, damping 25` — never on dashboards. Gesture release carries velocity; interruptible always, never lock input during transition.
- Number roll: 600–900ms ease-out, digits roll in direction of change, commas/suffix static.
- Toggle/switch thumb: 200ms spring-ish `cubic-bezier(0.34, 1.3, 0.64, 1)` (slight overshoot), track colour cross-fades 150ms.
- Copy→check icon morph: 150ms scale(0.8→1) + opacity, revert after 1.6s. This is the copy-ready confirmation the user's tools need.
- Skeleton shimmer: slow 1.6s linear, low contrast; reserve exact space, zero layout shift.
- Frequency rule: 100+/day actions no animation; tens/day minimal; occasional standard; rare may delight. Never animate keyboard actions. `prefers-reduced-motion`: jump to result.

## Apple-level interaction checklist (verify before calling done)
1. Feedback on pointer-down, not release; every tappable thing responds in <100ms.
2. Spatial consistency: things grow from where they were tapped; back reverses the path.
3. One accent (#2997ff on dark / #0066cc on light); status colours only for real state.
4. Hairlines and whitespace group content; no nested cards, no button walls, no decorative chips.
5. Sidebar fixed with counts, own scroll; main pane scrolls separately; mobile sticky blurred top bar.
6. Type: system font, tight display tracking, tabular-nums for counts, sentence-case labels, nothing under 13px above fold.
7. Contrast ≥4.5:1, visible focus ring (#0071e3), full keyboard path, Esc closes overlays.
8. No layout shift: reserved aspect ratios, digit widths, skeleton space.
9. Render and look: desktop + 375px mobile screenshots, scroll test, overflow check, console clean. Invite the user's verdict; never present as settled unasked.

## Anti-slop bans specific to these libraries
No neon/glow/gradient text, no sparkle/beam/meteor/particle backgrounds, no glass on every card, no animated border on static content, no cursor trails, no typewriter hero, no marquee of logos he doesn't have, no fake stats/LIVE dots, no emoji icons. If removing the effect loses nothing, remove it. Premium = restraint + perfect timing, not more effects.

## Sources
- https://github.com/flohoeller/affectui · https://github.com/barvian/number-flow · https://github.com/magicuidesign/magicui · https://github.com/rdev/liquid-glass-react · https://github.com/clauderic/dnd-kit · https://github.com/gre/bezier-easing · https://github.com/motiondivision/motion · https://github.com/DavidHDev/react-bits · https://github.com/imskyleen/animate-ui
- Ethan @Ethanm876 X post 2026-12-30 (list the user sent). Patterns summarised/adapted, no code copied.
