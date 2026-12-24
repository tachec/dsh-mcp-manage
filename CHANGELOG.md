# Changelog

## 1.4.1 — 2026-12-24

### Changed

- The plugin page title, Settings section, sidebar entry and main page heading
  are now **MCP管理器 / MCP Manager** (previously **MCP 管理 / MCP manager** and
  **MCP 服务器**). The bundled locale metadata, READMEs, shortcut copy and
  patch comments follow the new name.

## 1.4.0 — 2026-12-24

### Added

- DeepSeek Harness 0.4.x support. `engines.dsh` now declares
  `>=0.2.2-rc.1 <0.3.0 || ^0.3.0-rc.2 || ^0.4.0-alpha.1`.
- Managed servers keep and edit the 0.4 `toolLoading` (`eager` / `on-demand`)
  and `oauth` fields; toggling or updating another field no longer strips them.
- Statically composed `@deepseek-ai/dsh-mcp-manager/server` rows are listed,
  toggled and edited beside `@deepseek-ai/dsh-mcp-client` rows. Static edits
  keep `toolLoading` and `oauth` for both row types, and the client-row-only
  `expandTemplates`, `maxInstructionBytes`, `failOnStartupError` and
  `catalogDescriptionMaxLength` fields for `@deepseek-ai/dsh-mcp-client`.
- The page renders the 0.4 `waiting-authorization` status and OAuth credential
  key, and active on-demand rows show their loading mode.

### Changed

- The management route registers without the extra label argument, matching
  the 0.4 `webServer.register(route)` signature.

## 1.3.1 — 2026-12-15

### Fixed

- Settings actions failed with `not-admitted` on DSH 0.3.0-rc.2. The Host
  admits the route and passes the admitted Peer to the handler as its trailing
  argument; the handler now reuses that Peer (requiring the owner principal)
  instead of admitting the same request a second time, which re-ran the login
  check and could refuse an already admitted request. Hosts without the Peer
  argument keep the `connection.admit()` and `authorizeIndex()` fallbacks.

## 1.3.0 — 2026-12-14

### Added

- DeepSeek Harness 0.3.x support. The API route now authenticates through
  `connection.admit()`, the request gate DSH 0.2.3 introduced, and keeps the
  older `connection.authorizeIndex()` path so one bundle still serves 0.2.x.
- `engines.dsh` declares both supported lines:
  `>=0.2.2-rc.1 <0.3.0 || ^0.3.0-rc.2`.

### Fixed

- Every management request answered `503 host-auth-unavailable` on DSH 0.2.3
  and later, because `connection.authorizeIndex()` was removed. The gate now
  reports the Host's own rejection status (`401`, `403`, or `503`).
- The live tool list under each server was empty on 0.2.3 and later, because
  the tool registry no longer exposes `definitions()`; the page reads
  `getAll()` and falls back to `definitions()` on older hosts.

## 1.2.3 — 2026-11-30

### Fixed

- `exports` now publishes `./package.json`, so a resolver without Loader
  internals can locate the manifest with `resolve('<package>/package.json')`
  instead of failing with `ERR_PACKAGE_PATH_NOT_EXPORTED`.
- Added `.gitattributes` (`* text=auto eol=lf`) so the published tarball, the
  repository, and a fresh checkout all carry the same line endings.

## 1.2.2 — 2026-11-30

### Fixed

- The client bundle now registers under the manifest package name
  `@tachec/dsh-mcp-manage` instead of the unscoped `dsh-mcp-manage`. The browser
  module system matches a factory to its boot-graph row by resolved package
  name, so the 1.2.1 bundle loaded but left the row unregistered and the page
  reported `loaded without registering "@tachec/dsh-mcp-manage" via
  __ModuleLoader__.load`.
- The client render smoke test now compares the registration id with the
  package name from `package.json` instead of a hard-coded alias, so the same
  rename cannot pass CI again.

## 1.2.1 — 2026-11-29

### Fixed

- The bundle row now names the scoped package `@tachec/dsh-mcp-manage`. Installing
  from npm puts the package under `node_modules/@tachec/`, where the previous
  unscoped row name could not be resolved, so the bundle failed to load.
- README install paths now point at the published npm package instead of claiming
  the unscoped name was reserved.

## 1.2.0 — 2026-11-21

### Changed

- Renamed the package, bundle row, management route, settings section, main
  panel key, sidebar entry and preference directory from `dsh-mcp-hub` to
  `dsh-mcp-manage`.
- Repository metadata now points at
  `https://github.com/tachec/dsh-mcp-manage`; the README install paths and the
  community submission entry use the new name.
- The plugin list title is now **MCP manager / MCP 管理**.

## 1.1.0 — 2026-11-20

### Added

- Sidebar shortcut: an optional **MCP** entry in the DSH sidebar that opens the
  manager as a global main panel, controlled by a switch on the page.
- Host-backed sidebar preference (`$DSH_HOME/dsh-mcp-hub/preferences.json`) with
  a browser-local cache so the entry registers synchronously at boot.
- Main-panel page layout with its own title, padding and max width.
- Per-server enable/disable, probe and restart actions with per-card progress
  and error feedback.
- JSON editing for managed servers, prefilled from the current configuration.
- Localized error messages driven by the Host's stable error codes.
- `test/host-smoke.mjs` and `test/client-render-smoke.mjs`, run with `npm test`.
- Chinese README as the default document, an English `README.en.md`, an MIT
  license, and a repository `.gitignore`.

### Fixed

- The primary Add/Save buttons kept a near-white theme fill in dark mode and hid
  white text; they now use a stable blue fill with a high-contrast ink.
- The injected stylesheet was created once and never refreshed on a plugin
  reload, so later layout rules were missing until a full page refresh.
- Static-row toggles now report when a change needs a restart.
- Long command/URL/error strings wrap inside cards.

## 1.0.0 — 2026-11-20

### Added

- Initial release.
- Managed MCP servers through `@deepseek-ai/dsh-mcp-manager`: add (form or
  JSON), edit, delete, enable/disable, probe, restart, live status and tools.
- Static `@deepseek-ai/dsh-mcp-client` rows: inspect, enable/disable, edit.
- Import from Claude Desktop, Cursor, VS Code, Windsurf, Cline, Roo Code, Trae
  and Claude Code configuration files.
- Settings section **MCP** with bilingual copy and a plugin icon.
