# cloudPTDocker: MCP usage

- Connects the **cloudPTDocker** image to Claude Code/Desktop, Codex, Grok Build CLI, or Google Antigravity (`agy`).
- Setup examples target local clients running on the same Docker host.
- Maintainer: **0xdhanesh** <dhanesh.professional@gmail.com>

## 1. Prepare the image and workspace

On the host in a Bash/Zsh terminal, from the repository root:

```bash
mkdir -p cloudPTDocker/workspace
docker build -f cloudPTDocker/Dockerfile -t cloudptdocker:latest .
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
claude mcp add --transport stdio --scope user cloudPTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=16777216:16777216 --mount "type=bind,src=$(pwd),dst=/workspace" \
  cloudptdocker:latest python3 /opt/security/mcp_server.py
claude mcp list
claude mcp get cloudPTDocker
```

Start or restart Claude Code, then open `/mcp` to inspect the connection.

### Claude Desktop

- Open Settings → Developer → Edit Config.
- Merge the server entry from [mcp.json](mcp.json) into `mcpServers`, replace the workspace placeholder, save and restart Claude Desktop.
- Config file: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows).

## 3. Codex CLI / local desktop or IDE client

On the host, after step 1:

```bash
codex mcp add cloudPTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=16777216:16777216 --mount "type=bind,src=$(pwd),dst=/workspace" \
  cloudptdocker:latest python3 /opt/security/mcp_server.py
codex mcp list
codex mcp get cloudPTDocker
```

Restart the local Codex session and use `/mcp` to inspect available tools.
For longer commands, add timeouts to this server's table in `~/.codex/config.toml`:

```toml
[mcp_servers.cloudPTDocker]
startup_timeout_sec = 30
tool_timeout_sec = 330
```

`run_tool.timeout` is capped at 300 seconds, so keep the client timeout above it.

## 4. Grok Build CLI

This means the local `grok` coding CLI, not a hosted Grok conversation. On the
host, after step 1:

```bash
grok mcp add --scope user cloudPTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=16777216:16777216 --mount "type=bind,src=$(pwd),dst=/workspace" \
  cloudptdocker:latest python3 /opt/security/mcp_server.py
grok mcp list
grok mcp doctor cloudPTDocker
```

Start a new Grok session and use `/mcps` to inspect or refresh the connection.
For longer commands set `tool_timeout_sec = 330` for this server in `~/.grok/config.toml`.

## 5. Google Antigravity (`agy`)

On the host, after step 1:

```bash
agy mcp add --type stdio cloudPTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=16777216:16777216 --mount "type=bind,src=$(pwd),dst=/workspace" \
  cloudptdocker:latest python3 /opt/security/mcp_server.py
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
hermes mcp add cloudPTDocker -- docker run --rm -i --cap-drop=ALL --security-opt=no-new-privileges --ulimit fsize=16777216:16777216 --mount "type=bind,src=$(pwd),dst=/workspace" \
  cloudptdocker:latest python3 /opt/security/mcp_server.py
hermes mcp list
hermes mcp test cloudPTDocker
```

Or edit `~/.hermes/config.yaml` directly (absolute path required):

```yaml
mcp_servers:
  cloudPTDocker:
    command: docker
    args:
      - run
      - --rm
      - -i
      - --cap-drop=ALL
      - --security-opt=no-new-privileges
      - --ulimit
      - fsize=16777216:16777216
      - --mount
      - type=bind,src=/ABSOLUTE/PATH/TO/workspace,dst=/workspace
      - cloudptdocker:latest
      - python3
      - /opt/security/mcp_server.py
    timeout: 330
    enabled: true
```

Start a new Hermes session (or run `/reload-mcp` in a running one). Tools appear
as `mcp_cloudPTDocker_*`. Set `enabled: false` (or `hermes mcp disable cloudPTDocker`) to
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
    "cloudPTDocker": {
      "type": "local",
      "command": [
        "docker",
        "run",
        "--rm",
        "-i",
        "--cap-drop=ALL",
        "--security-opt=no-new-privileges",
        "--ulimit",
        "fsize=16777216:16777216",
        "--mount",
        "type=bind,src=/ABSOLUTE/PATH/TO/workspace,dst=/workspace",
        "cloudptdocker:latest",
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
`cloudPTDocker_` prefix. `timeout` (milliseconds) covers startup and tool discovery.

## 6. Check connectivity and make the first request

In any of these clients, ask:

> Use the cloudPTDocker MCP server. Call its list_tools tool, report any missing
> executables, then run python3 with args ["-c", "print('MCP connected')"] in
> /workspace with a 30-second timeout. Show the exit code and stdout.

On successful connection we can see two tools: `list_tools` and `run_tool`.

Example `run_tool` payload:

```json
{
  "command": "aws",
  "args": [
    "--version"
  ],
  "cwd": "/workspace",
  "timeout": 30
}
```

## 7. Ask for specific operations

State the target/input, allowed scope, output path, and time limit. For example:

### AWS identity and inventory

> Using only the credentials explicitly configured for cloudPTDocker, report the AWS caller identity, then list EC2 instances in authorized REGION. Save JSON under /workspace/results. Do not assume roles, visit other accounts/regions, or modify resources. Report denied API calls precisely.

### Azure inventory

> Use cloudPTDocker and the preconfigured Azure login to verify the intended tenant/subscription, then list resources only in SUBSCRIPTION_ID. Save JSON to /workspace/azure-resources.json. Do not change role assignments or resources, and do not print tokens.

### Google Cloud inventory

> Use the configured gcloud identity in cloudPTDocker to list compute instances only in PROJECT_ID. Save JSON to /workspace/gcp-instances.json. Report permission errors and pagination/coverage; do not enable APIs or change resources.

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
also cap individual files at 16 MiB; adjust `fsize` deliberately if needed.

Cloud identities, account permissions, and provider connectivity are external prerequisites. No credentials are embedded. AWS CLI v1 is included (not v2 SSO login). Azure and Google Cloud interactive logins belong in a shell with separately mounted persistent configuration directories, which must also be added to the MCP Docker args. No Kubernetes client, VPN, or automatic cloud remediation is included.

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
| External engine or device unavailable | Follow the environment-specific prerequisites; connection alone does not install them. |

On the host, from the repository root:

```bash
./scripts/verify.sh cloudPTDocker
```

This exercises real image/MCP interactions with local fixtures. The registration
syntax was checked against installed client help and linked documentation on
2026-11-22; this guide does not claim authenticated end-to-end sessions in every
client or live device/provider verification.


## Provider identity and state mounts

The default `mcp.json` has no credentials. For AWS environment-based access,
insert these Docker args **before** `cloudptdocker:latest`:

```json
["-e", "AWS_ACCESS_KEY_ID", "-e", "AWS_SECRET_ACCESS_KEY", "-e", "AWS_SESSION_TOKEN", "-e", "AWS_DEFAULT_REGION"]
```

They forward variables already present in the client process environment. A GUI
client may not inherit your terminal's exports. Use the client's supported
secure environment configuration rather than pasting credentials into prompts
or committing literal values in configuration files.

To reuse an Azure login, add a bind mount of a dedicated authorized configuration
directory, for example these Docker args (replace the absolute path):

```json
["--mount", "type=bind,src=/ABSOLUTE/PATH/TO/azure-state,dst=/home/0xdhanesh/.azure"]
```

For Google Cloud use `/home/0xdhanesh/.config/gcloud` as the destination instead.
Authenticate from an interactive shell using the **same host state directory**
first; the MCP container then sees that existing state. These directories may
need writes for token refresh and must be accessible by UID 10001. Do not mount
all of your home directory. AWS shared-config credentials can instead be mounted
at `/home/0xdhanesh/.aws` read-only with an explicit `AWS_PROFILE`.

Ask for caller/account identity before inventory and constrain the exact
account/subscription/project/region. `GOOGLE_APPLICATION_CREDENTIALS` configures
ADC for supporting libraries; it does not itself authenticate the gcloud CLI.
Use the shell workflow in [USAGE.md](USAGE.md) for provider login prerequisites.
The bridge cannot answer a browser/device-code or password prompt. No example
here changes the host's actual client configuration or uses your credentials.
