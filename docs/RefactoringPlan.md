# ts-fsrs Refactoring Plan

## Context

The `fsrs/` package (ts-fsrs v5.3.1) was extracted from a monorepo but still has broken config paths, missing devDependencies, and code quality issues. The architecture is solid (strategy pattern, template method, clean separation of concerns) and should not be restructured. This plan updates dependencies, fixes configuration, and refactors code to comply with modern TypeScript best practices -- all while keeping the public API stable and all 179 tests passing.

The final plan document will also be written to `fsrs/docs/REFACTORING.md`.

---

## Phase 1: Fix Dependencies and Configuration

**Goal:** Make all npm scripts work and fix metadata inconsistencies.

### 1.1 Add missing devDependencies to `package.json`
- `"typescript": "^5.9.0"` -- used by `build:types` script (currently only transitive)
- `"@biomejs/biome": "^1.9.0"` -- used by `check`/`check:fix` scripts
- `"rimraf": "^6.0.0"` -- used by `prebuild`/`predocs` scripts
- `"tsx": "^4.21.0"` -- used by `docs` script

### 1.2 Fix version mismatch
- **`jsr.json`**: change `"version": "5.2.3"` to `"version": "5.3.1"`

### 1.3 Update outdated packages
- `typedoc`: `"0.28.12"` -> `"0.28.18"` (patch, safe)
- Keep `vitest` at `^3.2.4` (v4 requires Vite 8 oxc which has tsconfig issues)

### 1.4 Fix monorepo path remnants
- **`package.json`**: change `"predocs"` from `"rimraf ../../docs"` to `"rimraf ./docs"`
- **`package.json`**: remove `"directory": "packages/fsrs"` from `repository` field
- **`typedoc.ts`** line 12: change `out: '../../docs'` to `out: './docs'`
- **`typedoc.ts`** line 61: change `'../../docs'` to `'./docs'`

### 1.5 Create minimal Biome config
- New file: `biome.json` with linter enabled, 2-space indent, single quotes

### Files modified
- `fsrs/package.json`
- `fsrs/jsr.json`
- `fsrs/typedoc.ts`
- New: `fsrs/biome.json`

### Verification
- `npm install` succeeds
- `npm test` -- 179 tests pass
- `npm run build` -- emits `dist/` with CJS, ESM, UMD, types
- `npm run check` -- biome lint runs

---

## Phase 2: Extract Magic Numbers into Named Constants

**Goal:** Replace hardcoded numeric literals with semantic constants.

### 2.1 Add constants to `src/constant.ts`
```typescript
export const MINUTES_PER_DAY = 1440
export const MS_PER_DAY = 86_400_000
export const MS_PER_MINUTE = 60_000
```

### 2.2 Update consumers
| File | Change |
|------|--------|
| `src/impl/basic_scheduler.ts` (lines 79, 91, 98) | Replace `1440` with `MINUTES_PER_DAY` |
| `src/help.ts` line 74 | Replace `24 * 60 * 60 * 1000` with `MS_PER_DAY` |
| `src/help.ts` line 75 | Replace `60 * 1000` with `MS_PER_MINUTE` |
| `src/help.ts` line 87 | Replace `(24 * 60 * 60 * 1000)` with `MS_PER_DAY` |
| `src/help.ts` line 90 | Replace `(60 * 1000)` with `MS_PER_MINUTE` |
| `src/help.ts` line 236 | Replace `86400000` with `MS_PER_DAY` |
| `src/strategies/learning_steps.ts` line 22 | Replace `1440` with `MINUTES_PER_DAY` |

### Files modified
- `src/constant.ts`
- `src/impl/basic_scheduler.ts`
- `src/help.ts`
- `src/strategies/learning_steps.ts`

### Verification
- `npm test` -- all 179 tests pass (pure rename, zero behavioral change)

---

## Phase 3: Remove Redundant Type Assertions in `reschedule.ts`

**Goal:** Replace angle-bracket type casts with proper TypeScript narrowing.

### 3.1 Remove casts in `src/reschedule.ts`
All these assertions are redundant because the values are already correctly typed:

| Line | Before | After | Reason |
|------|--------|-------|--------|
| 68 | `<State>state === State.New` | `state === State.New` | `state` is already `State` |
| 72 | `<Date>due ?? reviewed` | `due ?? reviewed` | Result is always `Date` |
| 79 | `<Date>reviewed` | `reviewed` | Already `Date` |
| 90 | `<State>card.state` | `card.state` | Already `State` |
| 98 | `<Date>reviewed` | `reviewed` | Already `Date` |
| 102 | `<State>state` | `state` | Already `State` |
| 103 | `<Date>due` | `due` | Narrowed by guard on line 84 |
| 104 | `<Date>reviewed` | `reviewed` | Already `Date` |
| 164 | `<Card>TypeConvert.card(...)` | `TypeConvert.card(...)` | Returns `Card` |

### Files modified
- `src/reschedule.ts`

### Verification
- `npm test` -- all tests pass (no runtime change)
- TypeScript compiler confirms types are correct without casts

---

## Phase 4: Make Console Logging Configurable

**Goal:** Library code should not unconditionally write to stdout/stderr.

### 4.1 Add debug flag to `src/constant.ts`
```typescript
export let FSRS_DEBUG = false
export function setFSRSDebug(enabled: boolean): void {
  FSRS_DEBUG = enabled
}
```

### 4.2 Wrap console calls in `src/default.ts`
- Line 89: `if (FSRS_DEBUG) console.debug(...)`
- Line 104: `if (FSRS_DEBUG) console.debug(...)`
- Line 110: `if (FSRS_DEBUG) console.warn(...)`

### 4.3 Export from `src/index.ts`
- Add `setFSRSDebug` to public API (already re-exports all of `constant.ts`)

### Files modified
- `src/constant.ts`
- `src/default.ts`

### Verification
- `npm test` -- tests that previously triggered console output now run silently
- If any tests assert on console output, update them to call `setFSRSDebug(true)` first

---

## Phase 5: Simplify `TypeConvert.time()` in `convert.ts`

**Goal:** Make date conversion logic clearer without changing behavior.

### 5.1 Reorder and simplify `src/convert.ts` lines 49-71

Current code has a confusing object-type branch with double-parse. Refactor to handle cases in order of frequency:

```typescript
static time(value: unknown): Date {
  if (value instanceof Date) return value
  if (typeof value === 'number') return new Date(value)
  if (typeof value === 'string') {
    const timestamp = Date.parse(value)
    if (!Number.isNaN(timestamp)) return new Date(timestamp)
    throw new Error(`Invalid date:[${value}]`)
  }
  if (typeof value === 'object' && value !== null) {
    const date = new Date(value as never)
    if (!Number.isNaN(date.getTime())) return date
  }
  throw new Error(`Invalid date:[${value}]`)
}
```

### Files modified
- `src/convert.ts`

### Verification
- `npm test` -- all date-related tests pass
- Manually verify edge cases: Date objects, timestamps, ISO strings, date-like objects

---

## Phase 6: Improve Deprecation Documentation

**Goal:** Add migration guidance to all `@deprecated` JSDoc tags.

### 6.1 Update `src/help.ts` deprecation notices
Add "Use X instead" guidance to each Date.prototype extension:
- `scheduler()` -> Use `date_scheduler()`
- `diff()` -> Use `date_diff()`
- `format()` -> Use `formatDate()`
- `dueFormat()` -> Use `show_diff_message()`

### 6.2 Update `src/models.ts` deprecation notices
Add migration guidance for deprecated Card/ReviewLog fields:
- `elapsed_days` -> Compute with `date_diff(review, last_review, 'days')`

### Files modified
- `src/help.ts` (JSDoc only)
- `src/models.ts` (JSDoc only)

### Verification
- No runtime changes; documentation only

---

## Phase 7: Write Refactoring Documentation and Verify

### 7.1 Create `fsrs/docs/REFACTORING.md`
Summary of all changes made, why, and what was deferred to v6.0.0.

### 7.2 Full verification
- `npm test` -- all 179 tests pass
- `npm run build` -- clean build
- `npm run check` -- biome lint passes (fix any new warnings from refactored code)

---

## Risk Assessment

| Phase | Risk | Mitigation |
|-------|------|------------|
| 1 - Dependencies | None (tooling only) | Run all scripts after |
| 2 - Magic numbers | None (pure rename) | Tests catch typos |
| 3 - Type assertions | Low (removing redundant casts) | TypeScript compiler validates |
| 4 - Console logging | Low (default behavior changes to silent) | Update tests if they assert console output |
| 5 - TypeConvert.time | Medium (date parsing edge cases) | Existing test coverage + manual verification |
| 6 - Deprecation docs | None (JSDoc only) | No runtime change |

---

## Files Summary

| File | Phases |
|------|--------|
| `package.json` | 1 |
| `jsr.json` | 1 |
| `typedoc.ts` | 1 |
| `biome.json` (new) | 1 |
| `src/constant.ts` | 2, 4 |
| `src/impl/basic_scheduler.ts` | 2 |
| `src/help.ts` | 2, 6 |
| `src/strategies/learning_steps.ts` | 2 |
| `src/reschedule.ts` | 3 |
| `src/default.ts` | 4 |
| `src/convert.ts` | 5 |
| `src/models.ts` | 6 |
| `docs/REFACTORING.md` (new) | 7 |
