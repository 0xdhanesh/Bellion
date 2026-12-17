# mobilePTDocker: MCP usage

- Connects the **mobilePTDocker** image to Claude Code/Desktop, Codex, Grok Build CLI, or Google Antigravity (`agy`).
- Setup examples target local clients running on the same Docker host.
- Maintainer: **0xdhanesh** <dhanesh.professional@gmail.com>

## 1. Prepare the image and workspace

On the host in a Bash/Zsh terminal, from the repository root:

```bash
mkdir -p mobilePTDocker/workspace
docker build -f mobilePTDocker/Dockerfile -t mobileptdocker:latest .
docker info
command -v docker
```

- Run the registration commands below from the directory you want mounted as `/workspace`; `$(pwd)` expands to it.
- JSON/TOML configs need a literal absolute path instead (replace `/ABSOLUTE/PATH/TO/workspace`).
- Use Docker's absolute path if a GUI client cannot find `docker` on its PATH.
- The client launches `docker run --rm -i` (no `-t`) and talks to the server over stdin/stdout; there is no port, URL or login.
- The Docker daemon and workspace must be reachable from the machine running the client; hosted chats cannot use this.

## 2. Claude Code

On the host, after step 1:

```bash
claude mcp add --transport stdio --scope user mobilePTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest python3 /opt/security/mcp_server.py
claude mcp list
claude mcp get mobilePTDocker
```

Start or restart Claude Code, then open `/mcp` to inspect the connection.

### Claude Desktop

- Open Settings → Developer → Edit Config.
- Merge the server entry from [mcp.json](mcp.json) into `mcpServers`, replace the workspace placeholder, save and restart Claude Desktop.
- Config file: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\\Claude\\claude_desktop_config.json` (Windows).

## 3. Codex CLI / local desktop or IDE client

On the host, after step 1:

```bash
codex mcp add mobilePTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest python3 /opt/security/mcp_server.py
codex mcp list
codex mcp get mobilePTDocker
```

Restart the local Codex session and use `/mcp` to inspect available tools.
For longer commands, add timeouts to this server's table in `~/.codex/config.toml`:

```toml
[mcp_servers.mobilePTDocker]
startup_timeout_sec = 30
tool_timeout_sec = 330
```

`run_tool.timeout` is capped at 300 seconds, so keep the client timeout above it.

## 4. Grok Build CLI

This means the local `grok` coding CLI, not a hosted Grok conversation. On the
host, after step 1:

```bash
grok mcp add --scope user mobilePTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest python3 /opt/security/mcp_server.py
grok mcp list
grok mcp doctor mobilePTDocker
```

Start a new Grok session and use `/mcps` to inspect or refresh the connection.
For longer commands set `tool_timeout_sec = 330` for this server in `~/.grok/config.toml`.

## 5. Google Antigravity (`agy`)

On the host, after step 1:

```bash
agy mcp add --type stdio mobilePTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest python3 /opt/security/mcp_server.py
agy mcp list
```

Flags such as `--type` must precede the server name. Start a new local Antigravity
session and use `/mcp` to inspect/reload it. The installed CLI's exact flags can
be checked with `agy mcp add --help`.

For JSON configuration, merge the server entry from [mcp.json](mcp.json) into
`~/.gemini/config/mcp_config.json` or the workspace's `.agents/mcp_config.json`.
Replace the bind-path placeholder and set `"timeoutSeconds": 330` in this
server's object for long bridge calls. In the IDE, open MCP Servers → Manage MCP
Servers → View raw config to edit the active file.

## 5a. Hermes Agent

On the host, after step 1, from the directory to mount as `/workspace`:

```bash
hermes mcp add mobilePTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest python3 /opt/security/mcp_server.py
hermes mcp list
hermes mcp test mobilePTDocker
```

Or edit `~/.hermes/config.yaml` directly (absolute path required):

```yaml
mcp_servers:
  mobilePTDocker:
    command: docker
    args:
      - run
      - --rm
      - -i
      - --cap-drop=ALL
      - --security-opt=no-new-privileges
      - --ulimit
      - fsize=2147483648:2147483648
      - --mount
      - type=bind,src=/ABSOLUTE/PATH/TO/workspace,dst=/workspace
      - mobileptdocker:latest
      - python3
      - /opt/security/mcp_server.py
    timeout: 330
    enabled: true
```

Start a new Hermes session (or run `/reload-mcp` in a running one). Tools appear
as `mcp_mobilePTDocker_*`. Set `enabled: false` (or `hermes mcp disable mobilePTDocker`) to
turn the server off without deleting it. `timeout` is the per-call limit in
seconds; keep it above the bridge's 300-second cap.

## 5b. OpenCode

OpenCode reads local MCP servers from `opencode.json` in the project root, or
globally from `~/.config/opencode/opencode.json`. Merge this entry (the command
is a single array and the path must be absolute):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "mobilePTDocker": {
      "type": "local",
      "command": [
        "docker",
        "run",
        "--rm",
        "-i",
        "--cap-drop=ALL",
        "--security-opt=no-new-privileges",
        "--ulimit",
        "fsize=2147483648:2147483648",
        "--mount",
        "type=bind,src=/ABSOLUTE/PATH/TO/workspace,dst=/workspace",
        "mobileptdocker:latest",
        "python3",
        "/opt/security/mcp_server.py"
      ],
      "enabled": true,
      "timeout": 30000
    }
  }
}
```

Alternatively run `opencode mcp add` for the interactive wizard (choose
**Local**, then paste the `docker run ...` command from step 2). Check with
`opencode mcp list`, then start `opencode`; the tools are exposed with the
`mobilePTDocker_` prefix. `timeout` (milliseconds) covers startup and tool discovery.

## 6. Check connectivity and make the first request

In any of these clients, ask:

> Use the mobilePTDocker MCP server. Call its list_tools tool, report any missing
> executables, then run python3 with args ["-c", "print('MCP connected')"] in
> /workspace with a 30-second timeout. Show the exit code and stdout.

On successful connection we can see two tools: `list_tools` and `run_tool`.

Example `run_tool` payload:

```json
{
  "command": "androguard",
  "args": [
    "apkid",
    "/workspace/app.apk"
  ],
  "cwd": "/workspace",
  "timeout": 60
}
```

## 7. Ask for specific operations

These requests work across the four clients once connected. Replace uppercase
placeholders with your actual authorized scope/device. State the input, desired
output path, execution limits, and whether runtime/network actions are allowed.

### APK metadata

> Use mobilePTDocker to inspect /workspace/app.apk offline. Report the package ID, version, declared permissions, exported components and intent filters from the manifest. Decode into /workspace/decoded-apk and cite the inspected files; do not install or launch it.

### IPA metadata

> Extract /workspace/app.ipa into /workspace/ipa. Locate its Info.plist and report the bundle ID, URL schemes, usage-description keys, and transport-security settings. Explain any encrypted-code limitations; do not claim iOS runtime behavior.

### Android log snapshot

> List reachable ADB devices with mobilePTDocker. If exactly one authorized lab device is available, collect a finite 200-line logcat snapshot with -d -t 200 and save it to /workspace/logcat.txt. Summarize errors without streaming indefinitely.

### Frida process inventory

> Use frida-ps through mobilePTDocker to list processes on my lab Frida endpoint DEVICE_IP:27042. Do not attach, spawn, or load a script. Report connectivity or version errors exactly.

### iOS inventory

> Using the configured usbmuxd connection in mobilePTDocker, list iOS devices and validate the existing pairing for UDID. Report available device metadata. Do not install apps or change pairing.

### REA HTTP request reconstruction

The repository includes an agent skill for systematic HTTP request reconstruction from decompiled code:

- Canonical location: `.agents/skills/rea-http-reconstruction/SKILL.md` (Codex, Antigravity, Grok Build compatibility, and others that read `.agents/skills/`)
- Claude Code: `.claude/skills/rea-http-reconstruction/SKILL.md`

When the native `rea` MCP server (or equivalent REA tools) is connected and the workspace contains these skill files, any supporting agent will consider the skill for requests to reconstruct HTTP requests, headers, or full API call structures from decompiled application code.

Example prompt (works across clients):

> Using the connected REA MCP, reconstruct the HTTP requests for the authentication and account endpoints in /workspace/app.apk. Follow the full request lifecycle, classify parameters, and write the structured output under /workspace/rea-http-reconstruction/.

Invoke by name where supported (e.g. `/rea-http-reconstruction` in Claude Code or Grok, `$rea-http-reconstruction` in Codex).

## 8. Files, argument arrays, and limits

Use `/workspace/...` in tool requests; host paths are used only in Docker's
bind mount. To list files through the bridge, ask it to run:

```json
{
  "command": "python3",
  "args": ["-c", "from pathlib import Path; print('\\n'.join(str(p) for p in Path('/workspace').iterdir()))"],
  "cwd": "/workspace",
  "timeout": 30
}
```

`run_tool` does not interpret shell pipes, `>`, wildcard expansion, or heredocs.
Pass each argument separately. Prefer a tool's output-file option. For a tool
that prints a report, ask the agent to write stdout with Python or run a mounted
Python script that saves it. For example, this explicit bridge call creates a
notes file:

```json
{
  "command": "python3",
  "args": ["-c", "from pathlib import Path; Path('/workspace/notes.txt').write_text('analysis notes\\n')"],
  "cwd": "/workspace",
  "timeout": 30
}
```

Commands run as `0xdhanesh` (UID 10001). Workspace permissions must allow writes;
see [USAGE.md](USAGE.md). Calls have no interactive stdin and a 1–300 second
execution timeout; the bridge kills the command's process group when it ends.
Detached services cannot be kept running across bridge calls. Each output stream
is capped at 64 KiB; save larger output under `/workspace`. Supplied launch args
also cap individual files at 2 GiB (Ghidra and JADX workspaces outgrow 16 MiB); adjust `fsize` deliberately if needed.

Device settings must also be present in the MCP Docker args: add the ADB server environment variable, Linux host-gateway mapping, or usbmuxd socket mount before the image as needed. A shell container and an MCP container are separate processes. Use finite ADB log dumps; interactive Frida sessions belong in the shell. Frida script loading and app installation change device state.

MCP access permits code execution inside the container, including interpreter
and debugger scripting. Use trusted clients and mount only needed artifacts.
For offline analysis add `--network=none` before the image in registration args;
network recon and remote device access then become unavailable. No Docker socket
mount or privileged container is required.

## 9. Troubleshooting and verification

| Symptom | Action |
| --- | --- |
| `docker` not found / ENOENT | Use `command -v docker` on the host, then set that absolute executable path in the client. |
| Docker connection failure | Start the daemon and confirm the client uses the same Docker context/environment. |
| Missing image or invalid mount | Rebuild step 1; use an existing absolute host path, with no unexpanded `$PWD` in JSON/TOML. |
| Server seems to hang when launched manually | A stdio server waits for protocol messages; connect with the client rather than typing shell commands. |
| MCP protocol parse failure | Remove `-t`/`-it`, shell startup banners, and wrappers that print on stdout. |
| Tool unavailable after editing configuration | Restart/reload the MCP server and inspect the client's MCP manager. |
| Permission denied for a report | Check host directory ownership and native Linux UID mapping. |
| Truncated output or timeout | Request a bounded operation, save a report file, and align client/bridge deadlines. |
| External engine or device unavailable | Engines are bundled: run `rea doctor` in the image. Devices and proprietary engines remain external. |

On the host, from the repository root:

```bash
./scripts/verify.sh mobilePTDocker
```

This exercises real image/MCP interactions with local fixtures. The registration
syntax was checked against installed client help and linked documentation on
2026-11-22; this guide does not claim authenticated end-to-end sessions in every
client or live device/provider verification.

## 10. Connect the native REA server as well

The repository's `mcp.json` calls this entry `rea`. If another plugin already
registers that name, rename it; the commands below use `mobile-rea`. It is optional
and independent of the command bridge. Its engines (JADX headless MCP 0.7.1 and Ghidra 12.2) are bundled and
configured inside the image: do not run `rea setup` or set engine paths in the
client. Run the applicable command from the host directory you want mounted as
`/workspace`:

### Claude Code

```bash
claude mcp add --transport stdio --scope user mobile-rea -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest rea mcp
```

### Codex

```bash
codex mcp add mobile-rea -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest rea mcp
```

### Grok Build

```bash
grok mcp add --scope user mobile-rea -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest rea mcp
```

### Antigravity

```bash
agy mcp add --type stdio mobile-rea -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest rea mcp
```

For Claude Desktop or Antigravity JSON, merge the `rea` entry from
[mcp.json](mcp.json), rename its key if needed, and replace the workspace path.
For Codex/Grok TOML, use the bridge's args above but replace the final
`"python3", "/opt/security/mcp_server.py"` pair with `"rea", "mcp"`. Native
decompilation can take minutes on large inputs: give the client a generous tool
deadline.

Ask the client to discover `mobile-rea` tools, then inspect `/workspace/app.apk`
as an Android package and decompile selected classes or native `.so` functions. Export needed evidence before ending the REA session; files in the
shared mount persist, while in-memory sessions do not.

When the native `rea` MCP is connected and the workspace includes the skill files (`.agents/skills/rea-http-reconstruction/` and/or `.claude/skills/rea-http-reconstruction/`), supporting agents will use the skill for systematic HTTP request reconstruction from decompiled code.

### Hermes and OpenCode (native REA)

```bash
hermes mcp add mobile-rea -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=2147483648:2147483648 --mount "type=bind,src=$(pwd),dst=/workspace" \
  mobileptdocker:latest rea mcp
```

For Hermes YAML or OpenCode JSON, copy the bridge entry from sections 5a/5b,
rename the key to `mobile-rea`, and replace the final
`python3`, `/opt/security/mcp_server.py` pair with `rea`, `mcp`. Use a generous
timeout (for example `timeout: 900` in Hermes, `"timeout": 60000` in OpenCode).
