# commonjs-private-require

The [manifest](./cellfence.manifest.json) lists `producer` in the `consumer`
cell's `consumes` array. Why does the check still fail?

The declaration lets the consumer depend on the producer through its public
API. The producer exposes [public.ts](./src/producer/public.ts), which exports
`producerValue`. Line 1 of [the consumer](./src/consumer/public.js#L1) uses
`require("../producer/private")` instead. CellFence resolves that literal
path to [private.js](./src/producer/private.js) inside `src/producer/**`.
The producer owns the file, but its public entry does not expose
`privateValue` and no `publicPaths` pattern makes the file public.

## Reproduce from the repository root

```sh
npm ci
npm run build
node packages/cli/dist/index.js check --root fixtures/invalid/commonjs-private-require --format markdown
```

The check exits with status 1. Compare the report with
[the expected result](./expected-result.json).

- **Error** `CELLFENCE_PRIVATE_IMPORT` points to `src/consumer/public.js:1`.
  In the diagnostic evidence, `"declarationFound":true` confirms that the
  checker found the dependency. Adding another `consumes` entry would leave
  the private target unchanged.
- **Warning** `CELLFENCE_OWNERSHIP_COVERAGE_DISABLED` applies to the whole
  fixture because strict ownership coverage is off.

Run `node --test tests/fixtures.test.mjs` separately. The suite should pass
because this fixture is expected to fail the check with those findings.
