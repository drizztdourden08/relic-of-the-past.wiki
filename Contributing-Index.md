<!-- @layer docs @kind doc -->
# Contributing Guide

Thanks for helping improve Relic of the Past. This is the contributor hub; the repo-root
[`CONTRIBUTING.md`](https://github.com/drizztdourden08/relic-of-the-past/blob/master/CONTRIBUTING.md)
is the short version GitHub surfaces, and points here.

> [!IMPORTANT]
> This is an unofficial fan project, not affiliated with Nintendo. Keep ROMs and other
> user-provided game assets out of commits, since they're gitignored and never committed.

## Start here

1. [Build from Source](Contributing-Build-From-Source) needs Node ≥ 24, pnpm 10, `pnpm install`, `pnpm run dev`. The WASM
   core is built on demand by `dev` and `build`; see [Building the WASM Core](Contributing-Building-WASM).
2. [Coding Standards](Contributing-Coding-Standards) sets ≤200 lines/file, arrow functions, exports at end,
   one-thing-per-file, deep folders. ESLint and hooks enforce all of it.
3. Under File Tagging & Analysis, every file carries `@layer`/`@kind`, and `pnpm run analyze`
   gates changed files. Tag a new file with `pnpm run analyze:tag`.
4. Under Plan Format, every implementation plan names its design pattern(s), shows a
   CRUD filetree, the data model in TS, and a flow diagram.

## When your change touches

| Area | Read |
|------|------|
| C / the game core | [Building the WASM Core](Contributing-Building-WASM), [Adding a WASM Function](Contributing-Adding-A-WASM-Function) |
| The boundary between C and JS | [Game Hooks Reference](Hooks-Overview) |
| Renderer and main process (Electron IPC) | [Adding an IPC Channel](Contributing-Adding-An-IPC-Channel), [Electron & IPC](Architecture-Electron-IPC) |
| Architecture / where code goes | [Architecture overview](Architecture-Overview) |
| UI components | [Design System](Contributing-Design-System), [Design Language](Contributing-Design-Language) |
| The in-game HUD, its layouts or its glyphs | [HUD Layouts & Glyph Packs](Contributing-HUD-Layouts) |
| Anything user-visible | run the app and verify; see [Testing](Contributing-Testing) |
| Linux / Android targets | [Testing on a Linux VM & Android emulator](Contributing-Testing-Linux-And-Android) |
| Sharing files or bug reports with other contributors | [The Sanctuary](Contributing-Sanctuary) |

## Before you open a PR

```bash
pnpm run ci   # tsc + eslint + repo analysis
```

- [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, and so on), scoped where helpful.
- Branch from `master`, keep PRs small and focused, and fill out the PR template.
- Update docs in [`docs/`](README) when behavior changes. They're the source of truth and sync to the Wiki.
- For security-sensitive reports, use private disclosure, not a public issue.
