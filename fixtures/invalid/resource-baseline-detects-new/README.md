# resource-baseline-detects-new

Why does the checker flag two undeclared reads but report only one new
access? The manifest and the baseline answer different questions.

The [manifest](cellfence.manifest.json) assigns `src/runtime/**` to
`runtime`. Its public entry exposes `runRuntime`, but the cell declares
no resource contracts. The [baseline](cellfence.baseline.json) already
records one file read for that cell.

| Read in [runRuntime](src/runtime/public.ts) | Declared by the manifest? | Recorded in the baseline? |
| --- | --- | --- |
| Line 6, `fs.readFileSync` on `data/config.json` | No | Yes |
| Line 7, SQL query on `app.new_table` | No | No |

## Compare the checks

From the repository root with Node.js 20 or later:

```sh
npm ci
npm run build
node packages/cli/dist/index.js check --root fixtures/invalid/resource-baseline-detects-new --format markdown
node packages/cli/dist/index.js baseline check --root fixtures/invalid/resource-baseline-detects-new --format markdown
```

Run the two checks separately if your shell stops on errors. Both exit
**1** by design. Neither requires a running database or a config file.

- Plain `check` reports `CELLFENCE_UNDECLARED_RESOURCE_ACCESS` twice,
  once per read. Recording the file read in a baseline does not grant
  permission to read it.
- `baseline check` retains both findings and adds one repository-level
  `CELLFENCE_RATCHET_RESOURCE_ACCESS_CHANGE`. Only
  `database:read:app.new_table` is new relative to the snapshot.

Both commands also report `CELLFENCE_OWNERSHIP_COVERAGE_DISABLED` as a
warning. The [expected result](expected-result.json) lists **rule IDs**
for the baseline check, so its two distinct error IDs account for three
findings. Run `node --test tests/fixtures.test.mjs` to verify the fixture
without changing the baseline.
