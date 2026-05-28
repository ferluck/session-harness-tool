# session

A CLI tool for managing sessions across multiple AI coding harnesses (OpenCode, Claude Code, Codex, Gemini, Antigravity).

## Overview

`session` provides a unified interface to launch, track, resume, and manage sessions from different AI terminal agents. It stores session metadata in a local SQLite database at `~/prj/harness-sessions/sessions.db`.

## Supported Harnesses

| Harness | Binary | Resume Command |
|---------|--------|----------------|
| opencode | `opencode` | `opencode -s <session_id>` |
| claude | `claude` | `claude --resume <session_id>` |
| codex | `codex` | `codex resume <session_id>` |
| gemini | `gemini` | `gemini --resume <session_id>` |
| antigravity | `agy` | `agy --conversation <session_id>` |

`agy` is accepted as an alias for `antigravity` in `launch` and `register`.

## Installation

```bash
cp session ~/.local/bin/session
chmod +x ~/.local/bin/session
```

## Configuration

By default, sessions and the SQLite database are stored under:

```bash
~/prj/harness-sessions
```

To change this, create a `.env` file next to the `session` script:

```bash
SESSION_BASE_DIR=~/prj/my-harness-sessions
```

The `SESSION_BASE_DIR` environment variable also works and takes precedence over
the `.env` file.

## Commands

### `session launch <harness> <name> [directory]`

Launch a new session in a harness. Captures the session ID from the harness exit output and stores it in the database.

- If `directory` is a relative path, it creates a named (durable) session directory under `<SESSION_BASE_DIR>/<harness>/<directory>`.
- If `directory` is an absolute path, it uses that directory directly.
- If omitted, a temporary (scratch) directory with a random UUID name is created.

```bash
session launch opencode "my feature work" my-feature
session launch codex "existing project" /storage/prj/my-project
session launch gemini "gemini project" /storage/prj/my-project
session launch antigravity "antigravity project" /storage/prj/my-project
session launch agy "antigravity project" /storage/prj/my-project
session launch codex "quick fix"  # scratch session
```

### `session register <harness> <session_id> <name> <directory>`

Register an existing session that was started outside of this tool.

```bash
session register opencode ses_abc123 "existing work" /path/to/project
session register codex some-uuid-id "codex session" /path/to/dir
session register gemini some-uuid-id "gemini session" /path/to/dir
session register antigravity some-uuid-id "antigravity session" /path/to/dir
```

### `session list [-a|--all]`

List tracked sessions. Shows the 20 most recent by default. Durable and scratch sessions are displayed separately.

```bash
session list
session list -a  # show all
```

Output columns: `HARNESS`, `SESSION_ID`, `NAME`, `DIRECTORY`, `UPDATED`

Session IDs and directories are shown in full so they can be copied directly
into other commands.

### `session resume <session_id>`

Resume a tracked session. Supports partial session ID matching. Changes to the session's directory and execs the appropriate harness resume command.

```bash
session resume ses_abc123
session resume abc1  # partial match
```

### `session remove <session_id> [-f|--force]`

Remove a session from the registry. For scratch sessions, also deletes the directory (with confirmation unless `--force`).

```bash
session remove ses_abc123
session remove ses_abc123 -f
```

### `session scratch purge [-f|--force]`

Remove all scratch sessions and their directories.

```bash
session scratch purge
session scratch purge -f  # skip confirmation
```

## How Session ID Capture Works

When `session launch` runs a harness, it wraps the process with `script(1)` to capture terminal output. After the harness exits, it parses the last 4KB of output using regex patterns to extract the session ID that each harness prints on exit:

- **opencode**: matches `opencode -s ses_...`
- **claude**: matches `claude --resume <uuid>`
- **codex**: matches `codex resume <id>`
- **gemini**: matches `gemini --resume <id>` or `gemini -r <id>`
- **antigravity**: matches `agy --conversation <id>`

If no session ID is captured (e.g., the session was aborted immediately), nothing is recorded.

## Database

Sessions are stored in SQLite at `~/prj/harness-sessions/sessions.db` with the schema:

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Auto-increment primary key |
| harness | TEXT | opencode, claude, codex, gemini, or antigravity |
| session_id | TEXT | ID from the harness |
| name | TEXT | User-provided session name |
| directory | TEXT | Working directory path |
| durable | INTEGER | 1 = named directory, 0 = scratch |
| created_at | TEXT | ISO 8601 timestamp |
| updated_at | TEXT | ISO 8601 timestamp |

## Requirements

- Python 3.8+
- `script` command (standard on Linux/macOS)
- At least one supported harness installed
