# Implementation Plan: React JS to Strict TypeScript Migration (`FCAI-Visualizer`)

## Overview
Migrate the `birdbox219/FCAI-Visualizer` React codebase from JavaScript (`.js`/`.jsx`) to strict, idiomatic TypeScript (`.ts`/`.tsx`) with **zero runtime or logic changes**. Existing JSDoc annotations (`@typedef`, `@param`, `@returns`, `@type`, `@template`) serve as the primary source of truth for generated interfaces, types, and function signatures, while redundant JSDoc type tags are removed and descriptive TSDoc comments are preserved. Because `npm run verify` already runs `eslint . && tsc && node scripts/i18n-check.mjs && vitest run && vite build`, the migration proceeds incrementally bottom-up with **one PR per phase**.

## Confirmed Decisions
- **PR strategy:** One PR per phase via GitHub MCP Server (`refactor/ts-phase-1-foundations`, `refactor/ts-phase-2-i18n-data-hooks`, etc.).
- **Config scope:** Convert root Vite/Vitest configs (`vite.config.ts`, `vitest.config.ts`) to TypeScript as part of Phase 1 alongside `tsconfig.json` and `eslint.config.js`.
- **Starting point:** Begin at Phase 1 (Task 1).
- **Zero logic or directory-restructuring changes:** Keep existing mid-migration directory paths intact during the TS conversion so diffs remain strictly type-only.
- **Strict typing rules:** Ban `any`; define `interface [ComponentName]Props` (avoid `React.FC` unless `children` requires it); separate type imports with `import type { ... }`; explicitly type `useState`/`useRef`/`useReducer` when needed; use `unknown` + narrowing or `// TODO: Define strict type` when JSDoc is incomplete.
- **Task list target:** `tasks/todo.md`.

## Dependency Graph

```text
Phase 1: Tooling, TS Configs (vite.config.ts, vitest.config.ts) & Pure Foundations
    │
    ├── Phase 2: i18n, Static Data & Custom Hooks
    │       │
    │       ├── Phase 3: Application Engines, Legacy Algorithms, ECharts Utils & Stores
    │       │       │
    │       │       └── Phase 5: Feature Vertical Slices (14 independent modules, parallelizable)
    │       │
    │       └── Phase 4: UI Primitives (6 batches), Shared Chrome, Layout & App Routing
    │               │
    │               └── Phase 5: Feature Vertical Slices
    │
    └── Phase 6: Strictness Lock-In (resolve TODOs, allowJs: false, full verify + smoke-layout)
```

## Task List

### Phase 1: Tooling & Pure Foundations (PR 1)
- [ ] Task 1: Configure `tsconfig.json`, `eslint.config.js`, `src/vite-env.d.ts`, and convert `vite.config.ts` & `vitest.config.ts`
- [ ] Task 2: Migrate `src/domain/algorithms/` core models and tests
- [ ] Task 3: Migrate `src/lib/`, `src/audio/`, and `src/shared/styles/` utilities

### Checkpoint: Phase 1
- [ ] `npm run verify` passes in CI with `.ts`/`.tsx` active alongside `.js`/`.jsx`

### Phase 2: i18n, Data & Hooks (PR 2)
- [ ] Task 4: Migrate `src/i18n/` core modules (`config`, `exists`, `format`, `i18n`, `stepText`)
- [ ] Task 5: Migrate `src/i18n/` React context (`LocaleContext`, `LocaleProvider`)
- [ ] Task 6: Migrate `src/data/` core course & algorithm metadata
- [ ] Task 7: Migrate `src/data/` specialized metadata & implementations
- [ ] Task 8: Migrate `src/hooks/` Batch 1 (`useLang`, `useLocale`, `useT`, `use-mobile`, `useViewportMode`)
- [ ] Task 9: Migrate `src/hooks/` Batch 2 (`use-highlighted-code`, `useSortingEngine`)

### Checkpoint: Phase 2
- [ ] `npm run verify` and `node scripts/i18n-check.mjs` pass

### Phase 3: Application Engines, Utils & Stores (PR 3)
- [ ] Task 10: Migrate `src/application/AlgorithmRegistry` and application tests
- [ ] Task 11: Migrate `src/application/algorithms/` and `src/application/courses/`
- [ ] Task 12: Migrate legacy `src/algorithms/` (`searching/` and `trees/`)
- [ ] Task 13: Migrate `src/utils/` ECharts mappers and heap layout helpers
- [ ] Task 14: Migrate `src/store/` searching and sorting stores + tests

### Checkpoint: Phase 3
- [ ] All algorithm, mapper, and store tests + `npm run verify` pass

### Phase 4: UI Primitives & App Shell (PR 4)
- [ ] Tasks 15–20: Migrate `src/components/ui/` in 6 thematic batches (6 files each)
- [ ] Task 21: Migrate `src/components/shared/` Batch 1 (`classTokens`, `StageCard`, `PlaybackDock`, `IndexedTextStrip`)
- [ ] Task 22: Migrate `src/components/shared/` Batch 2 & `src/shared/components/SvgCameraViewport.tsx`
- [ ] Task 23: Migrate `src/shared/layout/` state & layout helpers + tests
- [ ] Task 24: Migrate `src/shared/layout/` shell components
- [ ] Task 25: Migrate `src/app/` routing, `src/App.tsx`, `src/main.tsx`, and `index.html`

### Checkpoint: Phase 4
- [ ] `npm run verify` and `node scripts/smoke-layout.mjs` pass

### Phase 5: Feature Vertical Slices (PR 5A & PR 5B, parallelizable)
- [ ] Tasks 26–32 (Phase 5A): `home` (+ `About`/`courses`), `sorting` (+ `Sorting.tsx`), `searching` (+ `Searching.tsx`), `compare`, `data-structures`, `graphs`, `hashing`
- [ ] Tasks 33–39 (Phase 5B): `trees`, `suffix`, `algorithm-design`, `scheduling` (+ `components/scheduling`), `compression`, `file-management`, `practice`

### Checkpoint: Phase 5
- [ ] Zero `.js`/`.jsx` files remain under `src/`; `npm run verify` and `scripts/smoke-layout.mjs` pass

### Phase 6: Strictness Lock-In (PR 6)
- [ ] Task 40: Audit and resolve any `// TODO: Define strict type` placeholders
- [ ] Task 41: Convert `src/styles/colorContracts.test.ts`, set `allowJs: false` + `strict: true` in `tsconfig.json`, and run full verification

## Risks and Mitigations
| Risk | Impact | Mitigation |
| --- | --- | --- |
| Incomplete JSDoc in older files | High | Infer strict shapes from usage/tests; use `unknown` + narrowing or `// TODO: Define strict type` (never `any`), then resolve in Task 40. |
| Large feature modules (>5 files) | Med | Split into sub-task A (engine/store/hooks/styles) and sub-task B (components/page/routes). |
| Third-party type mismatches (ECharts, Radix, `i18next`) | Med | Add missing `@types/*` in Task 1 and wrap ECharts mappers with official types. |
| Parallel PRs on `main` | High | Land one PR per phase and rebase cleanly between phases. |
