# Contributing

Thanks for helping. Issues and pull requests are welcome.

## What lives here

- Connection settings and plugin manifests for MCP clients (Claude Code, Cursor, Gemini CLI,
  VS Code, Codex, ChatGPT and others).
- `packages/npm`: `@cleanedweb/mcp`, a stdio proxy to the hosted server (TypeScript).
- `packages/python`: `cleanedweb-mcp`, the same proxy on the official Python SDK.
- `packages/mcpb`: the Claude Desktop extension that wraps the npm proxy.

The tools (`find_api`, `get_api`, `run_api`, `request_source`) run on the hosted server. A wrong
answer from a tool, or a catalog API that returns bad records, is best reported as an issue
here or through <https://cleanedweb.com/contact/>; it is fixed on the server, not in this repo.

## Development

npm proxy:

```bash
cd packages/npm
npm ci
npm run typecheck
npm test
```

Python proxy:

```bash
cd packages/python
python -m venv .venv && . .venv/bin/activate
pip install -e ".[test]"
pytest -q
```

Claude Desktop bundle (needs the npm package built first):

```bash
(cd packages/npm && npm ci && npm run build)
(cd packages/mcpb && npm ci && npm run build)
```

CI runs all three on every pull request, with the Python tests against both mcp 1.x and 2.x.

## Pull requests

- Keep a change to one topic and describe what it fixes or adds.
- Add a line under `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md) for anything a user would notice.
- When you change how a client connects, update the README section for that client and, if it
  applies, `llms-install.md`.

## Security

Please report vulnerabilities privately; see [SECURITY.md](SECURITY.md).
