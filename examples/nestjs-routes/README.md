# NestJS route boundary example

This example shows how CellFence can describe a NestJS-style controller as an HTTP resource boundary without requiring a runnable NestJS application.

## What it demonstrates

The example contains one `api` cell. Its public entry is `src/api/public.ts`, and the cell exposes `UsersController` as a public symbol. The resource contract declares the HTTP routes served by that controller:

- `GET /users/:id`
- `POST /users`

The TypeScript source intentionally uses small local decorator declarations instead of importing `@nestjs/common`. This keeps the example dependency-free while preserving the route shape that CellFence analyzes.

The manifest is therefore a **static architecture contract**, not proof that NestJS itself can boot or serve these endpoints.

## Files

```text
examples/nestjs-routes/
├── README.md
├── cellfence.manifest.json
└── src/
    └── api/
        └── public.ts
```

## Check the example

From the repository root (Node.js 20+):

```bash
npm ci
npm run build
node --test tests/examples.test.mjs
```

The `examples.test.mjs` suite should report the NestJS route example as passing.

You can also inspect the contract directly:

```bash
cat examples/nestjs-routes/cellfence.manifest.json
cat examples/nestjs-routes/src/api/public.ts
```

## Demonstrating a violation

Run from the **repository root**. The [manifest](cellfence.manifest.json)
already prefixes its paths with `examples/nestjs-routes/`, so select it
with `--manifest` and keep the repository as the root.

```sh
node packages/cli/dist/index.js check --manifest examples/nestjs-routes/cellfence.manifest.json --format markdown
```

Expect exit **0**. In [UsersController](src/api/public.ts),
`@Controller("users")` supplies the shared prefix. `@Get(":id")` adds a
parameter, while `@Post()` serves the prefix itself. A selector for the
GET route cannot cover the POST route.

The following Bash example removes only the POST selector from a
temporary manifest. It cleans up the copy even when the check fails.

```bash
node --input-type=module <<'NODE'
import { readFileSync, writeFileSync, mkdtempSync, rmSync } from "node:fs";
import { spawnSync } from "node:child_process";
import { join } from "node:path";

const source = "examples/nestjs-routes/cellfence.manifest.json";
const manifest = JSON.parse(readFileSync(source, "utf8"));
const contract = manifest.cells[0].resourceContracts.find(item => item.id === "users-api");
contract.selectors = contract.selectors.filter(route => route !== "POST /users");
const scratch = mkdtempSync(".nest-check-");
try {
  const copy = join(scratch, "manifest.json");
  writeFileSync(copy, JSON.stringify(manifest));
  const check = spawnSync(process.execPath, [
    "packages/cli/dist/index.js", "check", "--manifest", copy, "--format", "markdown"
  ], { stdio: "inherit" });
  if (check.error) throw check.error;
  process.exitCode = check.status ?? 2;
} finally {
  rmSync(scratch, { recursive: true, force: true });
}
NODE
```

Expect exit **1** with `CELLFENCE_UNDECLARED_RESOURCE_ACCESS` for
`POST /users`. The GET selector still matches. Both runs also emit
`CELLFENCE_OWNERSHIP_COVERAGE_DISABLED`, a repository warning unrelated
to the missing selector. Rerun the first command to confirm that the
original example still passes.

The important distinction is that the controller source and the resource contract are separate pieces of evidence: changing either one can make the declared architecture inconsistent with the repository state.

## Limitations

- This example does not install or execute NestJS.
- It does not start an HTTP server or make network requests.
- The decorator declarations model the relevant NestJS syntax only; they are not NestJS runtime implementations.
- The contract describes the intended HTTP resource boundary. It does not prove controller runtime behavior, middleware, guards, pipes, authentication, or framework routing semantics.

For runtime framework behavior, use a real NestJS application separately; keep the CellFence example focused on repository architecture and resource contracts.
