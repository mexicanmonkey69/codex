# CLAUDE.md — Cork7: Neo Tokyo

You are implementing a **real playable new Cork7 Restored map** called NEO TOKYO. The repository is currently a starter workspace, NOT the original game project.

## Before coding
1. Read README.md, then NEO_TOKYO_CORK7_PACK/docs/CLAUDE_BUILD_PROMPT.md once the ZIP is extracted into this repo.
2. Obtain the **actual editable Cork7 Restored game source**. This repo alone is not the original game. Do not confuse the preview with the working Cork7 engine.
3. Inspect existing park registry, map picker, controls, camera, rider animations, physics, collision, grind scoring, respawn, assets and saved data. Keep all existing maps functional.
4. Use a feature branch; do not overwrite live production.

## Implement
Add a clickable NEO TOKYO card under the current RIDE/park picker, map ID `neo_tokyo`, loading inside the existing engine. Preserve Cork7 styling and controls. Eight districts: Neon Summit, Sakura Village, Skyline District, Neon Plaza, Tokyo Station, Rooftop District, Underground Tokyo, Frozen Harbor. Build connected downhill routes, collision-matched rails, neon-night snow and cherry blossoms, working respawn, gondola, and optional exploration content. Use the supplied GLBs, textures and layout files as starter assets, improving them where necessary.

## Test and deliver
Test playable selection, spawning, movement, tricks, rails, collisions, map switching, old parks, graphics quality and loading errors. Measure performance. Commit a PR with actual gameplay screenshots and build results. Preview first; only deploy to existing ChatGPT site with verified editor access. Never claim production changed without verification. If actual game source or assets are missing, state the blocker and do not fabricate an integration.
