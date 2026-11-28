# Development Guide

## Prerequisites

- Node.js >= 22.13 (the minimum Matterbridge supports)
- [pnpm](https://pnpm.io/) (the version is pinned by the `packageManager` field in `package.json`)
- [Matterbridge](https://github.com/Luligu/matterbridge) installed globally (`npm install -g matterbridge`)

## Setup

```bash
git clone https://github.com/andyalm/matterbridge-zwavejs.git
cd matterbridge-zwavejs
pnpm install
pnpm run dev:link   # Creates a symlink so TypeScript can resolve matterbridge types
```

### Why isn't matterbridge in package.json?

Matterbridge's PluginManager rejects any plugin that lists `matterbridge` in any dependency field of `package.json`. Instead, `pnpm run dev:link` symlinks the globally installed matterbridge into `node_modules/` for type resolution during development. The PluginManager only checks `package.json` fields — it does not inspect `node_modules/`.

If `pnpm install` removes the symlink, run `pnpm run dev:link` again.

## Build and Test

| Command | Description |
|---------|-------------|
| `pnpm run build` | Compile TypeScript to `dist/` |
| `pnpm run watch` | Compile in watch mode |
| `pnpm test` | Run tests (vitest) |
| `pnpm run test:watch` | Run tests in watch mode |
| `pnpm run lint` | Check for lint errors |
| `pnpm run lint:fix` | Auto-fix lint errors |
| `pnpm run format` | Auto-format with Prettier |
| `pnpm run format:check` | Check formatting without modifying |

## Architecture

```
src/
├── index.ts                  # Entry point — exports factory function
├── platform.ts               # ZWaveJSPlatform — manages device lifecycle
├── zwave/
│   ├── ZWaveClient.ts        # WebSocket client for zwave-js-server
│   └── types.ts              # TypeScript type definitions
├── mapper/
│   ├── DeviceMapper.ts       # Maps Z-Wave nodes to Matter device types
│   └── ValueConverter.ts     # Unit/value conversions (temp, brightness, etc.)
├── handlers/
│   ├── DeviceHandler.ts      # Handler interface
│   ├── BaseHandler.ts        # Abstract base with shared utilities
│   ├── BinarySwitchHandler.ts
│   ├── DimmableLightHandler.ts
│   ├── ContactSensorHandler.ts
│   ├── OccupancySensorHandler.ts
│   ├── TemperatureSensorHandler.ts
│   ├── HumiditySensorHandler.ts
│   ├── LightSensorHandler.ts
│   ├── WaterLeakHandler.ts
│   └── handlerRegistry.ts   # Factory registry mapping device types to handlers
└── __tests__/                # Unit tests
```

**Key flow:**

1. `index.ts` exports a factory function that Matterbridge calls to instantiate the plugin
2. `ZWaveJSPlatform` connects to the Z-Wave JS Server via `ZWaveClient`
3. When nodes are received, `DeviceMapper` analyzes their command classes and creates mappings to Matter device types
4. For each mapping, the appropriate handler from `handlers/` creates Matter clusters and manages bidirectional state

## Before Committing

Always run these before committing:

```bash
pnpm run format
pnpm run lint:fix
```

## CI/CD

- **CI** runs on every push and PR, testing against Node.js 22 and 24. It checks formatting, lint, build, and tests.
- **Publishing** uses npm staged publishing — creating a GitHub Release sets the version from the release tag, writes `CHANGELOG.md` from the release notes, builds and tests, and runs `pnpm stage publish` with provenance (npm trusted publishing, no token). A prerelease tag such as `v0.2.0-beta.1` is staged under the `dev` dist-tag. A maintainer then approves the staged release with 2FA on npmjs.com (or via `pnpm stage approve`) to make it live.
