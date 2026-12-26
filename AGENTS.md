# Paste Image Next

VS Code extension (`gvastethecreator.paste-image-next`). pnpm. TypeScript in `src/`. esbuild writes Node and browser bundles under `dist/`.

## Commands

- Install: `pnpm install`
- Test: `pnpm test`
- Types: `pnpm run check-types`
- Compile: `pnpm run compile`
- Watch: `pnpm run watch`
- Production bundle: `pnpm run package`
- Media from approved raster: `pnpm run render:media`
- Quality: `pnpm run quality`
- VSIX: `pnpm run vsix`

F5 (`Run Extension`) compiles, then opens `test-workspace/`.

## Rules

- Package manager is pnpm. Do not switch to npm or yarn.
- Product UI strings stay English. Operator chat may be Spanish.
- No webviews. Use Command Palette, Quick Pick, Problems, Tree View, or decorations.
- No telemetry. Do not log secrets, clipboard bytes, or document contents.
- Domain logic lives in `src/core/` with no `vscode` import.
- Update the README when public behavior changes.
- Do not commit, push, or rewrite git history unless the user asks.

## Layout

- `src/extension.ts` — paste-provider registration
- `src/pasteProvider.ts` — VS Code paste lifecycle and workspace edit
- `src/core/` — pure logic and tests
- `test/` — desktop, web, and packaged Extension Host suites
- `scripts/` — web-test build, performance, and VSIX inspection
- `test-workspace/` — Extension Host folder
- `docs/adr/` — architecture decisions
