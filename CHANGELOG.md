# Changelog

Notable changes to this repository. The MCP tools themselves run on the hosted server
(`https://api.cleanedweb.com/mcp`) and change without a release here; this file covers the
connection settings, plugins and local proxy packages.

Package versions: `@cleanedweb/mcp` (npm) and `cleanedweb-mcp` (PyPI) share a version number.
The Claude Code, Cursor and Gemini CLI plugin manifests carry the repository release version.

## [Unreleased]

### Added
- README: the `update_schedule` and `test_schedule_alert` tools, and Slack alerts on schedules.

### Changed
- Both agent skills: the Web Page Reader is now called the Web Page Content API. `read_page` works as before.

## [1.3.0] - 2026-12-29

### Added
- Both agent skills: how to read one page (a menu, an article, a PDF) as Markdown with the Web Page
  Reader, which `find_api` offers as `read_page`.

### Changed
- Both agent skills are about 45% shorter, so they take less of the agent's context.

## [1.2.0] - 2026-12-17

### Added
- Documented two hosted tools: `describe_api_filters` (a site's live categories and filter values
  for APIs that take filters) and `get_run_changes` (what is new, changed or gone since an earlier
  run). README tool table, both agent skills and the Claude Desktop extension manifest list them.
- README: setup for Zed and Kiro (with an Add to Kiro badge), a quick start, a demo of a real run,
  status badges and links to popular catalog APIs.
- 512×512 transparent logo for directory listings.
- Contributing guide, security policy, code of conduct, issue and pull request templates.

### Changed
- README: Windsurf is now listed as Devin Desktop.
- README: the withdrawn Craigslist Job Listings API link is replaced by the Zillow Properties for
  Sale API.
- Dependabot offers `mcp` major versions again, since the Python proxy supports mcp 1.x and 2.x.
- Development dependencies and GitHub Actions updated (Dependabot).

### Security
- Claude Desktop bundle packaging pins `tmp` to `^0.2.7` (GHSA-7c78-jf6q-g5cm); `cross-spawn`
  updated to 7.1.2; `node-forge` updated to 1.4.4. All are build-time dependencies only.

## [1.1.0] - 2026-11-24

### Added
- Cursor plugin manifest and an Add to Cursor link.
- ChatGPT plugin package: listing, OAuth MCP config, skill and review test cases.
- Postman collection for the REST API, linked to the public Postman workspace.
- Codex plugin install, root `Dockerfile` and `glama.json` so Glama can build and inspect the server.

### Changed
- Gemini CLI extension uses `url` with `type: http` (`httpUrl` is deprecated) and documents the
  `/mcp auth cleanedweb` sign-in step.
- `llms-install.md` tells Cline where to register the server and not to clone or build it.

## Python package 1.0.1 - 2026-11-26

### Fixed
- `cleanedweb-mcp` works with the mcp 2.x SDK as well as 1.x ([#9](https://github.com/cleanedweb/cleanedweb-mcp/issues/9)).
  CI tests both.

## npm package 1.0.1 - 2026-11-21

### Changed
- First `@cleanedweb/mcp` release published through npm trusted publishing, with provenance.

## 1.0.0 - 2026-11-20

### Added
- Connection settings for Claude, ChatGPT, Claude Code (plugin), Cursor, VS Code, Codex,
  Gemini CLI (extension), Windsurf and Cline, and the official MCP registry listing.
- `@cleanedweb/mcp` (npm) and `cleanedweb-mcp` (PyPI): stdio proxies that forward to the hosted
  server, for clients that only start local servers.
- Claude Desktop extension (`.mcpb`) wrapping the npm proxy.
- The `cleanedweb` agent skill, shipped with the Claude Code plugin.
- CI for the npm, Python and `.mcpb` packages; gated npm and PyPI publish workflows.

[Unreleased]: https://github.com/cleanedweb/cleanedweb-mcp/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/cleanedweb/cleanedweb-mcp/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/cleanedweb/cleanedweb-mcp/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/cleanedweb/cleanedweb-mcp/releases/tag/v1.1.0
