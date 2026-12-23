---
name: neetoauth
description: >
  Manage NeetoAuth from the command line.
  Use when the user asks about operations exposed by the NeetoAuth CLI.
---

## Prerequisites

Run `neetoauth doctor` to check authentication and connectivity.
If not authenticated, run `neetoauth login`.

## Authentication & multi-subdomain

Credentials for every logged-in subdomain are stored together in
`~/.config/neetoauth/auth.json`. A command that talks to the API picks which
subdomain to use by these rules:

- 0 subdomains authenticated → every credential-using command errors with
  "Not authenticated. Run 'neetoauth login' to authenticate.".
- 1 subdomain authenticated → that one is the implicit default; `--subdomain`
  may be omitted.
- 2+ subdomains authenticated → **`--subdomain <name>` is required** on every
  credential-using command, including `doctor`. The error lists every
  authenticated subdomain so the agent can offer a choice.

`login` / `logout` / `whoami` have dedicated behavior:

| Command | Behavior |
|---|---|
| `neetoauth login --subdomain <name>` | Adds or refreshes the entry for `<name>`. No flag → prompts for the subdomain. |
| `neetoauth logout --subdomain <name>` | Removes that one entry. |
| `neetoauth logout --all` | Removes every entry. |
| `neetoauth logout` (no flag) | Removes the only entry if exactly one is authenticated; errors if multiple. |
| `neetoauth whoami` | Lists every authenticated account. Marks the entry `(default)` when exactly one. |
| `neetoauth whoami --subdomain <name>` | Shows just that one. |

## Global flags (persistent on every command)

| Flag | Purpose |
|---|---|
| `--subdomain <name>` | Select which authenticated subdomain the command targets. Required when multiple are authenticated. |
| `--json` | Force JSON envelope output even on a TTY. |
| `--quiet` | Emit only the raw payload — no envelope, no breadcrumbs. For action commands (create/update), emits just the resource identifier; `delete` emits `success`. Designed for scripting. |
| `--toon` | Emit TOON (Token Optimized Output Notation). Preferred for feeding list/show output back to an LLM; ~30–60% fewer tokens than JSON. |

Precedence if multiple are set: `--toon` > `--quiet` > `--json` > pretty.

## Output modes & response envelope

**Pretty (default on a TTY)** — tables for arrays, key-value for objects,
breadcrumbs appended. Not intended for machine consumption.

**JSON envelope** (non-TTY, or `--json`):
```json
{
  "data": <resource body>,
  "breadcrumbs": [{ "label": "List", "command": "neetoauth <resource> list" }],
  "pagination": {
    "current_page_number": 1,
    "total_pages": 10,
    "total_records": 250
  }
}
```
`breadcrumbs` is omitted when empty. `pagination` is present only for list
commands.

**Quiet** (`--quiet`) — `data` contents only, no envelope. For action
commands `PrintQuiet` unwraps a single-key wrapper and prints the first of
`sid` / `id` / `name`. For `delete` it prints `success`.

**TOON** (`--toon`) — same data as JSON, re-encoded into TOON. Shape is
equivalent but whitespace/keys are compressed. Parse by re-reading keys as
you would JSON.

### Pagination

List commands accept `--page` (1-indexed) and `--page-size` (max 100).
The envelope's `pagination` field always exposes:
`current_page_number`, `total_pages`, `total_records`. Agents should loop
by incrementing `--page` until `current_page_number == total_pages`.

## Discovery

The full, always-accurate command tree (including any flags added after
this skill was built) is available as JSON:

```bash
neetoauth commands
```

Each catalog entry has `command`, `description`, optional `flags` (with
`name`, `type`, `default`, `description`, `required`), and `subcommands`.
Use this whenever a user asks about a flag or command not covered below.

## Diagnostics & IDE setup

| Command | Purpose |
|---|---|
| `doctor` | Auth check + API reachability + version. Uses `--subdomain` when multiple are authenticated. |
| `version` | Print CLI version / commit / build date. |
| `update` | Update the CLI to the latest version (auto-detects brew / shell / PowerShell install). |
| `commands` | Emit the full command/flag catalog as JSON. |
| `setup claude` | Install NeetoAuth plugin into Claude Code (`plugin.json`, hooks, this SKILL.md). |
| `setup cursor` / `windsurf` / `copilot` / `gemini` / `codex` | Write NeetoAuth rule files into the current project directory; re-run after an upgrade to refresh them. |

## Environment variable override

Set `NEETOAUTH_BASE_URL` to point the CLI at a staging or local server:

```bash
export NEETOAUTH_BASE_URL=http://acme.lvh.me:8980
neetoauth login --subdomain acme
```

## Error surface

Every command exits non-zero on failure and writes a single-line message to
stderr. Common errors the agent should expect:

- `Not authenticated. Run 'neetoauth login' to authenticate.` — empty credential store.
- `Multiple subdomains authenticated (acme, beta); specify --subdomain.` — pick one.
- `Not authenticated for "foo". Authenticated subdomains: acme, beta.` — bad `--subdomain`.
- `required flag(s) "xxx" not set` (from cobra) — missing required flag.
- API errors come through with the server's message body; inspect the
  JSON envelope (or the `--quiet` payload) for `error` / `errors` / `notice`
  keys and any suggestions the API returns.

## Resource reference

The CLI wraps NeetoAuth's external team-member API
(`/api/external/v2/...`). Two resources are exposed.

### Team members (`neetoauth users`)

| Command | Required flags / args | Optional flags | Returns |
|---|---|---|---|
| `users list` | — | `--page`, `--page-size` | `{ "data": [{ email, role, first_name, last_name }, …] }` (one entry per **active** workspace member). |
| `users create` | `--email *`, `--role *` | `--first-name`, `--last-name`, `--app <product>:<role>` (repeatable), `--json-file <path>` | `201 Created` with the added user as `{ "data": { email, role, first_name, last_name, apps: [...] } }`. Quiet mode emits the email address. |
| `users delete <email>` | `<email>` (positional) | — | `204 No Content`; the CLI prints `Removed <email> from the workspace.` Quiet mode emits `success`. |

Notes for `users create`:
- `--role` accepts the workspace-wide role (`owner`, `non_owner`).
- Each `--app` flag value is `name:role`. Example:
  `--app cal:admin --app form:member`. Take the names from
  `products list`: they do not start with `neeto`.
- `--json-file` accepts either `{ "user": { ... } }` or a flat user
  object; CLI flags override file values.
- No email is sent to the new member. Tell the user to let the person know
  that they can sign in.
- Adding the email of a removed member brings that member back. They keep the
  name they had, and `--first-name` and `--last-name` are ignored.
- The server rejects creating a duplicate active user — capture the
  error envelope when it does.

Notes for `users delete`:
- Soft-deletes the user (`deactivated_at`) and revokes all server-side
  sessions.
- Cannot remove the last owner of an organization — the API returns
  an error envelope explaining why.

### Products (`neetoauth products`)

| Command | Args | Returns |
|---|---|---|
| `products list` | — | `{ "data": [{ "name": "<app_name>", "enabled": true, "roles": ["<role1>", "<role2>", …] }, …] }`. Lists the products the workspace can see, enabled or not; products hidden from the workspace, such as ones still in private production, are left out. Use the `name`/`roles` pairs of an enabled product to construct valid `--app` values for `users create`. |
| `products enable` | `--product <name> *` | A confirmation message. Turns the product on for the workspace. |
| `products disable` | `--product <name> *` | A confirmation message. Turns the product off for the workspace. |

Notes for `neetoauth products`:
- `roles` is an empty list for a product that has not published any roles
  to this workspace yet.
- `--product` is the documented way to name the product. A bare positional
  argument (`neetoauth products enable cal`) still works for compatibility
  with 1.2.0, but passing both forms at once is an error.
- The product name is matched case-insensitively, so `cal` and `Cal` both
  work for `enable` and `disable`.
- A name that the workspace does not have at all returns an error naming
  the product.

### Typical agent flow

1. `neetoauth doctor` — confirm auth is healthy.
2. `neetoauth products list --toon` — discover what apps exist in this
   workspace, which are enabled, and what roles each one exposes.
3. `neetoauth users list --toon` — see who is already a member.
4. `neetoauth users create --email new@x.com --role non_owner --app cal:admin --quiet`
   — add the member, then read the printed identifier.
5. `neetoauth users delete new@x.com --quiet` — remove if needed.
