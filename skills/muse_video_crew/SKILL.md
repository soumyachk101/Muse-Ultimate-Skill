---
name: muse_video_crew
description: Virtual film-crew planning for generated video — script, storyboard, art direction, continuity and anti-AI-slop review before generation. Use for cinematic briefs, multi-shot scenes, launch/teaser planning beyond a single prompt. Adapted 2026-12-30 from LuoJiangYong/muse-video-skill (MIT, 660 stars at check).
---

# Muse Video Crew (the user)
Upstream: 44 benchmark cases, 16 director Style DNAs, 131 craft recipes, 8 crew roles, 4-seat review, scripts/animatic exporters. Adapted instruction-only: no scripts, adapters or gallery tooling installed. Sits above video_prompt_craft (single-prompt craft) and viral_hook_launch_video/explainer_video.

## Workflow (crew passes, one agent wearing each hat in turn)
1. Director: one-line intent, tone, what the viewer must feel; the user's taste locked — dark-but-colourful, very heavy dreamlike glow, negative constraints literal.
2. Writer: beat sheet/script, no twist-bait AI phrasing, dialogue only if asked; silence means no audio track.
3. Storyboard/camera: shot list with lens, movement, screen direction; no axis crossing, no morphing/teleporting — positions honest across cuts.
4. Art/continuity: character sheet identities preserved exactly (hair, clothes, jewellery); paused courtyard gate still applies — named @Abulahab/@QuraysChief/@UmmJamil briefs need the user's explicit decision first.
5. Style reference: name the look in physical terms (lighting, palette, composition, pace), not just a director name, so it does not drift.
6. Review council pass before generating: brand/taste fit, continuity, anti-AI-slop (generic glow, plastic skin, stock composition), feasibility in the target model. Fix on paper first — generation is the expensive step.
7. Compile: hand off to video_prompt_craft six-part prompt per shot, timed beats, copy-ready in one block.
