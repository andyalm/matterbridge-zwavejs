# Matterbridge Plugin Development Rules

## Package Manager

This project uses **pnpm** (version pinned by the `packageManager` field in package.json). Do not use `npm install` or commit a `package-lock.json`. npm is only used to install matterbridge globally.

## Matterbridge Dependency — CRITICAL

**NEVER** put `matterbridge` in `dependencies`, `devDependencies`, or `peerDependencies` in package.json. The PluginManager checks every dependency field and will reject the plugin if it is found in any of them. That also means never running `pnpm add matterbridge`.

For local development, install matterbridge globally (`npm install -g matterbridge`) and run `pnpm run dev:link`, which symlinks the global install into `node_modules/matterbridge` so TypeScript can resolve its types. Re-run it if `pnpm install` removes the symlink.

**Important:** The PluginManager only checks `package.json` fields — it does NOT inspect `node_modules/`. Having a `matterbridge` symlink in `node_modules/` is fine and required for ESM import resolution at runtime.

## Plugin Entry Point

The default export must be a **factory function**, not a class. Matterbridge calls it as:

```ts
pluginInstance.default(matterbridge, log, config)
```

It does NOT use `new`. The factory function should return an instance of `MatterbridgeDynamicPlatform` or `MatterbridgeAccessoryPlatform`.

```ts
// src/index.ts
export default function initializePlugin(matterbridge, log, config) {
  return new ZWaveJSPlatform(matterbridge, log, config);
}
```

## Config Schema

The plugin config schema file must be named `matterbridge-zwavejs.schema.json` in the project root. This defines the fields shown in the matterbridge UI plugin settings page.

## Z-Wave JS UI

- WebSocket server (zwave-js-server) runs on port **3000**
- Web UI runs on port 8091 (not used by this plugin)

## Before Committing — ALWAYS

Run these commands before every commit to ensure code is formatted and lint-clean:

```bash
pnpm run format      # Auto-format with Prettier
pnpm run lint:fix    # Auto-fix ESLint issues
```

## Build & Test (Local Development)

```bash
pnpm install
pnpm run dev:link   # Link matterbridge for local development (one-time)
pnpm run build      # TypeScript compilation
pnpm test           # Run vitest tests
```

## Testing Philosophy

Follow the **testing trophy** approach:

- **Integration tests are the default.** Test real classes working together (handlers + registry + value converters + base handler). Only fake external I/O boundaries: the WebSocket connection (`ws` module) and the matterbridge framework API (endpoint, clusters).
- **BDD-style naming.** `describe` blocks name the scenario or capability; `it` blocks describe expected behavior from the user/system perspective — not implementation details. Write `it('reports the light as off when brightness reaches zero')` not `it('calls setAttribute with onOff false when level is 0')`.
- **Unit tests are acceptable** for pure functions with complex logic (e.g., value conversion math) where integration testing would cause combinatorial explosion.
- **I/O boundaries to fake:** WebSocket (`ws` module via `vi.mock`), matterbridge endpoint API (use `makeMockEndpoint()` from test helpers), `ZWaveClient.setValue()` (use `makeMockClient()`).
- **Shared test helpers** live in `src/__tests__/helpers/` — reuse `makeNode()`, `makeEndpoint()`, `makeValues()`, `makeMockEndpoint()`, `makeMockClient()`, and `makeLogger()`.

## Docker Deployment (Volume Mount)

**Always build on the host machine**, not inside the Docker container. The container's global matterbridge lacks TypeScript declaration files, so `tsc` will fail there.

```bash
# On host machine:
pnpm run build                   # Compile TypeScript

# Inside Docker container (one-time setup):
npm install --omit=dev           # Install runtime deps (ws); pnpm is not in the container
npm link matterbridge            # Symlink for ESM import resolution at runtime
# Do NOT delete node_modules/matterbridge — the plugin needs it to resolve imports
```

Volume mount the plugin directory. The pre-built `dist/` files, `node_modules/ws`, and `node_modules/matterbridge` (symlink) must all be present.
