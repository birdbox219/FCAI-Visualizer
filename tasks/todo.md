# Task List: React JS to Strict TypeScript Migration (`FCAI-Visualizer`)

Plan document: `tasks/plan.md`

## Phase 1: Tooling & Pure Foundations (PR 1)

### Task 1: Configure TS tooling and convert `vite.config.ts` & `vitest.config.ts`
- **Description:** Update `tsconfig.json` and `eslint.config.js` for incremental `.ts`/`.tsx` + `.js`/`.jsx` interop, add `src/vite-env.d.ts`, install any missing `@types/*` packages, and convert `vite.config.js` & `vitest.config.js` to `.ts`.
- **Acceptance criteria:**
  - [ ] `tsconfig.json` enables strict checking for `.ts`/`.tsx` while keeping `allowJs: true` during migration.
  - [ ] `vite.config.ts` and `vitest.config.ts` replace their `.js` counterparts cleanly.
  - [ ] `src/vite-env.d.ts` declares Vite client types.
- **Verification:** `npx vitest run` and `npm run verify` pass.
- **Dependencies:** None
- **Files:** `tsconfig.json`, `eslint.config.js`, `src/vite-env.d.ts`, `vite.config.ts`, `vitest.config.ts`
- **Estimated scope:** Medium (5 files)

### Task 2: Migrate `src/domain/algorithms/` core models and tests
- **Description:** Convert `Algorithm.js`, `AlgorithmMetadata.js`, `Step.js`, and `Step.test.js` to strict `.ts` using existing JSDoc annotations.
- **Acceptance criteria:**
  - [ ] Exported `Algorithm`, `AlgorithmMetadata`, and `Step` types with zero `any`.
  - [ ] Redundant JSDoc type tags removed; descriptive TSDoc preserved.
- **Verification:** `npx vitest run src/domain/algorithms/Step.test.ts` and `npm run verify`.
- **Dependencies:** Task 1
- **Files:** `src/domain/algorithms/Algorithm.ts`, `AlgorithmMetadata.ts`, `Step.ts`, `Step.test.ts`
- **Estimated scope:** Medium (4 files)

### Task 3: Migrate `src/lib/`, `src/audio/`, and `src/shared/styles/` utilities
- **Description:** Convert `src/lib/utils.js`, `src/lib/highlighter.jsx`, `src/audio/audioEngine.js`, and `src/shared/styles/vizShell.js` to strict `.ts`/`.tsx`.
- **Acceptance criteria:**
  - [ ] Strict parameter/return types and `import type` with zero `any`.
- **Verification:** `npm run verify`.
- **Dependencies:** Task 1
- **Files:** `src/lib/utils.ts`, `src/lib/highlighter.tsx`, `src/audio/audioEngine.ts`, `src/shared/styles/vizShell.ts`
- **Estimated scope:** Medium (4 files)

### Checkpoint: Phase 1 (PR 1)
- [ ] All tests and `npm run verify` pass in CI
- [ ] Review PR 1 before starting Phase 2

## Phase 2: i18n, Data & Hooks (PR 2)
- [ ] **Task 4 (M):** Migrate `src/i18n/` core (`config.ts`, `exists.ts`, `format.ts`, `i18n.ts`, `stepText.ts`) *(Deps: 1, 2)*
- [ ] **Task 5 (S):** Migrate `src/i18n/LocaleContext.ts` and `LocaleProvider.tsx` *(Deps: 4)*
- [ ] **Task 6 (M):** Migrate `src/data/` core (`courses.ts`, `courses.test.ts`, `algorithmData.ts`, `creators.ts`, `listingFragments.ts`) *(Deps: 2)*
- [ ] **Task 7 (M):** Migrate `src/data/` specialized (`algorithmDesignData.ts`, `schedulingData.ts`, `advancedStructureCode.ts`, `advancedStructureCode.test.ts`, `intervalTreeImplementation.ts`, `treeImplementations.ts`) *(Deps: 6)*
- [ ] **Task 8 (M):** Migrate `src/hooks/` Batch 1 (`useLang.ts`, `useLocale.ts`, `useT.ts`, `use-mobile.ts`, `useViewportMode.ts`) *(Deps: 4, 5)*
- [ ] **Task 9 (S):** Migrate `src/hooks/` Batch 2 (`use-highlighted-code.ts`, `useSortingEngine.ts`) *(Deps: 2, 3, 8)*
- [ ] **Checkpoint: Phase 2 (PR 2)** — `node scripts/i18n-check.mjs`, Vitest, and `npm run verify` pass.

## Phase 3: Application Engines, Utils & Stores (PR 3)
- [ ] **Task 10 (S):** Migrate `src/application/AlgorithmRegistry.ts`, `AlgorithmRegistry.test.ts`, `stepKeys.test.ts` *(Deps: 2)*
- [ ] **Task 11 (M):** Migrate `src/application/algorithms/` and `src/application/courses/` *(Deps: 10)*
- [ ] **Task 12 (M):** Migrate legacy `src/algorithms/searching/` and `src/algorithms/trees/` *(Deps: 2)*
- [ ] **Task 13 (M):** Migrate `src/utils/` ECharts mappers, `heapTreeLayout.ts`, and `searchingEchartsMapper.test.ts` *(Deps: 2, 11)*
- [ ] **Task 14 (M):** Migrate `src/store/` (`searchingStoreUtils.ts`, `useVisualizerSearchingStore.ts`, `useVisualizerSearchingStore.test.ts`, `useVisualizerSortingStore.ts`) *(Deps: 10, 11)*
- [ ] **Checkpoint: Phase 3 (PR 3)** — All algorithm/mapper/store tests and `npm run verify` pass.

## Phase 4: UI Primitives & App Shell (PR 4)
- [ ] **Task 15 (M):** `src/components/ui/` Batch 1 — `button`, `button-variants`, `button-group`, `input`, `input-group`, `textarea`
- [ ] **Task 16 (M):** `src/components/ui/` Batch 2 — `checkbox`, `switch`, `select`, `combobox`, `slider`, `field`
- [ ] **Task 17 (M):** `src/components/ui/` Batch 3 — `card`, `accordion`, `tabs`, `separator`, `aspect-ratio`, `scroll-area`
- [ ] **Task 18 (M):** `src/components/ui/` Batch 4 — `breadcrumb`, `sheet`, `sidebar`, `tooltip`, `resizable`, `direction`
- [ ] **Task 19 (M):** `src/components/ui/` Batch 5 — `alert`, `badge`, `progress`, `skeleton`, `spinner`, `sonner`
- [ ] **Task 20 (M):** `src/components/ui/` Batch 6 — `table`, `toggle`, `toggle-group`, `code-block`, `attachment`, `questionnaire`
- [ ] **Task 21 (M):** `src/components/shared/` Batch 1 — `classTokens`, `StageCard`, `PlaybackDock`, `IndexedTextStrip`
- [ ] **Task 22 (M):** `src/components/shared/` Batch 2 (`CodePanel`, `ComplexityPanel`, `AdvancedCodeWorkbench`, `EChartsPanelCanvas`) + `src/shared/components/SvgCameraViewport.tsx`
- [ ] **Task 23 (M):** `src/shared/layout/` state & helpers (`layoutStore`, `treeLayout`, tests, `useSidebarMediaQuery`, `useTheme`)
- [ ] **Task 24 (M):** `src/shared/layout/` components (`Logo`, `LanguageSwitcher`, `Header`, `Sidebar`, `Layout`)
- [ ] **Task 25 (M):** `src/app/` (`routeUtils`, `routes`, `routes.test`), `src/App.tsx`, `src/main.tsx`, `index.html`
- [ ] **Checkpoint: Phase 4 (PR 4)** — `npm run verify` and `node scripts/smoke-layout.mjs` pass.

## Phase 5: Feature Vertical Slices (PR 5A & PR 5B)
- [ ] **Task 26:** `home` + `src/pages/About.tsx` + `src/pages/courses/`
- [ ] **Task 27:** `sorting` + `src/pages/Sorting.tsx`
- [ ] **Task 28:** `searching` + `src/pages/Searching.tsx`
- [ ] **Task 29:** `compare`
- [ ] **Task 30:** `data-structures`
- [ ] **Task 31:** `graphs`
- [ ] **Task 32:** `hashing`
- [ ] **Checkpoint: Phase 5A (PR 5A)** — `npm run verify` green.
- [ ] **Task 33:** `trees`
- [ ] **Task 34:** `suffix`
- [ ] **Task 35:** `algorithm-design`
- [ ] **Task 36:** `scheduling` + `src/components/scheduling/`
- [ ] **Task 37:** `compression`
- [ ] **Task 38:** `file-management`
- [ ] **Task 39:** `practice`
- [ ] **Checkpoint: Phase 5B (PR 5B)** — Zero `.js`/`.jsx` files in `src/`; `npm run verify` and `scripts/smoke-layout.mjs` pass.

## Phase 6: Strictness Lock-In (PR 6)
- [ ] **Task 40 (S–M):** Resolve all `// TODO: Define strict type` placeholders and confirm zero `any` in `src/`.
- [ ] **Task 41 (S):** Convert `src/styles/colorContracts.test.ts`, set `allowJs: false` + `strict: true` in `tsconfig.json`, and run full `npm run verify` + `node scripts/smoke-layout.mjs`.
- [ ] **Checkpoint: Complete** — Final PR reviewed and ready to merge.
