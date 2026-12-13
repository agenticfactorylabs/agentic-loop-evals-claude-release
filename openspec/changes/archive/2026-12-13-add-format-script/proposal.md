## Why

Every generated agent workflow (`agent-implement`, `agent-merge-gate`, `agent-apply-review`,
`agent-triage`, `agent-refine`, `agent-audit`, `agent-docs-audit`, `agent-release`) is told by
`.github/agent-instructions/factory.instructions.md:5` to run `pnpm run format` over the files it
changed, but `package.json`'s `scripts` object only defines `build`, `lint`, `test`, and
`preview`. Every workflow's formatting step fails with "Missing script: format" instead of
running.

## What Changes

- Add a `"format"` script to `package.json` that runs Prettier over `src/**/*.mjs`,
  `test/**/*.mjs`, `scripts/**/*.mjs`, `public/*.html`, and `package.json` itself.
- Add `prettier` as a devDependency and update `pnpm-lock.yaml` accordingly.
- Add a new `.prettierrc.json` with `printWidth: 100` to match this codebase's existing line
  length, so the first formatting pass doesn't rewrap already-fine code and comments.
- Scope formatting to consumer-owned paths only; leave `.agents/`, `.claude/`,
  `.github/workflows/`, and `openspec/` untouched, since those are kit-managed.

## Capabilities

This is a tooling-only change: it adds a build script and formatting configuration with no
change to the application's observable behavior (`src/duration.mjs`'s parsing/formatting
semantics are untouched). No capability spec changes. `skip_specs: true` is set in
`.openspec.yaml`.

### New Capabilities

(none)

### Modified Capabilities

(none)

## Impact

- `package.json`: new `format` script and `prettier` devDependency.
- `pnpm-lock.yaml`: updated by `pnpm install` once the devDependency is added.
- `.prettierrc.json` (new): Prettier configuration.
- Any file under `src/`, `test/`, `scripts/`, or `public/*.html` that is not already
  Prettier-formatted will be rewritten in place the first time `pnpm run format` runs; no
  behavior change, only whitespace/quoting.
