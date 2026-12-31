# Lua

Matchmaker embeds a Lua 5.4 runtime for inline `#!lua` scripts and `@file.lua` script files. Each execution runs in an isolated VM with built-in modules for paths, filesystem operations, subprocesses, serialization, terminal prompts, and ANSI styling, alongside Matchmaker's runtime globals.

## Modules

Every Lua execution pre-registers `path`, `fs`, `proc`, `util`, and `lunacolors` (also aliased as `Lunacolors`), available both as globals (`path.join(...)`) and via `require("<name>")`. Blocking interactive runs also register `input`.

### `path`

Path inspection and manipulation without touching the filesystem (except `is_file`, `is_dir`, `is_empty`, `exists`, `lexists`, and `unique`):

| Function | Return type | Meaning |
| --- | --- | --- |
| `path.parent(p)` | `string` | Parent directory (`.` for a bare filename, `""` for `/`) |
| `path.base(p)` | `string` | Final path component |
| `path.stem(p)` | `string` | Filename without its final extension (`foo.tar.gz` → `foo.tar`) |
| `path.ext(p)` | `string` | Final extension without the leading dot (`""` when absent) |
| `path.join(...)` | `string` | Path components joined with the platform separator |
| `path.is_file(p)` | `bool` | Regular-file check following symlinks |
| `path.is_dir(p)` | `bool` | Directory check following symlinks |
| `path.is_empty(p)` | `bool` | Zero-byte file or empty directory check |
| `path.exists(p)` | `bool` | Existence check following symlinks |
| `path.lexists(p)` | `bool` | Existence check without following symlinks (true on broken symlinks) |
| `path.rel(target, base)` | `string \| nil` | Path of `target` relative to `base` |
| `path.unique(p)` | `string` | `p` when free, else the first unused `stem-N.ext` sibling |
| `path.expand_tilde(p)` | `string` | Leading `~` or `~/...` expanded to `$HOME` (`%USERPROFILE%` on Windows) |

### `fs`

Filesystem reads, writes, metadata, symbolic links, and temporary files:

| Function | Return type | Meaning |
| --- | --- | --- |
| `fs.stat(p)` | `table \| nil` | Metadata `{ size, is_file, is_dir, is_symlink, readonly, mtime, mode, executable }` |
| `fs.chmod(p, mode)` | `bool` | Unix permissions update (`0o755`, `"755"`, `"+x"`, or `"-x"`); `false` on non-Unix |
| `fs.mkdir(p, [recursive=true])` | `bool` | Directory creation (including parent directories by default) |
| `fs.readdir(p)` | `table` | 1-indexed array of entry names inside `p` |
| `fs.read(p)` | `string` | Full file contents as a UTF-8 string |
| `fs.write(p, content)` | `bool` | Full file write of `content` to `p` |
| `fs.remove(p, [recursive=false])` | `bool` | File deletion, symlink unlink, or directory removal |
| `fs.copy(src, dst)` | `bool` | File copy from `src` to `dst` |
| `fs.rename(src, dst)` | `bool` | File or directory rename from `src` to `dst` |
| `fs.symlink(src, dst)` | `bool` | Symlink at `dst` pointing to `src` |
| `fs.readlink(p)` | `string` | Target string of symlink `p` |
| `fs.canonicalize(p)` | `string` | Canonical path with symlinks and relative segments resolved |
| `fs.tempdir([prefix="tmp_"])` | `string` | New unique temporary directory path |
| `fs.tempfile([prefix="tmp_"])` | `string` | New unique temporary file path |

`mtime` in `fs.stat(p)` is reported in Unix seconds, and `mode` / `executable` default to `0` and `false` on non-Unix platforms. `prefix` in `fs.tempdir` and `fs.tempfile` accepts only a filename stem without path separators (or `:` on Windows).

```lua
local st = fs.stat(target_path)
if st and not st.executable then
  fs.chmod(target_path, "+x")
end
```

### `proc`

Direct subprocess execution without a shell:

| Function | Return type | Meaning |
| --- | --- | --- |
| `proc.run(prog, [args], [opts])` | `table` | Synchronous run returning `{ ok, code, stdout, stderr }` |
| `proc.spawn(prog, [args], [opts])` | `table` | Detached background spawn returning `{ ok, pid }` |
| `proc.exec(prog, [args], [opts])` | *(none)* | Process replacement on Unix (wait and exit on Windows) |
| `proc.has(prog)` | `bool` | Availability check for `prog` on `PATH` |

`opts` accepts `cwd` (working directory string) and `env` (table of `KEY = VALUE` pairs). `proc.run` also accepts `stdin` (string written to standard input) and `stdio`: `"piped"` (default, captures `stdout` and `stderr`), `"inherit"` (inherits host stdio), or `"tty"` (connects stdio to `/dev/tty`, falling back to inherited stdio). When `stdio` is `"inherit"` or `"tty"`, `stdout` and `stderr` in the result table are `""`.

Use `proc.exec` inside `Become*` actions when handing the terminal to another program so Matchmaker exits instead of staying stacked behind the child process.

```lua
if proc.has("rg") then
  local res = proc.run("rg", { "--files" }, { cwd = "/tmp" })
  if not res.ok then
    error("rg failed (" .. res.code .. "): " .. res.stderr)
  end
end
```

### `util`

Timing, identifiers, timestamps, JSON/TOML serialization, and POSIX shell word helpers:

| Function | Return type | Meaning |
| --- | --- | --- |
| `util.sleep(ms)` | `nil` | Pause for `ms` milliseconds |
| `util.uuid()` | `string` | Random v4 UUID string |
| `util.timestamp([fmt])` | `string` | Zoned timestamp (default), `"unix"`/`"epoch"` seconds, `"ms"`, or `strftime` string |
| `util.json_encode(value)` | `string` | JSON string serialized from `value` |
| `util.json_decode(text)` | `value` | Lua value parsed from JSON |
| `util.toml_encode(value)` | `string` | TOML string serialized from `value` |
| `util.toml_decode(text)` | `value` | Lua value parsed from TOML |
| `util.shq(str)` | `string` | POSIX shell-quoted string |
| `util.split_args(line)` | `table` | 1-indexed array of POSIX-split words (inverse of `util.shq`) |

### `input`

Interactive terminal prompts and nested pickers. `input` is available only in blocking interactive runs (`Execute`, `ExecuteOrConfirm`, `ExecuteAndQuit`, `Become*`, and `--list=N@action`); in background, capture, and row-injection runs, `input` is `nil` and `require("input")` errors.

| Function | Return type | Meaning |
| --- | --- | --- |
| `input.prompt(msg, [default])` | `string \| nil` | Line read from `/dev/tty`, falling back to `default` when empty |
| `input.confirm(msg, [default])` | `bool` | Yes/no prompt on `/dev/tty` (`false` when empty and `default` is omitted) |
| `input.select(items, [prompt])` | `string \| nil` | Fuzzy picker over string array `items`; `nil` when empty or cancelled |

```lua
local choice = input.select({ "json", "toml", "csv" }, "Format:")
if not choice then return end
```

### `lunacolors`

ANSI color and styling helpers for terminal and paged output (also available as `Lunacolors`):

```lua
print(lunacolors.bold("Header"))
print(lunacolors.green("Done: ") .. target_path)
print(lunacolors.format("{bold}{yellow}Warning:{reset} file exists"))
```

- **Formatting**: `lunacolors.format(text)` expands `{tag}` placeholders from `lunacolors.formatColors` and appends a reset code; `lunacolors.version` holds `"v0.2.1"`.
- **Modifiers**: `reset`, `bold`, `dim`, `italic`, `underline`, `invert`, `hidden`, `strikethrough`.
- **Colors**: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, plus bright variants `brightBlack` (`gray`, `grey`), `brightRed`, `brightGreen`, `brightYellow`, `brightBlue`, `brightMagenta`, `brightCyan`, `brightWhite`.
- **Backgrounds**: `<color>Bg` for every foreground and bright color (`blackBg`–`whiteBg`, `brightBlackBg`, `grayBg`, `greyBg`, `brightRedBg`–`brightWhiteBg`).

Calling any style function with no argument returns only its opening ANSI escape sequence.

## Runtime globals

When Matchmaker runs an inline `#!lua` snippet or a `@file.lua` script (see [Execute](/execute)), it injects execution context alongside the built-in modules:

| Global | Type | Availability | Meaning |
| --- | --- | --- | --- |
| `state` | `table` | Always | Picker state snapshot |
| `env` | `table` | Always | `MM_*`, `FZF_*`, and `[envs]` variables |
| `os.exit([status])` | function | Always | Chunk exit (`true`/`nil` → `0`, `false` → `1`, integer `n` → `n`) without exiting `mm` |
| `inject(line)` | function | `start.command`, `Reload*`, `--list` | Row ingestion into the picker instead of stdout |
| `toast(msg)` | function | `Execute*` (except `Become*`), `Transform*`, `Copy*` | Queued `Toast` action (`prefix:message` status template) |
| `toast_pin(msg)` | function | `Execute*` (except `Become*`), `Transform*`, `Copy*` | Queued `ToastPin` action (pinned `prefix:message`, survives navigation) |
| `clear_toast([prefix])` | function | `Execute*` (except `Become*`), `Transform*`, `Copy*` | Queued `ClearToast` action (clears all toasts, or only matching `prefix`) |
| `send_action(spec)` | function | `Execute*` (except `Become*`), `Transform*`, `Copy*` | Immediate dispatch of a single bind action spec |

In `Copy*` runs, a toast emitted via `toast(msg)` is superseded by the `Copied!` status message. Calling `send_action(spec)` dispatches immediately, so the action still runs if the script later exits with `os.exit` or raises an error.

### The `state` table

| Field | Type | Meaning |
| --- | --- | --- |
| `state.query` | `string` | Current search query |
| `state.mode` | `string` | Comma-joined active mode tags |
| `state.raw` | `string \| nil` | Full raw line of the cursor item |
| `state.current` | `table \| nil` | Cursor item columns `[1]..[n]`, also keyed by configured column names |
| `state.selected` | `table` | Array of selected items (each a column table; mirrors `{+}`) |
| `state.position` | `number \| nil` | 0-based index of the cursor item |
| `state.total` | `number` | Total item count |
| `state.matched` | `number` | Matched item count |
| `state.selected_count` | `number` | Selected item count |
| `state.active` | `number` | 1-based index of the focused column |
| `state.args` | `table` | 1-indexed trailing CLI arguments passed after `--` |

### The `env` table

`env` contains Matchmaker-managed environment variables (`MM_*`, `FZF_*`, and `[envs]` entries). To read parent process environment variables such as `EDITOR` or `HOME`, use standard Lua `os.getenv("EDITOR")`.
