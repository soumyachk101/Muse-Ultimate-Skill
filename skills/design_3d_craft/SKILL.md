# Design & 3D Craft
Adapted 2026-12-30 from @mayorxbt Design/3D category (Three.js/Blender craft-skill patterns). Instruction-only; no install scripts, no external 3D-generation accounts/keys without the user's say-so.
Use for 3D scenes, product shots, interactive viewers, animated explainers.
## Choose lane
- Interactive web: Three.js scene, environment lighting, shadows, camera fly, compressed assets (Draco/KTX2/Meshopt), performance budget, mobile check.
- Photoreal still/reusable asset: Blender headless, PBR materials that survive glTF, GLB export, render check.
- Generated base mesh only from approved tools; retopologise/bake/optimise, never ship raw blob.
## Craft gates
- Silhouette readable, materials PBR not flat colour, lighting deliberate (key/fill/rim), scale/proportions measured against reference.
- Animation: 12 principles, pure function of time where possible, loop cleanly.
- Verify by rendering frames/screenshots and looking, every pass; state what drifted.
- The user's taste: premium restrained product UI around 3D, no neon; generated cinematic scenes dark-but-colourful heavy glow.
