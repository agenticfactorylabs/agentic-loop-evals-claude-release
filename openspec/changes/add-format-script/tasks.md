## 1. Formatting configuration and script

- [ ] 1.1 Add `.prettierrc.json` with `printWidth: 100` to match the codebase's existing line length <!-- agent: -, depends_on: [], touches: [.prettierrc.json] -->
- [ ] 1.2 Add a `prettier` devDependency and a `"format"` script to `package.json` scoped to `src/**/*.mjs`, `test/**/*.mjs`, `scripts/**/*.mjs`, `public/*.html`, and `package.json` itself, excluding `.agents/`, `.claude/`, `.github/workflows/`, and `openspec/` <!-- agent: -, depends_on: [], touches: [package.json] -->
- [ ] 1.3 Run `pnpm install` to resolve the new devDependency and update `pnpm-lock.yaml` <!-- agent: -, depends_on: [1.2], touches: [pnpm-lock.yaml] -->
- [ ] 1.4 Run `pnpm run format` and confirm it is idempotent, then run `pnpm run lint` and `pnpm test` to confirm no behavior changed <!-- agent: -, depends_on: [1.1,1.2,1.3], touches: [] -->
