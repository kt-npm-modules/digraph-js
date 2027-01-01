# @ktarmyshov/digraph-js

## 1.0.8

### Patch Changes

- b644e0d: dependabot: dependency updates for PR #131
- 8ca9de5: dependabot: dependency updates for PR #133
- b81bf20: dependabot: dependency updates for PR #134
- faf17d9: dependabot: dependency updates for PR #135
- 7ac573f: dependabot: dependency updates for PR #136

## 1.0.7

### Patch Changes

- 0e0626e: dependabot: dependency updates for PR #126
- 13d126e: dependabot: dependency updates for PR #128
- 3e2a5af: dependabot: dependency updates for PR #129
- 5ee0365: dependabot: dependency updates for PR #130

## 1.0.6

### Patch Changes

- 1f255ea: dependabot: dependency updates for PR #120
- 72a1dc7: dependabot: dependency updates for PR #122
- 898543b: dependabot: dependency updates for PR #123
- e2a947e: dependabot: dependency updates for PR #124
- 34a2598: dependabot: dependency updates for PR #125

## 1.0.5

### Patch Changes

- d349cba: dependabot: dependency updates for PR #115
- 7058139: dependabot: dependency updates for PR #118
- 06ae148: dependabot: dependency updates for PR #119

## 1.0.4

### Patch Changes

- d6f8015: dependabot: directory '/', update globals
- d6f8015: dependabot: directory '/', update tsx
- d6f8015: dependabot: directory '/', update typescript-eslint
- 13113d6: dependabot: directory '/', update @types/node
- d6f8015: dependabot: directory '/', update eslint
- 13113d6: dependabot: directory '/', update publint
- d6f8015: dependabot: directory '/', update tsx
- d6f8015: dependabot: directory '/', update typescript-eslint
- d6f8015: dependabot: directory '/', update globals
- 2890547: dependabot: directory '/', update @changesets/cli
- 2890547: dependabot: directory '/', update @changesets/cli
- 13113d6: dependabot: directory '/', update @types/node
- 5721bd3: dependabot: directory '/', update @vitest/coverage-v8
- d6f8015: dependabot: directory '/', update eslint
- 13113d6: dependabot: directory '/', update publint
- d6f8015: dependabot: directory '/', update typescript-eslint
- d6f8015: dependabot: directory '/', update vitest
- 13113d6: dependabot: directory '/', update @types/node

## 1.0.3

### Patch Changes

- a95cde7: dependabot: directory '/', update @types/node
- a95cde7: dependabot: directory '/', update eslint
- a95cde7: dependabot: directory '/', update prettier
- a95cde7: dependabot: directory '/', update tsx
- a95cde7: dependabot: directory '/', update typescript-eslint
- e2cd67b: dependabot: directory '/', update @types/node
- e2cd67b: dependabot: directory '/', update @vitest/coverage-v8
- e2cd67b: dependabot: directory '/', update prettier
- e2cd67b: dependabot: directory '/', update tsx
- e2cd67b: dependabot: directory '/', update typescript-eslint
- e2cd67b: dependabot: directory '/', update vitest
- 5ac2c84: dependabot: directory '/', update @changesets/cli
- 5ac2c84: dependabot: directory '/', update eslint
- 5ac2c84: dependabot: directory '/', update tsx
- 5ac2c84: dependabot: directory '/', update typescript-eslint
- 313c8cd: dependabot: directory '/', update prettier
- 313c8cd: dependabot: directory '/', update publint
- 313c8cd: dependabot: directory '/', update typescript-eslint
- ea9684f: dependabot: directory '/', update @types/node
- ea9684f: dependabot: directory '/', update eslint
- ea9684f: dependabot: directory '/', update globals

## 1.0.2

### Patch Changes

- 95e7713: dependabot: directory '/', update @types/node
- 41531d0: dependabot: directory '/', update @vitest/coverage-v8
- 41531d0: dependabot: directory '/', update eslint
- 41531d0: dependabot: directory '/', update tsx
- 41531d0: dependabot: directory '/', update typescript-eslint
- 41531d0: dependabot: directory '/', update vitest
- 91c3b74: dependabot: directory '/', update @types/node
- 91c3b74: dependabot: directory '/', update prettier
- 91c3b74: dependabot: directory '/', update typescript-eslint
- 9ed54f0: dependabot: directory '/', update @vitest/coverage-v8
- 9ed54f0: dependabot: directory '/', update eslint
- 9ed54f0: dependabot: directory '/', update typescript-eslint
- 9ed54f0: dependabot: directory '/', update vitest
- 76f4162: dependabot: directory '/', update globals
- 76f4162: dependabot: directory '/', update typescript-eslint

## 1.0.1

### Patch Changes

- fe9c4b6: Publish `CHANGELOG.md` in the package tarball and tighten type-check scripts.
  - `files` now includes `CHANGELOG.md` (npm does not auto-include it the way it does `README.md` / `LICENSE`). Removed redundant negative globs (`!tests`, `!examples`, `!benchmarks`) that were no-ops since none of those paths were ever in the whitelist.
  - `check` now runs `tsc --project tsconfig.json --noEmit` instead of bare `tsc --skipLibCheck --noEmit`, mirroring `npm-typescript-template`.
  - `check:test` no longer passes redundant `--skipLibCheck` (the base config already sets it).

  No public API changes.

## 1.0.0

### Major Changes

- e4e3d08: build: migrate `tsconfig.json` to `module: "nodenext"` / `moduleResolution: "nodenext"` (split into `tsconfig.base.json` + per-target overlays), bump TypeScript `lib` to `es2024` + `ESNext.{Array,Collection,Iterator}`, and raise minimum supported Node.js to `>=22.0.0` (Node 20 reached EOL). First stable 1.0 release. Internal: relative imports in `src/` and `tests/` now require explicit `.js` extensions. No public API surface changes.

### Patch Changes

- 67a7f70: build: bump `eslint` and `@eslint/js` to v10. ESLint v10 no longer bundles `@eslint/js` or `globals`, so they are now declared explicitly as devDependencies.
- ccb9b79: dependabot: directory '/', update @changesets/cli
- ccb9b79: dependabot: directory '/', update @eslint/compat
- ccb9b79: dependabot: directory '/', update @types/node
- ccb9b79: dependabot: directory '/', update @vitest/coverage-istanbul
- ccb9b79: dependabot: directory '/', update @vitest/coverage-v8
- ccb9b79: dependabot: directory '/', update prettier
- ccb9b79: dependabot: directory '/', update publint
- ccb9b79: dependabot: directory '/', update rimraf
- ccb9b79: dependabot: directory '/', update tsx
- ccb9b79: dependabot: directory '/', update typescript-eslint
- ccb9b79: dependabot: directory '/', update vitest
- ccb9b79: dependabot: directory '/', update typescript

## 0.3.6

### Patch Changes

- 73abe1a: dependabot: directory '/', update @eslint/compat
- 73abe1a: dependabot: directory '/', update @types/node
- 73abe1a: dependabot: directory '/', update typescript-eslint

## 0.3.5

### Patch Changes

- ca0f79a: dependabot: directory '/', update typescript-eslint
- cde20bd: dependabot: directory '/', update @eslint/compat
- cde20bd: dependabot: directory '/', update @types/node
- cde20bd: dependabot: directory '/', update typescript-eslint
- 1014833: dependabot: directory '/', update @types/node
- 1014833: dependabot: directory '/', update @vitest/coverage-istanbul
- 1014833: dependabot: directory '/', update @vitest/coverage-v8
- 1014833: dependabot: directory '/', update prettier
- 1014833: dependabot: directory '/', update typescript-eslint
- 1014833: dependabot: directory '/', update vitest
- 5a19fee: dependabot: directory '/', update @types/node
- 5a19fee: dependabot: directory '/', update @vitest/coverage-istanbul
- 5a19fee: dependabot: directory '/', update @vitest/coverage-v8
- 5a19fee: dependabot: directory '/', update prettier
- 5a19fee: dependabot: directory '/', update publint
- 5a19fee: dependabot: directory '/', update typescript-eslint
- 5a19fee: dependabot: directory '/', update vitest

## 0.3.4

### Patch Changes

- 0891167: dependabot: directory '/', update typescript-eslint

## 0.3.3

### Patch Changes

- 5c1fdc5: dependabot: directory '/', update @changesets/cli
- 5c1fdc5: dependabot: directory '/', update @eslint/compat
- 5c1fdc5: dependabot: directory '/', update @types/node
- 5c1fdc5: dependabot: directory '/', update @vitest/coverage-istanbul
- 5c1fdc5: dependabot: directory '/', update @vitest/coverage-v8
- 5c1fdc5: dependabot: directory '/', update eslint
- 5c1fdc5: dependabot: directory '/', update prettier
- 5c1fdc5: dependabot: directory '/', update publint
- 5c1fdc5: dependabot: directory '/', update rimraf
- 5c1fdc5: dependabot: directory '/', update tsx
- 5c1fdc5: dependabot: directory '/', update typescript-eslint
- 5c1fdc5: dependabot: directory '/', update vitest

## 0.3.2

### Patch Changes

- c621eb2: dependabot: directory '/', update @eslint/compat
- c621eb2: dependabot: directory '/', update @types/node
- c621eb2: dependabot: directory '/', update @vitest/coverage-istanbul
- c621eb2: dependabot: directory '/', update @vitest/coverage-v8
- c621eb2: dependabot: directory '/', update eslint
- c621eb2: dependabot: directory '/', update rimraf
- c621eb2: dependabot: directory '/', update vitest
- e7c168b: dependabot: directory '/', update @vitest/coverage-istanbul
- e7c168b: dependabot: directory '/', update @vitest/coverage-v8
- e7c168b: dependabot: directory '/', update eslint
- e7c168b: dependabot: directory '/', update typescript-eslint
- e7c168b: dependabot: directory '/', update vitest

## 0.3.1

### Patch Changes

- 49cce6a: dependabot: directory '/', update @types/node
- 49cce6a: dependabot: directory '/', update eslint
- 49cce6a: dependabot: directory '/', update typescript-eslint
- 49cce6a: dependabot: directory '/', update typescript
- 29b34e2: dependabot: directory '/', update @types/node
- 29b34e2: dependabot: directory '/', update publint
- 29b34e2: dependabot: directory '/', update typescript-eslint
- b56cd88: dependabot: directory '/', update @types/node
- b56cd88: dependabot: directory '/', update eslint
- b56cd88: dependabot: directory '/', update typescript-eslint
- a323cb3: dependabot: directory '/', update @types/node
- a323cb3: dependabot: directory '/', update @vitest/coverage-istanbul
- a323cb3: dependabot: directory '/', update @vitest/coverage-v8
- a323cb3: dependabot: directory '/', update publint
- a323cb3: dependabot: directory '/', update typescript-eslint
- a323cb3: dependabot: directory '/', update vitest

## 0.3.0

### Minor Changes

- 6c3d692: Updated structure of Graph Dict and corresponding methods

### Patch Changes

- 322c6c7: dependabot: directory '/', update @types/node
- 322c6c7: dependabot: directory '/', update eslint
- 322c6c7: dependabot: directory '/', update typescript-eslint
- 9951ff0: dependabot: directory '/', update @changesets/cli
- 9951ff0: dependabot: directory '/', update @types/node
- 9951ff0: dependabot: directory '/', update typescript-eslint
- 83c1336: dependabot: directory '/', update @types/node
- 83c1336: dependabot: directory '/', update eslint
- 83c1336: dependabot: directory '/', update publint
- 83c1336: dependabot: directory '/', update typescript-eslint
- c1a0e35: dependabot: directory '/', update @eslint/compat
- c1a0e35: dependabot: directory '/', update tsx
- c1a0e35: dependabot: directory '/', update typescript-eslint

## 0.2.8

### Patch Changes

- e9d8b0f: dependabot: directory '/', update @eslint/compat
- e9d8b0f: dependabot: directory '/', update @types/node
- e9d8b0f: dependabot: directory '/', update eslint
- e9d8b0f: dependabot: directory '/', update typescript-eslint
- e9d8b0f: dependabot: directory '/', update typescript
- 18413ec: dependabot: directory '/', update @changesets/cli
- 18413ec: dependabot: directory '/', update @types/node
- 18413ec: dependabot: directory '/', update tsx
- 18413ec: dependabot: directory '/', update typescript-eslint
- f08d883: dependabot: directory '/', update eslint
- f08d883: dependabot: directory '/', update tsx
- f08d883: dependabot: directory '/', update typescript-eslint
- 39b5a8f: dependabot: directory '/', update typescript-eslint

## 0.2.7

### Patch Changes

- 263993c: dependabot: directory '/', update @types/node
- 263993c: dependabot: directory '/', update eslint
- 263993c: dependabot: directory '/', update typescript-eslint
- 21e912a: dependabot: directory '/', update @types/node
- 21e912a: dependabot: directory '/', update eslint
- 21e912a: dependabot: directory '/', update typescript-eslint
- 3f163db: dependabot: directory '/', update @types/node
- 3f163db: dependabot: directory '/', update eslint-config-prettier
- 3f163db: dependabot: directory '/', update typescript-eslint
- 9f38aa3: dependabot: directory '/', update @types/node
- 9f38aa3: dependabot: directory '/', update eslint
- 9f38aa3: dependabot: directory '/', update typescript-eslint

## 0.2.6

### Patch Changes

- e6be57c: dependabot: directory '/', update @types/node
- e6be57c: dependabot: directory '/', update eslint
- fa5009e: dependabot: directory '/', update @types/node
- fa5009e: dependabot: directory '/', update @vitest/coverage-istanbul
- fa5009e: dependabot: directory '/', update @vitest/coverage-v8
- fa5009e: dependabot: directory '/', update typescript-eslint
- fa5009e: dependabot: directory '/', update vitest
- 090c300: dependabot: directory '/', update @eslint/compat
- 090c300: dependabot: directory '/', update @types/node
- 090c300: dependabot: directory '/', update @vitest/coverage-istanbul
- 090c300: dependabot: directory '/', update @vitest/coverage-v8
- 090c300: dependabot: directory '/', update eslint
- 090c300: dependabot: directory '/', update tsx
- 090c300: dependabot: directory '/', update typescript-eslint
- 090c300: dependabot: directory '/', update vitest
- d79579f: dependabot: directory '/', update @changesets/cli
- d79579f: dependabot: directory '/', update @types/node
- d79579f: dependabot: directory '/', update @vitest/coverage-istanbul
- d79579f: dependabot: directory '/', update @vitest/coverage-v8
- d79579f: dependabot: directory '/', update prettier
- d79579f: dependabot: directory '/', update typescript-eslint
- d79579f: dependabot: directory '/', update vitest
- 26c4b45: dependabot: directory '/', update @eslint/compat
- 26c4b45: dependabot: directory '/', update @types/node
- 26c4b45: dependabot: directory '/', update eslint
- 26c4b45: dependabot: directory '/', update prettier
- 26c4b45: dependabot: directory '/', update typescript-eslint

## 0.2.5

### Patch Changes

- 47fe58f: dependabot: directory '/', update @eslint/compat
- a2841ed: dependabot: directory '/', update eslint
- 566689b: dependabot: directory '/', update @changesets/cli
- 566689b: dependabot: directory '/', update @types/node
- 566689b: dependabot: directory '/', update @vitest/coverage-istanbul
- 566689b: dependabot: directory '/', update @vitest/coverage-v8
- 566689b: dependabot: directory '/', update typescript-eslint
- 566689b: dependabot: directory '/', update vitest
- 477816f: dependabot: directory '/', update @types/node
- 14cb57c: dependabot: directory '/', update @types/node
- 14cb57c: dependabot: directory '/', update eslint-config-prettier
- 77ccaaf: dependabot: directory '/', update @types/node
- bcbc074: dependabot: directory '/', update eslint-config-prettier
- e7c96a9: dependabot: directory '/', update @changesets/cli
- e7c96a9: dependabot: directory '/', update typescript-eslint
- eb17caf: dependabot: directory '/', update @types/node
- 41068ac: dependabot: directory '/', update @types/node
- 41068ac: dependabot: directory '/', update eslint
- e8b481e: dependabot: directory '/', update @vitest/coverage-istanbul
- e8b481e: dependabot: directory '/', update @vitest/coverage-v8
- e8b481e: dependabot: directory '/', update vitest
- b928625: dependabot: directory '/', update @types/node
- dc55613: dependabot: directory '/', update @types/node
- 26cc53e: dependabot: directory '/', update @types/node
- 26cc53e: dependabot: directory '/', update typescript-eslint

## 0.2.4

### Patch Changes

- 0a6dcaf: dependabot: directory '/', update @types/node
- a12dab6: dependabot: directory '/', update @types/node
- a12dab6: dependabot: directory '/', update typescript-eslint
- 5e46184: dependabot: directory '/', update tsx

## 0.2.3

### Patch Changes

- 21bb820: Remove emitting paths with just one vertex

## 0.2.2

### Patch Changes

- eeb35ea: Add GraphPaths: getPathsFrom
- d8c99fd: dependabot: directory '/', update @vitest/coverage-istanbul
- d8c99fd: dependabot: directory '/', update @vitest/coverage-v8
- d8c99fd: dependabot: directory '/', update eslint
- d8c99fd: dependabot: directory '/', update typescript-eslint
- d8c99fd: dependabot: directory '/', update vitest

## 0.2.1

### Patch Changes

- 37df58f: dependabot: directory '/', update eslint
- a4b936a: Remove unnecessary dependency on lodash
- bde4126: Remove generation of the sourcemaps for the distribution
- be225ee: dependabot: update @changesets/cli
- c424ea3: dependabot: update @changesets/cli
- 7000cb5: dependabot: update @changesets/cli
- 2621c94: dependabot: update @types/node
- c424ea3: dependabot: update publint
- c424ea3: dependabot: update typescript-eslint

## 0.2.0

### Minor Changes

- 131c7d1: Change to ESM, readme, benchmark

## 0.1.2

### Patch Changes

- 6e4d4bd: Adjust imports, so it won't fail in dependants

## 0.1.1

### Patch Changes

- f0ad7d5: fix: remove duplicate cycles in the johnson's alg"
- deb1b48: Update code per sonar report
- ff01af4: Removed CyclesSimple (too slow), added CyclesDFS - classical DFS cycle detection

## 0.1.0

### Minor Changes

- aa434a5: First version seems to be ready for release

### Patch Changes

- 30971ec: dependabot: update eslint-config-prettier
- 30971ec: dependabot: update publint
- 30971ec: dependabot: update tsc-alias
