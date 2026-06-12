# tsgo PnP fallback alias repro

This is a minimal public repro for a `typescript-go` / Yarn PnP fallback alias issue.

## What it reproduces

The app imports a package named `pkg`:

```ts
import { value } from "pkg";
```

The PnP fallback pool maps that requested package name to a different package locator:

```json
["pkg", ["actual-pkg", "workspace:actual-pkg"]]
```

The actual package exists in the package registry under `actual-pkg`, not `pkg`.

Before the fix, `tsgo` followed the fallback entry but still looked up the package registry using the requested identifier. That caused a panic:

```text
panic: pkg should have an entry in the package registry
```

With the fix, `tsgo` uses the fallback dependency's locator and resolves the package successfully.

## Repro command

From this repository root, run a pre-fix `tsgo` binary:

```bash
tsgo -p packages/app/tsconfig.json --noEmit --pretty false
```

Expected pre-fix behavior:

```text
panic: pkg should have an entry in the package registry
```

Expected fixed behavior:

```text
# exits successfully with no diagnostics
```

## Why the `.pnp.*` files are checked in

This repro intentionally checks in a tiny `.pnp.data.json` and `.pnp.cjs` marker so it does not need `yarn install`, private packages, or a large workspace.

The important shape is:

- PnP fallback is enabled.
- The fallback pool maps `pkg` to an aliased locator for `actual-pkg`.
- The package registry contains `actual-pkg`, not `pkg`.
- The app imports `pkg`.

