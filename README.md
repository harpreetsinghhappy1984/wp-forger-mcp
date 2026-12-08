<p align="center">
  <img src="icon.svg" width="120" alt="WPForge MCP">
</p>

<h1 align="center">WPForge MCP</h1>

<p align="center">
  <b>Build, audit, release and ship WordPress plugins from any AI agent.</b><br>
  19 expert playbooks · real static analysis · one-command releases · WP.org pre-flight
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/wpforge-mcp"><img src="https://img.shields.io/npm/v/wpforge-mcp?color=F2994A" alt="npm"></a>
  <img src="https://img.shields.io/badge/MCP-server-0B3D5C" alt="MCP">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">
</p>

---

Most "WordPress AI" tools just paste docs into the context. **WPForge reads your plugin.** It finds the unescaped `echo $_GET`, the AJAX handler with no nonce, the `Stable tag` that doesn't match your header, and the missing *External services* section that gets you rejected on WordPress.org. Then it hands your agent the exact playbook to fix it.

```text
You:    Audit ~/sites/acme/wp-content/plugins/acme-forms and fix what's real.
Agent:  → wpforge_audit         Health score 41/100 (F) · 2 critical · 6 high
        → wpforge_get_skill     wp-plugin-audit
        → (fixes 8 verified issues, skips 2 false positives)
        → wpforge_release       1.4.2 → 1.4.3 (dry run → apply)
        → wpforge_wporg_preflight   🚀 GO
```

## What's inside

| | |
|---|---|
| 🧠 **Knowledge** | 19 playbooks + 70 reference docs covering the whole plugin lifecycle: build tools, WPCS, PHPStan stubs, `dbDelta`, Action Scheduler, multisite, i18n, email, JSON-LD, WooCommerce (HPOS, gateways, blocks), Freemius, testing, CI/QA, GitHub flow, releases, WP.org submission. BM25 search + task routing. |
| 🔍 **Analyzers** | Security (25+ rules, incl. nonce & capability checks *inside* the AJAX/admin-post handler body, REST `permission_callback`, SQLi, XSS, LFI, object injection, SSRF, secrets), i18n, header/metadata, version drift, readme.txt, WP.org guideline checks. |
| 🚀 **Actions** | Version bump across header, constant, readme, changelogs, `package.json`, `composer.json`, POT, as a diff first. Scaffolds a secure plugin boilerplate, PHPCS, PHPUnit, CI matrix, WP.org deploy workflow. |
| 🌐 **Live WP.org data** | Latest WordPress version, slug availability, competitor stats. |
| 📊 **Reports** | Health score 0–100 with a grade, Markdown/JSON for agents, plus a branded standalone **HTML report** for clients. |

## Install

Requires Node 18+.

<details open><summary><b>Claude Code</b></summary>

```bash
claude mcp add wpforge -- npx -y wpforge-mcp
```
</details>

<details><summary><b>Claude Desktop</b> (<code>claude_desktop_config.json</code>)</summary>

```json
{
  "mcpServers": {
    "wpforge": { "command": "npx", "args": ["-y", "wpforge-mcp"] }
  }
}
```
</details>

<details><summary><b>Cursor</b> (<code>.cursor/mcp.json</code>) · <b>Windsurf</b> · <b>Cline</b></summary>

```json
{
  "mcpServers": {
    "wpforge": { "command": "npx", "args": ["-y", "wpforge-mcp"] }
  }
}
```
</details>

<details><summary><b>VS Code / GitHub Copilot</b> (<code>.vscode/mcp.json</code>)</summary>

```json
{
  "servers": {
    "wpforge": { "type": "stdio", "command": "npx", "args": ["-y", "wpforge-mcp"] }
  }
}
```
</details>

<details><summary><b>Codex CLI</b> (<code>~/.codex/config.toml</code>)</summary>

```toml
[mcp_servers.wpforge]
command = "npx"
args = ["-y", "wpforge-mcp"]
```
</details>

<details><summary><b>Gemini CLI</b> (<code>~/.gemini/settings.json</code>)</summary>

```json
{ "mcpServers": { "wpforge": { "command": "npx", "args": ["-y", "wpforge-mcp"] } } }
```
</details>

<details><summary><b>Docker</b></summary>

```bash
docker build -t wpforge-mcp .
docker run -i --rm -v "$PWD:/work" wpforge-mcp
```
</details>

## Tools

| Tool | What it does | Writes? |
|---|---|---|
| `wpforge_route_task` | Plain-English task → best playbooks + next tools | — |
| `wpforge_search` | BM25 search across all playbooks & references | — |
| `wpforge_list_skills` / `wpforge_get_skill` / `wpforge_get_reference` | Browse and load playbooks (whole or one section) | — |
| `wpforge_audit` | Everything below in one scored report (+ optional HTML) | HTML only if asked |
| `wpforge_security_scan` | XSS, SQLi, CSRF, authz, REST, LFI, path traversal, object injection, SSRF, secrets, uploads, CDN assets | — |
| `wpforge_i18n_check` | Text domain, literals, interpolation, translator comments, placeholder order | — |
| `wpforge_version_check` | Every version source in one table, drift flagged | — |
| `wpforge_readme_check` | readme.txt vs WP.org rules + plugin header + live latest WP | — |
| `wpforge_wporg_preflight` | GO / NO-GO for WordPress.org with blockers + slug check | HTML only if asked |
| `wpforge_release` | Sync & bump versions, changelog, upgrade notice. **Dry-run by default** | with `apply: true` |
| `wpforge_scaffold` | `plugin`, `phpcs`, `phpunit`, `github-ci`, `release-workflow`, `distignore`, `readme`, `uninstall`. **Preview by default**, never overwrites | with `write: true` |
| `wpforge_wporg_plugin` / `wpforge_wporg_search` | Live WordPress.org data for any slug or search term | — |

**Prompts:** one per playbook (e.g. `/wp-woocommerce`), plus the workflows `ship-it`, `security-review` and `new-plugin`.
**Resources:** `wpforge://skills`, `wpforge://skills/{name}`, `wpforge://skills/{name}/references/{file}`.

## Use it in CI too

The same engine runs as a CLI. It exits with code `1` when critical/high issues exist:

```bash
npx wpforge-mcp --audit ./my-plugin                 # Markdown
npx wpforge-mcp --audit ./my-plugin --json          # machine-readable
npx wpforge-mcp --audit ./my-plugin --html report.html
```

Silence a reviewed line with a `// wpforge-ignore` comment.

## Configuration

| Env var | Purpose |
|---|---|
| `WPFORGE_ALLOWED_ROOTS` | Restrict which folders tools may read/write (`:`-separated) |
| `WPFORGE_OFFLINE=1` | Never call api.wordpress.org |
| `WPFORGE_LATEST_WP` | WordPress version to assume when offline |
| `WPFORGE_BRAND_FILE` | Path to an alternative `brand.json` (white-label) |
| `WPFORGE_KNOWLEDGE_DIR` | Use your own playbook folder (same `skills/<name>/SKILL.md` layout) |

### White-label for your agency

All naming, the URI scheme, tool prefix, colors and report footer come from [`brand.json`](brand.json). Point `WPFORGE_BRAND_FILE` at your own copy and every tool, prompt and HTML report carries your brand.

## Development

```bash
npm install
npm run build
npm test            # end-to-end tests over the real MCP protocol
npm run inspect     # MCP Inspector UI
```

Add or edit playbooks in `knowledge/skills/<name>/SKILL.md` (+ `references/`). They're indexed automatically at start-up.

## Credits

The knowledge base is built on [wp-dev-skills](https://github.com/mralaminahamed/wp-dev-skills) (MIT). WordPress® is a trademark of the WordPress Foundation; this project is not affiliated with or endorsed by it.

MIT © Al Amin Ahamed
