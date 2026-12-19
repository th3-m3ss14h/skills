---
name: obsidian
description: Read, search, create and surgically edit notes in the user's Obsidian vault through the obsidian-local-rest-api MCP server (bridged by mcp-remote). Use whenever the user mentions Obsidian, their vault, notes, daily notes, tags, frontmatter, backlinks, or asks to save/recall/organize knowledge in notes.
tags: obsidian, notes, vault, markdown, mcp, knowledge-base, pkm
---

# Obsidian vault access

The vault is reached over MCP via the **obsidian-local-rest-api** plugin's built-in MCP server (Streamable HTTP at `/mcp/`), bridged to stdio with **mcp-remote**. Tools are the `vault_*`, `search_*`, `tag_list`, `command_*`, `open_file`, `active_file_get_path`, `events_*` family. Depending on the client they may show up prefixed with the server name (e.g. `obsidian__vault_read`); the bare names below are what matter.

## Hard facts

- Obsidian itself must be running with the vault open, and the plugin enabled. If tools fail with connection refused / timeout / ECONNREFUSED, that's almost always Obsidian being closed. Say so; don't retry in a loop.
- All paths are **vault-relative** (`projects/foo.md`, never absolute, no leading `/`, no `..`).
- The config directory (`.obsidian/`) is blocked for read and write. Don't try. It holds plugin code and the API key.
- Wrong credentials 10x/minute gets the source throttled with HTTP 429 (`Retry-After`). If you see 401/403/429 on every call, stop and tell the user the bearer token or mcp-remote header config is wrong. Do not hammer it.
- Never print, log, or echo the API key. It lives in the mcp-remote config (`--header "Authorization: Bearer …"`, `--header-file`, or an env var).

## Tool cheat sheet

| Need | Tool | Key args |
|---|---|---|
| Browse | `vault_list` | `path` (omit for root); dirs end in `/` |
| Read note | `vault_read` | `path`; optional `targetType`+`target`+`scope` for just a section |
| Structure of a note | `vault_get_document_map` | `path` → headings tree, block IDs, frontmatter keys, `version` |
| Create / overwrite | `vault_write` | `path`, `content`, `ifNoneMatch:"*"` (create only) or `ifMatch` (overwrite only that version) |
| Append to end | `vault_append` | `path`, `content` (creates file if missing) |
| Targeted edit | `vault_patch` | `path`, `targetType`, `target`, `operation`, `content`/`value` |
| Full-text search | `search_simple` | `query`, `maxResults`, `maxMatchesPerFile`, `contextLength` |
| Metadata search | `search_query` | `query` = JsonLogic object |
| Tags | `tag_list` | none; tags with counts |
| Move/rename | `vault_move` | `path`, `destination` (ending `/` keeps filename); updates links |
| Copy | `vault_copy` | `path`, `destination` |
| Delete | `vault_delete` | `path`; goes to trash unless `permanent:true` |
| What's open now | `active_file_get_path` | errors if nothing open |
| Show file in UI | `open_file` | `path`, `newLeaf` |
| Palette commands | `command_list`, `command_execute` | `commandId` |
| Attachments | `vault_read_binary` | images come back as viewable image blocks |

`vault_read` returns `content`, `path`, `tags`, `frontmatter` (parsed), `stat`, `links`, `backlinks`, `unresolvedLinks`, and `version`. Link fields can be incomplete right after Obsidian starts while it indexes.

## Workflow rules

1. **Orient before editing.** For any existing note you're going to change: `vault_get_document_map` first (cheap, gives you valid heading paths + `version`), then edit. Don't `vault_read` a huge note just to change one section. Read the section with `targetType`/`target`.
2. **Prefer the smallest write.** `vault_patch` > `vault_append` > `vault_write`. `vault_write` replaces the whole file silently unless you pass `ifMatch`/`ifNoneMatch`, so a casual overwrite can nuke a note.
3. **Use preconditions.** Pass `ifMatch` with the `version` you last saw for edits to existing notes; pass `ifNoneMatch:"*"` when creating so you can't clobber an existing file. On a 412 / version-conflict error, re-read and redo the edit against current content. Don't force it.
4. **Creating notes:** check the target doesn't exist (`vault_list` the folder, or just use `ifNoneMatch:"*"`). Missing parent folders are created automatically. Include `.md` in the path.
5. **Deletes and moves:** confirm with the user before `vault_delete` or overwriting moves. Never pass `permanent:true` unless they explicitly ask for permanent deletion. `vault_move` is the right tool for renames since it rewrites links; don't emulate it with copy+delete.
6. **`command_execute` runs arbitrary Obsidian commands** (any plugin's too). Treat as destructive. `command_list` first, run only what the user asked for.

## vault_patch specifics

Instruction = `operation` (`replace` | `prepend` | `append` | `delete`) applied to a `scope` (`content` default | `marker` | `markerAndContent` | `parent`) of a target.

- `targetType`: `heading`, `block`, or `frontmatter`.
- **Heading target is always an array** of heading texts from the top down: `["Work","Meetings"]`. A bare string is rejected, even for one top-level heading. `null` targets the document root.
- Duplicate headings/block IDs carry an invisible marker suffix in `vault_get_document_map`. Copy those keys **verbatim** from the map; never retype them.
- **Block target:** bare block id, no `^`.
- **Frontmatter target:** the key name; put the new value in `value` (arbitrary JSON, so arrays/numbers/booleans work), not `content`.
- Payload goes in exactly one field: `content` (string), `value` (JSON), or `destination` (heading move).
- Heading levels inside `content` are **relative** to the target. A leading `#` becomes a direct child. Don't count `#`s yourself.
- Whitespace is normalized for you: `append`/`prepend` always land as their own block. To extend an existing list instead, use `within` (index of a top-level block in that section, `-1` = last) and lead with `\n`, e.g. `content:"\n- new item"`. Read first to know the block indices and pair with `ifMatch`.
- `createTargetIfMissing:true` makes a missing heading/frontmatter key on the fly. `rejectIfContentPreexists:true` makes appends idempotent-ish.

Examples (arg shapes):

```json
{"path":"journal/2026-12-19.md","targetType":"heading","target":["Log"],"operation":"append","content":"- 14:05 did the thing"}
{"path":"projects/x.md","targetType":"frontmatter","target":"status","operation":"replace","value":"done"}
{"path":"projects/x.md","targetType":"heading","target":["Tasks"],"within":-1,"operation":"append","content":"\n- [ ] new task"}
```

## Searching

- `search_simple` is Obsidian's fuzzy search, each word matched separately, so use **distinctive** terms. Defaults cap output at 20 files / 10 matches each; a trailing `[Search results limited: …]` block tells you what was cut. Raise `maxResults`/`maxMatchesPerFile` only if needed, because results land in your context.
- `search_query` takes a JsonLogic object evaluated per note against `{path, content, tags, frontmatter, stat:{ctime,mtime,size}, links, backlinks, unresolvedLinks}`. Truthy = match. Extra operators: `glob`, `regexp`.

```json
{"in": ["work", {"var": "tags"}]}
{"==": [{"var": "frontmatter.status"}, "done"]}
{"glob": ["journal/*", {"var": "path"}]}
{">": [{"var": "stat.mtime"}, 1704067200000]}
{"!": {"missing": ["frontmatter.aliases"]}}
{"and": [{"in":["work",{"var":"tags"}]}, {"regexp":["^projects/",{"var":"path"}]}]}
```

Gotcha: a query that *selects a value* (`{"var":"frontmatter.aliases"}`) drops notes where it's empty. Test presence with `missing`, not with a bare `var`. `stat.mtime` is epoch **milliseconds**.

## Binary files

- `vault_read` refuses non-UTF-8; `vault_write`/`vault_append` refuse image/audio/video/PDF/font/archive extensions (SVG is fine, it's text). Never round-trip an attachment through text tools.
- `vault_read_binary` for attachments: raster images are downscaled and returned as an image you can look at; other files come back as a signed link (if signed URLs are on) or embedded bytes under 512 KiB. Bigger than that and it refuses, so tell the user to use the REST endpoint directly.
- There is no upload-through-the-model tool. `vault_get_upload_url` gives a one-shot signed `PUT` URL plus a ready `curl` command to run from a shell.

## Troubleshooting the mcp-remote bridge

If tools are missing or every call errors, the problem is almost certainly the bridge config, not the vault. Things that actually bite:

- **Self-signed cert.** The plugin's HTTPS port (27124) uses a locally generated CA. Node rejects it unless the mcp-remote process has `NODE_EXTRA_CA_CERTS=/path/to/obsidian-local-rest-api.crt` (download from `https://127.0.0.1:27124/obsidian-local-rest-api.crt`) or, lazily, `NODE_TLS_REJECT_UNAUTHORIZED=0` in its `env`. Alternative: enable the plugin's HTTP server and point at `http://127.0.0.1:27123/mcp/` with `--allow-http`.
- **Kill the OAuth attempt.** Obsidian authenticates with a static bearer key and has no OAuth. Without `--no-oauth`, a 401 makes mcp-remote try an OAuth flow and pop a browser. Add `--no-oauth` so a bad key fails fast and clearly.
- **Header with a space.** Some clients mangle spaces inside `args`. Use `"Authorization:${OBSIDIAN_AUTH}"` (no space after the colon) with `"OBSIDIAN_AUTH": "Bearer <key>"` in `env`, or `--header-file /abs/path/headers.txt` (`Authorization: Bearer <key>`, one per line), which also keeps the key out of the process list. Use absolute paths; `~` and `$HOME` are not expanded.
- **Trailing slash.** URL is `…/mcp/`, with the slash.
- **Transport.** The default `http-first` is correct. This endpoint is Streamable HTTP, not SSE. Don't pass `--transport sse-only`.
- **Dropped sessions / idle disconnects:** add `--keep-alive`. Debug with `--debug` (log at `~/.mcp-auth/<hash>_debug.log`).
- **Port clash:** a second vault open at the same time can't bind the same default ports. Each vault needs its own port in plugin settings (and its own mcp-remote entry).
- **Stale tool list:** if the user installs/removes an Obsidian plugin that adds MCP tools, the bridge may need a restart to re-list.

Known-good shape:

```json
{
  "command": "npx",
  "args": [
    "-y", "mcp-remote@latest",
    "https://127.0.0.1:27124/mcp/",
    "--header", "Authorization:${OBSIDIAN_AUTH}",
    "--no-oauth", "--keep-alive"
  ],
  "env": {
    "OBSIDIAN_AUTH": "Bearer <api-key from Obsidian → Settings → Local REST API>",
    "NODE_EXTRA_CA_CERTS": "/absolute/path/obsidian-local-rest-api.crt"
  }
}
```

## Etiquette with the user's notes

- Match the vault's existing conventions (folder layout, frontmatter keys, tag style, `[[wikilinks]]`, daily-note format). Look at a neighboring note before inventing structure.
- Use `[[wikilinks]]` for internal references, not markdown links, unless the vault already does otherwise.
- Don't reorganize, rename, or mass-edit unprompted. Report what you changed: path plus what section/field.
- When summarizing search hits, cite note paths so the user can jump to them (`open_file` if they want it shown in the UI).
