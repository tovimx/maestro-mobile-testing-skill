# Maestro Mobile Testing Skill

An agent skill (`SKILL.md`) for writing reliable [Maestro](https://maestro.mobile.dev) mobile E2E tests in React Native / Expo apps — extracted from real production test suites on iOS and Android.

## How this complements Maestro's official `maestro mcp`

Maestro ships an official **MCP server** (`maestro mcp`) that lets coding agents inspect live simulators/emulators and run commands interactively. This repository complements `maestro mcp` by front-loading **battle-tested YAML patterns and gotchas** so agents avoid flaky flows on the first pass:

- **Selector & `testID` strategy** (stable IDs, state props, relative selectors)
- **Adaptive auth & Keychain persistence** (`clearState: true` vs. iOS Keychain tokens)
- **GraalJS constraints** (no `async/await` or `fetch()`; use `http.get()` / `json()`)
- **Optimistic update verification** and `extendedWaitUntil` patterns
- **CI/CD integration** (GitHub Actions and Maestro Cloud)

## Install

```bash
npx skills add tovimx/maestro-mobile-testing-skill -y
```

Or copy [`SKILL.md`](./SKILL.md) into your agent's skills directory (e.g., `.claude/skills/maestro-mobile-testing/SKILL.md`).

## Pair with official Maestro MCP

```bash
claude mcp add maestro -- maestro mcp
```

## License

MIT — see [`LICENSE`](./LICENSE).
