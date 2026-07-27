# Strikekit local agent

The **strikekit-agent** is a local background service that lets users run `.stk` tests on their own machine from the Strikekit web app. It is not a desktop UI — users continue in the browser while the agent runs on `127.0.0.1`.

Source code lives in `agent/`. Protocol details: [local-agent-protocol.md](./local-agent-protocol.md). Build commands: [Agent-build and run commands.md](./Agent-build%20and%20run%20commands.md).

---

## What it does

| Capability | Description |
|------------|-------------|
| **Pairing** | Links a signed-in browser session to this computer |
| **Sync** | Receives `.stk` file bytes from the browser and stores them under `~/.strikekit/projects/{projectId}/` |
| **Run** | Executes the user-installed `strikekit` runner binary and streams NDJSON output back to the web UI |
| **Local folder** | Optional mode to run tests from a custom directory (when `allow_custom_paths: true`) |

The agent listens on **localhost only** (`127.0.0.1:19527` by default). It never accepts connections from the network.

---

## Architecture

Two separate connections are involved:

```text
┌─────────────────────────────────────────────────────────────────┐
│  Browser (https://user.strikekit.dev)                           │
│                                                                 │
│  Cloud API  ──►  /backend/api/v1/*  (session cookie, pairing)   │
│  Local agent ──►  http://127.0.0.1:19527  (pair, WS, sync, run) │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  strikekit-agent (this machine)                                 │
│                                                                 │
│  Cloud API  ──►  api_base_url + /api/v1/agent/pairing/redeem    │
│  Runner     ──►  runner_bin (strikekit CLI)                     │
└─────────────────────────────────────────────────────────────────┘
```

- The **browser** talks to the cloud through the web app’s same-origin proxy (`/backend/api/v1`).
- The **agent** talks to the cloud directly using `api_base_url` (API origin only, e.g. `https://api.strikekit.dev`).
- The **browser** talks to the agent on localhost for pairing, sync, and WebSocket run events.

There is **one binary** for all platforms — only the OS/arch build and install method differ.

---

## Prerequisites

Before installing the agent, each user needs:

1. **Internet access** — to download the release binary (install scripts) and to reach the cloud API.
2. **The `strikekit` runner** — installed separately from the agent. The agent spawns this binary to execute tests.
3. **A Strikekit account** — sign in at the web app, then pair this computer from **Run tests**.

### Default runner paths

| OS | Default `runner_bin` |
|----|----------------------|
| Linux | `/usr/local/bin/strikekit` |
| macOS | `/usr/local/bin/strikekit` |
| Windows | `C:\Program Files\Strikekit\strikekit.exe` |

If the runner is elsewhere, set it at install time (see below).

---

## Install for end users

Release binaries are published to a **separate GitHub repository** (e.g. `gloocan/strikekit-agent`). Install scripts download the correct asset for the user’s OS and CPU, write production config, and start the background service.

### macOS / Linux

Send users `agent/install/install.sh` (or host it in your docs). With the default release repo baked in, they only run:

```bash
chmod +x install.sh
./install.sh
```

Pin a specific version:

```bash
./install.sh gloocan/strikekit-agent agent-v1.0.0
```

Optional environment overrides:

| Variable | Default |
|----------|---------|
| `STRIKEKIT_AGENT_REPO` | `gloocan/strikekit-agent` |
| `STRIKEKIT_AGENT_VERSION` | `latest` |
| `STRIKEKIT_API_BASE_URL` | `https://api.strikekit.dev` |
| `STRIKEKIT_ALLOWED_ORIGIN` | `https://user.strikekit.dev` |
| `STRIKEKIT_RUNNER_BIN` | `/usr/local/bin/strikekit` |
| `STRIKEKIT_INSTALL_DIR` | `/usr/local/bin` |

The script:

1. Detects OS (`linux` / `darwin`) and architecture (`amd64` / `arm64`)
2. Downloads `strikekit-agent-{os}-{arch}` from GitHub Releases
3. Installs to `/usr/local/bin/strikekit-agent`
4. Runs `strikekit-agent install --env production` (config + systemd / LaunchAgent)
5. Prints status and a health check

### Windows

Send users `agent/install/install.ps1`. Run in **Administrator PowerShell**:

```powershell
.\install.ps1
```

Optional parameters: `-Repo`, `-Version`, `-ApiBaseUrl`, `-AllowedOrigin`, `-RunnerBin`, `-InstallDir`, `-SkipService`.

Default release repo: `gloocan/strikekit-agent`.

The script:

1. Downloads `strikekit-agent-windows-amd64.exe`
2. Installs to `C:\Program Files\Strikekit\strikekit-agent.exe`
3. Writes production config (`--skip-service` then registers the Windows service)
4. Creates and starts the `StrikekitAgent` service
5. Prints status and a health check

If not run as Admin, config is still written but service setup is skipped (re-run as Admin or use `agent/install/windows/install.ps1`).

---

## After install: pair and run

1. Open the web app (e.g. `https://user.strikekit.dev`) and sign in.
2. Go to **Run tests**.
3. Click **Pair this computer**.
4. Use **Sync & run** (cloud project files) or **Local folder** (custom path).

### Pairing flow (summary)

```text
Browser → cloud:  POST /agent/pairing/start        (session cookie)
Browser → agent:   POST /v1/pair { pairingId, code }
Agent → cloud:     POST /agent/pairing/redeem      (no browser cookie; tenant from Redis pending)
Browser → cloud:   poll pairing status until paired
```

Re-pair after upgrading the agent or changing `allowed_origins` so the browser receives an updated `strikekit_agent` cookie.

---

## Configuration

Written automatically on `strikekit-agent install`:

| OS | Path |
|----|------|
| macOS / Linux | `~/.strikekit/agent.yaml` |
| Windows | `%USERPROFILE%\.strikekit\agent.yaml` |

Production template (`agent/internal/install/config/production.yaml`):

```yaml
data_dir: ~/.strikekit
ws_host: 127.0.0.1
ws_port: 19527
api_base_url: https://api.strikekit.dev
allowed_origins:
  - https://user.strikekit.dev
runner_bin: ""          # set at install via --runner-bin or install script
local_token: ""         # filled after Pair this computer
allow_custom_paths: true
```

| Field | Meaning |
|-------|---------|
| `api_base_url` | Cloud API **origin** only (agent appends `/api/v1/...`). Not the web app URL. |
| `allowed_origins` | Exact web app origin(s) allowed in browser `Origin` header checks |
| `runner_bin` | Absolute path to the `strikekit` runner on **this** OS |
| `local_token` | Persisted after pairing; not exposed to JavaScript |
| `allow_custom_paths` | Enables Local folder mode and `/v1/pick-directory` |

Config is written read-only (`0444`) for users; the agent briefly makes it writable when saving tokens after pair.

---

## Background service by OS

| OS | Mechanism | Install command |
|----|-----------|-----------------|
| Linux | User `systemd` unit | `strikekit-agent install` |
| macOS | `LaunchAgent` (`com.strikekit.agent`) | `strikekit-agent install` |
| Windows | Windows Service (`StrikekitAgent`) | `install.ps1` or `agent/install/windows/install.ps1` |

All run: `strikekit-agent serve`

### Verify

```bash
strikekit-agent status
curl http://127.0.0.1:19527/v1/health
```

Expected health response:

```json
{ "ok": true, "paired": false, "allowCustomPaths": true }
```

`paired` becomes `true` after **Pair this computer** completes.

---

## CLI commands

| Command | Purpose |
|---------|---------|
| `install` | Write config from embedded template + install background service |
| `serve` | Run agent in foreground (dev / debugging) |
| `status` | Show listen address, API URL, paired state, runner path |
| `pair --pairing-id ID --code CODE` | Debug-only manual redeem |
| `install-service` | Install service only (binary already on disk) |
| `uninstall-service` | Remove service unit / LaunchAgent |

### Manual install (binary already built)

**macOS / Linux:**

```bash
sudo cp strikekit-agent /usr/local/bin/
strikekit-agent install --env production \
  --api-base-url https://api.strikekit.dev \
  --allowed-origin https://user.strikekit.dev \
  --runner-bin /usr/local/bin/strikekit \
  --force
```

**Windows:**

```powershell
.\strikekit-agent.exe install --env production `
  --api-base-url https://api.strikekit.dev `
  --allowed-origin https://user.strikekit.dev `
  --runner-bin "C:\Program Files\Strikekit\strikekit.exe" `
  --skip-service --force
```

Then register the Windows service with `agent/install/windows/install.ps1`.

### Install flags

| Flag | Description |
|------|-------------|
| `--env` | `development`, `staging`, or `production` (embedded YAML template) |
| `--api-base-url` | Override cloud API origin |
| `--allowed-origin` | Repeatable; override web app origins |
| `--runner-bin` | Override runner path (OS-specific) |
| `--force` | Overwrite existing `agent.yaml` |
| `--skip-service` | Config only; do not install systemd / LaunchAgent |

---

## Build from source

```bash
cd agent
go build -o strikekit-agent ./cmd/strikekit-agent
```

Cross-compile:

```bash
GOOS=linux   GOARCH=amd64 go build -o strikekit-agent-linux-amd64 ./cmd/strikekit-agent
GOOS=linux   GOARCH=arm64 go build -o strikekit-agent-linux-arm64 ./cmd/strikekit-agent
GOOS=darwin  GOARCH=amd64 go build -o strikekit-agent-darwin-amd64 ./cmd/strikekit-agent
GOOS=darwin  GOARCH=arm64 go build -o strikekit-agent-darwin-arm64 ./cmd/strikekit-agent
GOOS=windows GOARCH=amd64 go build -o strikekit-agent-windows-amd64.exe ./cmd/strikekit-agent
```

Embedded install templates: `agent/internal/install/config/{development,staging,production}.yaml`.

---

## GitHub release pipeline

Workflow: `.github/workflows/agent-release.yml`

Builds run in the **source monorepo**; release assets are published to a **separate repository** configured via Actions settings.

### Triggers

- Push tag: `agent-v*` (e.g. `git tag agent-v1.0.0 && git push origin agent-v1.0.0`)
- Manual: Actions → **Release agent** → enter tag

### Published assets

| Asset | Platform |
|-------|----------|
| `strikekit-agent-linux-amd64` | Linux x86_64 |
| `strikekit-agent-linux-arm64` | Linux ARM64 |
| `strikekit-agent-darwin-amd64` | macOS Intel |
| `strikekit-agent-darwin-arm64` | macOS Apple Silicon |
| `strikekit-agent-windows-amd64.exe` | Windows x86_64 |

GitHub also attaches automatic **Source code (zip)** and **Source code (tar.gz)** archives on every release — ignore those for end-user installs; use the named binaries above.

### Required settings (source monorepo)

Configure on the repo that **runs** the workflow:

| Name | Type | Value |
|------|------|-------|
| `AGENT_RELEASE_REPO` | Actions **variable** | Target repo `owner/name` (e.g. `gloocan/strikekit-agent`) |
| `AGENT_RELEASE_TOKEN` | Actions **secret** | PAT with `contents: write` on the target release repo |

Download URL pattern:

```text
https://github.com/{AGENT_RELEASE_REPO}/releases/latest/download/strikekit-agent-linux-amd64
https://github.com/{AGENT_RELEASE_REPO}/releases/download/agent-v1.0.0/strikekit-agent-darwin-arm64
```

---

## Local data layout

```text
~/.strikekit/
  agent.yaml
  projects/
    {projectId}/
      ... synced .stk files and manifests ...
```

Windows: `%USERPROFILE%\.strikekit\`.

---

## Troubleshooting

### Pairing fails

- Confirm `api_base_url` is the API origin (`https://api.strikekit.dev`), not the web app URL.
- Confirm `allowed_origins` includes the exact web origin (scheme + host + port).
- Agent must be running: `curl http://127.0.0.1:19527/v1/health`
- User must be signed in to the web app before pairing.
- Cloud Redis must be available for pairing codes.

### Sync & run disabled / session invalid

- Re-pair from the web app.
- Check `POST /agent/pairing/validate-session` succeeds (active pairing in tenant DB).

### Runs fail immediately

- `runner_bin` empty or wrong path — check `strikekit-agent status`.
- Install the `strikekit` runner at the configured path.
- On Linux Local folder Browse: install `zenity` or `kdialog`, or enter path manually.

### WebSocket connection failed

- Agent not running or wrong port.
- Browser origin not in `allowed_origins`.
- Re-pair after config changes.

### Windows service will not start

- Run install script as Administrator.
- Confirm `strikekit-agent.exe` path in service matches install location.
- Check Event Viewer for service errors.

### Linux agent not running after reboot

- Enable user lingering for boot without login: `sudo loginctl enable-linger "$USER"`

---

## Security

- Agent binds to `127.0.0.1` only.
- Browser `Origin` validated against `allowed_origins`.
- Pairing uses short-lived codes; tenant resolved server-side from Redis pending record on redeem.
- `local_token` stored in `agent.yaml`; browser uses HttpOnly `strikekit_agent` cookie for agent requests.
- Cross-site cookie (`SameSite=None; Secure`) when web origin host differs from agent loopback host.

---

## Related documentation

| Document | Content |
|----------|---------|
| [local-agent-protocol.md](./local-agent-protocol.md) | HTTP/WebSocket API, cookies, sync and run messages |
| [Agent-build and run commands.md](./Agent-build%20and%20run%20commands.md) | Build, systemd, rename migration |
| [striketest-runner-binary-ndjson-enhancement.md](./striketest-runner-binary-ndjson-enhancement.md) | Runner NDJSON stdout consumed by the agent |
| `agent/README.md` | Short pointer and quick start |
| `agent/install/install.sh` | macOS/Linux release installer |
| `agent/install/install.ps1` | Windows release installer |
