# Feature: Restore pnpm strictness

## Background

The `set-up-monorepo` feature shipped with `node-linker=hoisted` and `shamefully-hoist=true` in `.npmrc` because Metro (React Native's bundler) couldn't follow pnpm's default isolated layout (`node_modules/.pnpm/<hash>/node_modules/<pkg>`). The fix flattened **every** transitive dependency to the workspace root, which means any package — including `apps/api` and `apps/web` — can now `import` undeclared transitives without an install error. We give up pnpm's strictness benefit workspace-wide for the sake of one app (mobile).

Subsequent web research surfaced a better path: **Expo SDK 54+ added native pnpm-isolated support to `expo/metro-config`'s default resolver.** Since we're on Expo SDK 55, the workaround is no longer needed.

## Goals

- Remove `node-linker=hoisted` and `shamefully-hoist=true` from [.npmrc](../../.npmrc)
- Clean-install (`rm -rf node_modules **/node_modules pnpm-lock.yaml && pnpm install`) and verify everything still works:
  - `pnpm typecheck` clean across all 6 packages
  - `pnpm lint` clean
  - `pnpm test` — all 7 tests pass
  - `pnpm build` — API tsc + Next.js production + Expo export (web/iOS/Android bundles)
  - Live verification: `pnpm dev:api` + `pnpm dev:web` + a real browser hits `localhost:3001` and sees the seeded `userCount` come back via `useQuery`
  - Live verification: `pnpm dev:mobile` opens in iOS simulator (or Expo Go) and renders the same probe
- Run `pnpm dlx expo-doctor` and resolve anything it flags
- If (and only if) NativeWind / `react-native-css-interop` breaks under isolated mode, apply the **minimum** targeted fix from option 2 below — do not fall back to global hoisting
- Add `eslint-plugin-import` with the `import/no-extraneous-dependencies` rule per-package as a belt-and-suspenders strictness layer (catches violations at lint time even if the install ever loosens again):
  - Enforce in `apps/api`, `apps/web`, and all three `packages/*`
  - **Disabled** in `apps/mobile` (Metro intentionally bundles transitive deps from inside `expo-router`/RN — that's their problem, not ours)
- Update [apps/mobile/metro.config.js](../../apps/mobile/metro.config.js) to whatever the SDK-55-native default looks like; remove any pre-existing workarounds that the new resolver makes redundant

## Notes

### What changed in Expo

Per the research:

- **SDK 54** rewrote autolinking to follow Node's resolution algorithm and walk symlinks
- **SDK 55** enables `expo.experiments.autolinkingModuleResolution` by default in monorepos and removed the legacy "fast resolver" flag
- The reference monorepo [byCedric/expo-monorepo-example](https://github.com/byCedric/expo-monorepo-example) ships **no `.npmrc` and no Metro resolver hacks**; only a `pnpm-workspace.yaml` and the default `getDefaultConfig(__dirname)`

### Migration plan (research-derived)

1. Branch `feature/restore-pnpm-strictness`
2. Delete the two hoist lines from `.npmrc` (keep `auto-install-peers`, `strict-peer-dependencies`)
3. Confirm `apps/mobile/metro.config.js` is essentially `getDefaultConfig(__dirname)` plus `withNativeWind` — drop the manual `nodeModulesPaths` / `disableHierarchicalLookup` lines we added defensively, since the default config now handles workspace lookup
4. Make sure `react-native-css-interop` stays declared as a direct dep of `apps/mobile` (already true; it's a known weak link for pnpm-isolated)
5. `rm -rf node_modules apps/*/node_modules packages/*/node_modules pnpm-lock.yaml && pnpm install`
6. Regenerate Prisma client: `pnpm --filter api prisma:generate`
7. `pnpm typecheck && pnpm lint && pnpm test && pnpm build`
8. `pnpm --filter mobile expo start --clear` — verify expo-router boot, NativeWind classes render, reanimated doesn't crash
9. `pnpm dlx expo-doctor` — resolve any flagged issues

### Fallback decision tree

| If this breaks | Apply this fix |
|---|---|
| NativeWind classes don't render or `react-native-css-interop` fails to resolve | Add `public-hoist-pattern[]=react-native-css-interop` to `.npmrc` (one line, targeted; strictness preserved everywhere else) |
| Some other RN package fails | Add it to `public-hoist-pattern[]` — list-based, not blanket |
| Many things break that aren't fixable with a small allowlist | Stop, document the failure, revert. Do not re-enable `shamefully-hoist=true` without a writeup of why option 1 + option 2 both failed |

### Out of scope (do NOT do in this feature)

- Any actual functional changes to apps or packages
- Schema or migration changes
- Switching from `tsx` to a built API runtime (separate concern)
- Restructuring how packages export their TS source (the `.js`-extension question we settled in setup-monorepo)

### Why split from setup-monorepo

- Setup-monorepo is reviewed and 95% complete — folding this in muddies its diff and delays the merge
- This refactor has its own meaningful test surface (clean install, expo-doctor, real-device boot) that warrants a focused PR
- Restoring strictness is a *behavioral* change to the install: future contributors who add a dependency without declaring it will start getting errors they didn't before

### Sources

Research conducted on 2026-05-04. Key references:

- [Work with monorepos — Expo Documentation](https://docs.expo.dev/guides/monorepos/)
- [Expo SDK 55 Changelog](https://expo.dev/changelog/sdk-55)
- [Expo SDK 54 Changelog](https://expo.dev/changelog/sdk-54)
- [byCedric/expo-monorepo-example](https://github.com/byCedric/expo-monorepo-example)
- [pnpm settings: public-hoist-pattern, node-linker](https://pnpm.io/settings)
- [PNPM Support for Expo (expo/expo#24031)](https://github.com/expo/expo/discussions/24031)
- [NativeWind v4 doesn't work as expected with pnpm (#701)](https://github.com/nativewind/nativewind/issues/701)
- [Unable to resolve react-native-css-interop (#894)](https://github.com/nativewind/nativewind/issues/894)

### Alternatives considered (rejected)

| Option | Why rejected |
|---|---|
| `node-linker=hoisted` | Same downside as current — no strictness benefit |
| `@rnx-kit/metro-resolver-symlinks` (custom Metro resolver) | Pre-SDK-54 workaround, now obsolete; reports of breakage on SDK 52+ |
| `dependenciesMeta.injected` | Solves a different problem (workspace symlink semantics), not transitive resolution |

## Definition of Done

- `.npmrc` no longer contains `node-linker=hoisted` or `shamefully-hoist=true`
- A clean install from zero works
- All 7 existing tests still pass; lint and typecheck stay green
- The web app fetches `/health` successfully in a real browser (verified, not just curl)
- The mobile app boots in an iOS simulator and displays the seeded `userCount`
- `eslint-plugin-import`'s `no-extraneous-dependencies` is wired per-package and `pnpm lint` would catch a deliberately-undeclared import in `apps/api` or `packages/*`
- `expo-doctor` reports clean (or any remaining warnings are explicitly documented)
