# duplicate-cell-ids

The two cells in the [manifest](./cellfence.manifest.json) own different paths.
[`src/one/public.ts`](./src/one/public.ts) exports `oneValue`, and
[`src/two/public.ts`](./src/two/public.ts) exports `twoValue`. Each export
matches its own cell's declared public symbol.

Both cells use the ID `core`. A reference to `core` would be ambiguous even
though the paths never overlap. CellFence rejects the manifest itself.

## Reproduce from the repository root

```sh
npm ci
npm run build
node packages/cli/dist/index.js check --root fixtures/invalid/duplicate-cell-ids --format markdown
```

The check exits with status 2 and reports one error, `CELLFENCE_MANIFEST_INVALID`,
with the message `cells[].id contains duplicate entry core`. There are no warnings.

Run the fixture suite separately so the expected nonzero exit does not stop it:

```sh
node --test tests/fixtures.test.mjs
```

The test passes because the failure matches [the expected result](./expected-result.json).
