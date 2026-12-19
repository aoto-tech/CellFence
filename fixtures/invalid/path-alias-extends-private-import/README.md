# A declared consumer can still import a private file

Why does CellFence flag `@a/internal/secret` when cell `b` already lists
cell `a` in `consumes`? Follow the import through the inherited alias:

1. [The consumer](src/b/public.ts#L1) imports `secret` from
   `@a/internal/secret`. The local [tsconfig.json](tsconfig.json) only
   specifies `extends`.
2. [The base config](tsconfig.base.json) maps `@a/*` to `src/a/*`.
   Substituting `internal/secret` resolves the import to
   [src/a/internal/secret.ts](src/a/internal/secret.ts).
3. [The manifest](cellfence.manifest.json) gives `a` ownership of
   `src/a/**` but exposes [src/a/public.ts](src/a/public.ts) as its public
   entry. Declaring the dependency permits consumption through that entry.
   It does not expose the rest of the directory.

## Reproduce from the repository root

```sh
npm ci
npm run build
node packages/cli/dist/index.js check --root fixtures/invalid/path-alias-extends-private-import --format markdown
```

The check exits **1** with `CELLFENCE_PRIVATE_IMPORT` at
`src/b/public.ts:1`. The diagnostic shows both `declaredConsumer: true`
and `privateImplementation: true`. The separate repository warning is
`CELLFENCE_OWNERSHIP_COVERAGE_DISABLED`.

Run `node --test tests/fixtures.test.mjs` from the same directory. The
fixture test passes because [the expected result](expected-result.json)
requires that failure and warning.

## Isolate the boundary

In a scratch copy only, replace the contents of `src/b/public.ts` with:

```ts
import { a } from "@a/public";

export const b = a;
```

Point `--root` at that copy. The same inherited alias now reaches the
public entry, so the check exits **0** with only the coverage warning.
This tests visibility, not whether the two exports are interchangeable
in an application. Keep the checked-in fixture invalid.
