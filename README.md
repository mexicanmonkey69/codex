# CORK7 — Neo Tokyo

Development repository for **Neo Tokyo**, a Japanese-inspired open-world freestyle ski and snowboard map intended for **Cork7 Restored**.

> **Status:** Starter repository. This is NOT yet a playable Cork7 map or a production deployment.

## Start on Claude Code (web)

1. Open [Claude Code](https://claude.ai/code) and connect your GitHub account.
2. Select the GitHub repository `mexicanmonkey69/codex`.
3. Attach or upload the [Neo Tokyo asset ZIP from ChatGPT](#asset-pack), extract it into the repository, and keep its directory structure. (GitHub does **not** automatically receive files from ChatGPT.)
4. If this repo doesn't contain your actual Cork7 source, import/copy the existing editable Cork7 project first. The 3D preview isn't the playable game.
5. Ask Claude: **Read `CLAUDE.md` and implement the map in Cork7's real engine. Create a preview and test it before deployment.**
6. Have Claude commit its changes, test, and submit a pull request. Only deploy to the existing ChatGPT site once an editor integration is available.

## Asset pack

The accompanying ChatGPT download `CORK7_NEO_TOKYO_ASSETS_AND_CLAUDE_PROMPT.zip` contains 28 original GLB models, 16 textures, 8-district layout, route/elevation diagrams, concept art, starter preview, example map loader and full technical prompt. The ZIP **must be uploaded/extracted into this repository separately**.

Expected after extraction:
```
NEO_TOKYO_CORK7_PACK/
├── art/
├── assets/models/
├── assets/textures/
├── docs/
├── integration/
├── layout/
├── preview/
└── source/
```

## Acceptance criteria

- **Click RIDE → select NEO TOKYO → play actual 3D map** inside the existing Cork7 game.
- Existing rider, camera, carving, tricks, grinding, gondola, score, save behavior and UI remain intact.
- Existing parks continue working.
- Real collision, spawn points, and rail detection across connected zones.
- Browser smoke tests and performance checks before production.
- Preserve the existing live site; do not mistake this GitHub repo for the site's connected deployment source.

## Map districts

Neon Summit · Sakura Village · Skyline District · Neon Plaza · Tokyo Station · Rooftop District · Underground Tokyo · Frozen Harbor

## Notes

- This repository is currently a **Claude development workspace**, not the existing ChatGPT-site codebase.
- Final live integration depends on access to Cork7 Restored's editable project / deploy pipeline.
- Never publish secrets, personal account IDs, or local paths inside game assets.
