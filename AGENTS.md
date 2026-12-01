# AGENTS

Instructions for coding agents working in this repository. Explicit user instructions take priority.

## Project facts

- First-person explorer of a procedurally generated voxel wilderness: TypeScript, Vite, three.js r185 (WebGL2 only), nipplejs for touch. Package manager npm. `CONTRIBUTING.md` is the developer reference (architecture, every subsystem, tuning tables); `README.md` is player-facing.
- Commands:
  - `npm run dev`: dev server at `http://localhost:5170/voxel-world/` (the script's port wins over `vite.config.ts`'s 5175).
  - `npm run typecheck`.
  - `npm run build`: typecheck plus production bundle to `dist/`.
  - `npm run preview`: serves `dist/` on port 5170.
  - There is **no test suite and no format script**. Verification is typecheck, build, and running the app (see Testing below). Format only the files you touch: `npx prettier --write <files>`.
- Layout (`src/`, details in CONTRIBUTING.md "Source layout"): `core/` palette and block registry, RNG and noise, voxel grid, mesher, chunk streamer and voxel shaders, mesh worker; `world/` planner, terrain, props, stamps, vegetation, ground detail, water; `player/` controller, character, drone, fly, pathfinding, dog; `render/` renderer, GPU tiers, lighting, sky, day/night, weather, post-processing, planet bend, first-person camera; `fx/` particles; `ui/` HUD, map, pause, settings, touch controls, bubbles. `main.ts` is the composition root and frame loop. `render/camera.ts` is a legacy third-person rig and isn't imported.
- **The world is a flat, toroidal box**: 768 × 96 × 768 voxels, Y up, one voxel per world unit. Positions wrap with `wrapAxis()` (`world/terrain.ts`); the streamer loads across the seam using ±size ghost positions. The planet curvature is purely visual, a vertex-shader bend (`render/planet.ts`); gameplay never sees it.
- **Generation is deterministic per seed** (`?seed=<word>`) and runs as ordered whole-grid passes: plan → terrain → props → stamps → vegetation. A pass may only read results from passes before it. Each stage, and anything optional or tier-dependent, draws from its own RNG stream (`makeRng(seed ^ …)` from `core/rng.ts`), so retuning one stage doesn't move another's output.
- **The plan is the contract.** `planWorld()` decides where islands, rivers, biomes and sites are; later passes and the map read `plan` instead of re-deriving it.
- **Generation owns the grid.** After `buildWorld()` returns, the CPU grid is read-only; collision, the map, pathfinding and the chunk streamer all read it without invalidation.
- **Blocks:** add them with `registerBlock` (`core/palette.ts`) at the top level of the module that places them, and choose the look through block fields (`pattern`, `topPattern`, `sway`, `grassCap`, `emissive`, …) before writing shader code. Block ids follow module-load order, so never persist them (URLs, saves, caches). The registry is copied into the mesh workers with `serializeBlockRegistry()`.
- **Materials are shared, never cloned per chunk.** Three only re-uploads uniforms when the bound material changes, so per-mesh uniform values don't work; use attributes or a separate material.
- **The look comes from shaders, not textures**: surface patterns in the voxel shader (`core/voxel.ts`), fog, mist, AO, cloud shadow and defocus in the post pass (`render/postfx.ts`). Stock materials are extended with `onBeforeCompile`; bump `customProgramCacheKey` whenever injected GLSL changes.
- **GPU quality comes only from `render/gpu-tier.ts`** (`high`, `mobile-high`, `mid`, `low`, `very-low`). Add a field to `TIER_SETTINGS` rather than branching on GPU or device elsewhere; one code path, features switched by tier values and uniforms. Test with `?tier=`. Keep the detection rules and the tier table in CONTRIBUTING.md in sync with the code.
- **Supported devices** go back about seven years: desktop, laptops with integrated GPUs, phones (e.g. Galaxy S22 Ultra) and iPads. A change that only works on the high tier must be gated by a tier value.
- **Mesh workers:** chunks are meshed in a pool of module workers (`core/voxel-worker.ts`), and finished chunks are added at most `chunkUploadsPerFrame` per frame. Code reachable from the worker (`buildChunkTransferPayload` and what it calls in `core/voxel.ts`, `core/palette.ts`) must not touch the DOM or WebGL.
- **Shader precompile:** `post.precompile()` compiles every program before the first frame. New materials and passes must be in the scene or composer at boot so they get precompiled; `__game.renderer.info.programs.length` must not grow during play, because each new program is a visible hitch.
- **Manual matrices:** `scene.matrixWorldAutoUpdate` is false after startup. Anything that moves calls `updateMatrixWorld()` itself; static meshes set `matrixAutoUpdate = false`.
- **Colours are linear** everywhere; never convert to sRGB before handing a colour to Three.
- **New world materials** include `PLANET_BEND_GLSL` and register their uniforms in `world.allPlanetUnis`, and any distance fade uses the shared near-plane fog (`FOG_NEAR`, `aerialD`).
- **Palette switches** must reach every place that cloned a colour (`settings.onPaletteChange` in `main.ts`).
- Settings persist in localStorage under `VoxelWorld.settings` (`ui/settings.ts`, versioned with `_version`). Add fields with defaults; don't rename or repurpose existing keys.
- Debug hooks: `window.__game`, `window.__fps`; URL params `?seed=`, `?tier=`, `?weather=`, `?capture=1`, `?shadow=` (CONTRIBUTING.md "Debugging & diagnostics").
- `ponytail:` comments mark deliberate simplifications with a known ceiling and their upgrade path. Read them before optimising that code.
- Pushes to `main` deploy to GitHub Pages (`.github/workflows/deploy-pages.yml`), served under the `/voxel-world/` base path.

## Working

- Read the files the user names first, then expand only as far as needed (callers, consumers, the related CONTRIBUTING.md section). Use `rg` and targeted globs; skip `node_modules`, `dist` and lockfiles.
- Make the smallest change that fully solves the task. No unrelated refactors, cleanup, dependency changes or formatting.
- Follow existing conventions and reuse existing helpers before adding new ones (`core/rng.ts` for randomness and noise, `world/veg-detail.ts` `DetailField` for sub-voxel detail, `world/terrain-shape.ts` for heightfield operators). Avoid abstractions for a single use.
- Much of the code is loosely typed (`any`) from its JavaScript origins. Don't add new `any`, `@ts-ignore` or loosened compiler settings to make code compile; tighten types in a module you're working on rather than in bulk.
- Generation code (`world/`, `core/rng.ts`) is hot: it runs over 590k columns at boot. Avoid per-cell allocation, closures and `Math.hypot` in inner loops, and keep each stage's work between yields short.
- Browser code: clean up listeners, observers, timers, workers and GPU resources (`geometry.dispose()`, render targets) when their lifecycle ends. Avoid allocation and DOM queries in the frame loop.
- Guard `localStorage` / `sessionStorage` access; it throws in blocked or private modes.
- Insert names and labels with `textContent`, never raw HTML.
- Don't add, remove or upgrade dependencies unless the task needs it.
- All names, landmarks, art and colour themes are original. Don't copy layouts, names or assets from existing games.

## Comments and docs

- Every TypeScript file opens with a JSDoc header covering its purpose, operations, usage, and important points. Keep it accurate when the file changes.
- Inline comments explain why: non-obvious constraints, invariants, tuned values, and browser or GPU quirks. Never restate what the code plainly does. No diary notes or instructions to agents in source. When you change a tuned number, update its comment.
- When a change invalidates documentation, update it in the same change: technical detail and tuning tables in `CONTRIBUTING.md`, player-facing features and controls in `README.md`.

## Testing and verification

- After a change, run `npm run typecheck`; add `npm run build` for entry-point, worker or build changes.
- **Generation changes must keep worlds identical** unless the task is to change them. Hash `__game.world.grid.data` and `__game.world.heights` for a few seeds before and after, and report any difference.
- **Performance changes:** measure, don't guess. Useful signals are long tasks (`PerformanceObserver` `longtask`), a CPU profile, `renderer.info` draw calls and triangles (set `info.autoReset = false` to count every pass), `renderer.info.programs.length`, and `world.streaming.loadedCount` / `pendingCount`. Wall-clock frame times are noisy on a shared machine; repeat runs before trusting them.
- **Running the app headless:** Playwright works. Headless Chromium uses SwiftShader (detected as `very-low`) unless launched with `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist`; pass `?tier=` for the tier you need and `?capture=1` for screenshots. Playwright's `has_touch` reports `maxTouchPoints = 1`, so iPad detection needs `maxTouchPoints` overridden to 5.
- Visual changes: look at the running app on a desktop viewport and a touch phone in both orientations, at the tiers the change affects.
- If something can't be verified, say exactly what and why. Don't claim it works.

## Safety

- Preserve user changes unrelated to the task. Don't revert code because it differs from what you expected.
- Never commit, push, change branches, rewrite history or delete files unless asked. Pushing to `main` publishes the site.
- Don't bypass hooks or checks (`--no-verify`).
- Never expose secrets. Browser-exposed env values are public.
- Stop dev servers and other background processes you started when you're done with them.

## Reporting

- Be concise. Give the root cause first on failures, and state what was verified and what wasn't.
- Keep post-change summaries short (about five bullets). Reviews, plans and explanations the user asks for can be as long as they need.
