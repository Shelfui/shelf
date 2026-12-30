# Contributing to Shelf

Read [`PROJECT.md`](PROJECT.md) for the architecture and [`AGENTS.md`](AGENTS.md) for the engineering rules. Both apply to humans and agents.

## Setup

Shelf uses [Bun](https://bun.sh) 1.5 only. The version is pinned in `.bun-version`. Lint, format, and typecheck are `bun lint`, `bun fmt`, and `bun check`. Their config lives in `bunfig.toml`.

```bash
bun install
bunx playwright install chromium
bun run check
```

`bun run check` is the single validation entrypoint. It must pass before a change is merged. Do not disable a check to get a green result; fix the underlying issue.

## Repository layout

```text
registry/            Shelf items (source of truth for what `shelf add` installs): components, patterns, blocks, templates, foundations, lib
packages/cli/        the `@shelfui/cli` CLI (init, search, add, docs, status, diff, update, check, usage, build, serve)
packages/figma/      the Figma plugin, capture, and Design IR
skills/shelf/        the agent skill that `shelf init` installs
scripts/             `verify` (size, stories, compiler, doctor) and `deps` (dependencies from imports)
apps/example/        a minimal Vite app that receives Button and Dialog via `shelf add`; the e2e tests drive it
apps/web/            the website, a Next.js app that receives every component via `shelf add`
apps/registry/       the registry site that `shelf build` publishes
examples/acme/       a multi-project example for the `shelf usage` demo
.storybook/          Storybook for registry items
```

## CLI structure

The CLI is built on [Commander](https://github.com/tj/commander.js) with typed options from `@commander-js/extra-typings`.

```text
packages/cli/src/
  index.ts           bin entry: run(argv), set the exit code
  cli/program.ts     the root command, global --cwd, help and error configuration
  cli/errors.ts      the only place that turns errors into output and exit codes
  cli/commands/      one file per command: arguments, options, one call into core/
  core/              the behavior (registry, resolve, add, provenance, check); no Commander
```

Commander appears only in `cli/`. A command module parses input and calls one `core/` function. Tests exercise `core/` directly, and `cli.test.ts` covers help, usage errors, and exit codes. User-facing failures throw `ShelfError` with a message that says how to fix the problem.

## Adding a component

1. Confirm it is required by a real use case.
2. Check whether Base UI already provides the behavior.
3. Check whether Shelf already provides the concept (`shelf search`).
4. Add `registry/components/<name>/` with the source, `registry.json`, and `<name>.stories.tsx`.
5. Add the item to `registry/index.json` with `name`, `type`, `description`, and `path`. Add `keywords` (words people use that the name and description don't), `useWhen`, `avoidWhen` (name the item that fits better), and `related`. `shelf search` and `llms.txt` read them, and they don't change the item's revision.
6. Add stories for the meaningful states, with play functions for behavior. Accessibility checks run on every story.
7. If it creates a React context whose value is an object, add `<name>.perf.tsx` (see below).
8. Don't hand-write `dependencies` or `shelfDependencies`. Run `bun run deps --fix`: it reads the imports in the item's `files` and fills both lists. Package versions come from the root `package.json` (`bun add` a new package there first). `bun run check` fails when they drift.
9. Run `bun run verify --update` to record its size, and commit `scripts/verify/baseline.json`.
10. Run `bun run check`.

A **pattern** is an interaction built from components, in `registry/patterns/<name>/`. A **block** is a finished piece of a page, in `registry/blocks/<name>/`. A **template** is a whole page, in `registry/templates/<name>/`. They are items like any other, and import the items they build on with `../../components/...`. Name the story title `Patterns/…`, `Blocks/…`, or `Templates/…`. A higher-level item must not repeat what a lower one already does: compose it, and list it in `shelfDependencies`.

Nothing else needs wiring. Every script below finds the new item through `registry/index.json`.

## Component audit

`bun run audit` decides which components we stand behind. A component is stable when it has stories with play functions, keyboard and focus tests if it opens a layer or moves focus, no hand-rolled behavior that Base UI provides, discovery metadata (`keywords`, `useWhen`) in `registry/index.json`, and a Figma decision (in the library, or a reason in `FIGMA_EXEMPT` in `scripts/verify/audit.ts`). While one of these is not true, set `"status": "experimental"` on its `registry/index.json` entry; search, docs, and `llms.txt` then say so, and the audit stops failing on it. `bun run audit --write` refreshes `apps/web/src/docs/audit.json`.

## Performance and verification

Every item is measured, and the site shows only what was measured. `bun run check` enforces three things:

- **React Doctor** (`bun run doctor`) scans `registry/` and fails on any finding. `doctor.config.json` turns off the rules that don't fit source we ship to other people: eager imports of heavy libraries (a chart exists to import Recharts, and the consumer decides how to split), callback props that fire from effects (`setApi`, `onChange` style APIs), several exports per file (compound components), and links whose target is a render prop. Fix a finding in the code. Disable a rule only with a reason, in that file.
- **Render tests** (`bun run test:perf`) prove that a parent re-render does not re-render context consumers. A provider with an object value memoizes it with `useMemo`; a new object on every render re-renders every consumer. Add `<name>.perf.tsx` beside the item with `renderCount` from `registry/test/render-count.tsx`. Write one test that a plain parent re-render costs nothing, and one that a real change still reaches the consumer, so the first test can't pass for the wrong reason. `bun run verify` lists items that create an object context without one.
- **Size budgets** (`bun run verify --check`) bundle every item for production and compare its gzipped JS and CSS with `scripts/verify/baseline.json`. An item fails when it grows by more than 10% and 300 bytes. When growth is intended, run `bun run verify --update` and commit the baseline.

`bun run verify` writes `dist/verify.json`: sizes, story and interaction-test counts, render-test coverage, React Compiler results, and React Doctor findings per item. `bun run registry:build` publishes it as `verify.json`, and the registry site shows it as the "Verified" block on each item and the size on each catalog tile. A check an item doesn't pass is left out of the block, never shown as a failure.

Two details of the size numbers. "This item" bundles only the item's files and leaves the shared token CSS out; "With dependencies" adds the Shelf items and packages it imports. React and fonts are not counted.

## Writing styles

Shelf components use StyleX the way it is designed to be used: every style is static, so it compiles to atomic CSS with no runtime work.

- **Scales are tokens.** Spacing, sizes, radius, and colors come from `defineVars` in `tokens.stylex.ts`: `spacing["2.5"]`, `sizes.controlSm`, `colors.muted`. Fixed values that must not be themed, such as media queries and layers, come from `defineConsts`.
- **One-offs are literals.** Write `"100%"` or a local constant. Don't call helper functions inside `stylex.create`, because StyleX can't evaluate them at compile time.
- **Dynamic styles are for runtime values only.** A style function such as `(x) => ({ width: x })` sets CSS variables through inline styles on every render. Use one only when the value is truly unknown until runtime, such as a drag position.
- **Components accept `style`, not `className`.** Callers pass StyleX styles, which merge predictably. Don't mix in outside class names or StyleX's internal `$$css` marker.
- **Parent state goes through markers.** Style a child by its parent's state with `stylex.defaultMarker()` and `stylex.when.ancestor(...)`, not descendant selectors or `cloneElement`.
- **Dark mode is a theme.** Components use semantic tokens and let `createTheme` switch them; they never check `prefers-color-scheme` themselves.
- **Transitions name their properties.** List what actually changes, such as `"background-color, box-shadow"`, never `"all"`. Prefer `opacity` and `transform`. Animate `height` or `width` only where Base UI supplies the size, such as `--accordion-panel-height`. Every duration drops to `0s` under `media.reducedMotion`.
- **Hover is for pointers.** Nest `:hover` under `media.hover` so touch devices don't get stuck hover states.

## Releasing

Two things ship, separately:

- **The registry** (components, patterns, blocks, templates, foundations) deploys to `registry.shelfui.dev` on every push to `main`, through `.github/workflows/registry.yml`. Users get it with `shelf update`. Nothing to do.
- **The CLI**, `@shelfui/cli` on npm, is released with [Changesets](https://github.com/changesets/changesets) and npm trusted publishing.

### Day to day

A PR that changes `packages/cli` (behavior, flags, output, fixes) adds a changeset:

```bash
bun run changeset
```

Pick the bump (patch, minor, or major while we're 0.x: breaking changes are minor) and write one sentence for users. Commit the generated `.changeset/*.md` file with the PR. Changes that users don't see (tests, refactors) don't need one.

On `main`, `.github/workflows/release.yml` then does the rest:

1. It keeps a **Version Packages** PR open. The PR bumps `packages/cli/package.json`, writes `CHANGELOG.md`, and refreshes `bun.lock`. Read the changelog in it, since that's what users see. GitHub doesn't run `Check` on PRs that a workflow opens; `main` was already checked when the changesets landed.
2. **Merging that PR is the release decision.** The workflow tests the package, runs `npm stage publish` with a short-lived OIDC credential (no npm token exists), pushes the `vX.Y.Z` tag, and creates the GitHub release from the changelog.
3. A maintainer **approves the staged version** with 2FA, either on the package's Staged Packages tab at npmjs.com or with `npm stage approve @shelfui/cli@X.Y.Z`. Until then it isn't installable. The workflow run's summary has the exact command. Published versions carry provenance.

After approving, prove the published package works from nothing:

```bash
bun run smoke --registry https://<your-registry>/ --cli @shelfui/cli@X.Y.Z
```

It installs the CLI in an empty directory outside the repo, then runs `init`, `add`, `status`, `diff --local`, and `check` against the hosted registry. Run it before telling anyone about the release.

To stop a release, reject the staged version (`npm stage reject`) and fix forward with a new changeset.

### One-time setup

The first version has to be published by hand, because npm can only trust a workflow for a package that exists:

```bash
npm login                              # as a member of the shelfui npm org, with 2FA
cd packages/cli
npm publish                            # `publishConfig` makes it public; prepack builds the site
git tag v0.1.0 && git push origin v0.1.0
```

Then trust the release workflow, for staging only (needs npm 11.15 or newer and 2FA):

```bash
npm trust github @shelfui/cli --file release.yml --repo Shelfui/shelf --allow-stage-publish
```

Stage-only means a compromised workflow can submit a version but can't make it public. After that, turn on **Require two-factor authentication and disallow tokens** in the package's Settings → Publishing access.

Also set these on GitHub:

- Branch protection on `main`: require a PR and the `check` status.
- The Version Packages PR needs *Allow GitHub Actions to create and approve pull requests*. For an org-owned repo, an org owner turns it on first at the org's Settings → Actions → General → Workflow permissions, and then in the repository's Settings → Actions → General. Leave the default permissions at **Read repository contents**.

The `repository` field in `packages/cli/package.json` must match the GitHub repository exactly, including case (`Shelfui/shelf`), or provenance is rejected.

Actions are pinned to commit SHAs, and Dependabot proposes updates weekly. Read the diff of each Dependabot PR before merging it.

## The external-consumer rule

`apps/example` and `apps/web` must behave like external projects. They are not workspace members and must never import from `registry/` or `packages/`. Components enter them only through `shelf add`.
