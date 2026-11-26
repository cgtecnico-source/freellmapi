# FreeLLMAPI Localhost Operational Deployment Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver a persistent FreeLLMAPI instance reachable only at `127.0.0.1:3001`.

**Architecture:** Build the cloned Node monorepo from its lockfile. Store the stable encryption key and loopback configuration in ignored `.env`, then run the compiled server through a current-user systemd service.

**Tech Stack:** Node.js 22, npm 12, TypeScript, Express, React, SQLite, systemd user services.

**Spec:** `docs/superpowers/specs/2026-11-26-localhost-operational-design.md`

## Global Constraints

- Keep service bound to `127.0.0.1:3001` only.
- Use `npm ci`; preserve package-lock dependency versions.
- Generate a 64-hex-character `ENCRYPTION_KEY` once and retain it.
- Keep `.env` and provider credentials out of Git and shell history.
- Do not install Docker Compose or expose a LAN port.
- Do not edit application behavior.

## Review Focus

- Existing listener on port `3001` must block launch instead of silently using a public fallback port. Test during service start.
- Service must load `.env`; missing `ENCRYPTION_KEY` must fail startup. Test by validating its `EnvironmentFile` unit property.
- HTTP must remain inaccessible outside loopback. Test server listener with `ss -ltnp`.
- Dashboard must serve after production build, not only Vite development mode. Test `GET /`.
- Router must report unavailable routing before provider configuration and serve completion after provider setup. Test one request before and after user adds a provider key.

---

## File Structure

- Create: `.env` — ignored runtime encryption and loopback configuration.
- Create: `~/.config/systemd/user/freellmapi.service` — user-scoped runtime supervision.
- Create: `docs/superpowers/plans/2026-11-26-localhost-operational.md` — this execution plan.
- Build output: `server/dist/`, `client/dist/`, `cli/dist/` — generated application artifacts.

### Task 1: Build local production artifacts

**Files:**
- Create: `.env`
- Generated: `server/dist/`, `client/dist/`, `cli/dist/`

**Interfaces:**
- Consumes: root `package-lock.json`, root `package.json` scripts, Node `>=20.18.0 <25.0.0`.
- Produces: `.env` with `ENCRYPTION_KEY`, `PORT=3001`, `HOST=127.0.0.1`; production output consumed by Task 2.

- [ ] **Step 1: Check Node and npm versions**

Run: `node --version && npm --version`
Expected: Node 20.18–24.x and npm 10+.

- [ ] **Step 2: Create private runtime environment file**

Generate an unpredictable 32-byte key with Node crypto.
Write only `ENCRYPTION_KEY=<64 hex chars>`, `PORT=3001`, and `HOST=127.0.0.1` to `.env`.
Set file mode `0600`.

- [ ] **Step 3: Install lockfile dependencies**

Run: `npm ci`
Expected: exit code zero with dependencies matching `package-lock.json`.

- [ ] **Step 4: Build production artifacts**

Run: `npm run build`
Expected: exit code zero; `server/dist/index.js` and `client/dist/index.html` exist.

- [ ] **Step 5: Commit source-controlled plan changes**

Use selective `commit` tooling only for this plan if its changes remain uncommitted.
Never commit `.env` or generated artifacts.

### Task 2: Install and run local user service

**Files:**
- Create: `~/.config/systemd/user/freellmapi.service`
- Consumes: `.env`, `server/dist/index.js`

**Interfaces:**
- Consumes: Task 1 runtime environment and build output.
- Produces: active `freellmapi.service` serving HTTP at `127.0.0.1:3001`.

- [ ] **Step 1: Stop on occupied port**

Run: `ss -ltn '( sport = :3001 )'`
Expected: no listener, or report current owner and stop before changing systemd configuration.

- [ ] **Step 2: Create `freellmapi.service`**

Set `WorkingDirectory=/home/cgtecnico/Desktop/Projects/freellmapi`.
Set `EnvironmentFile=/home/cgtecnico/Desktop/Projects/freellmapi/.env`.
Set `ExecStart=/usr/bin/node /home/cgtecnico/Desktop/Projects/freellmapi/server/dist/index.js`.
Set `Restart=on-failure`, `RestartSec=5`, and `After=network-online.target`.
Set `[Install] WantedBy=default.target`.

- [ ] **Step 3: Reload and enable service**

Run: `systemctl --user daemon-reload && systemctl --user enable --now freellmapi.service`
Expected: unit becomes enabled and active.

- [ ] **Step 4: Verify service configuration and health**

Run: `systemctl --user is-active freellmapi.service && curl --fail --silent http://127.0.0.1:3001/api/ping && curl --fail --silent http://127.0.0.1:3001/ >/dev/null && ss -ltnp '( sport = :3001 )'`
Expected: active service, successful ping and dashboard HTTP response, listener only at `127.0.0.1:3001`.

- [ ] **Step 5: Verify first-run dashboard visually**

Open `http://127.0.0.1:3001` in managed browser.
Expected: first-run account-setup UI renders.

### Task 3: Establish real provider routing

**Files:**
- Modify: encrypted SQLite data under `server/data/` through dashboard only.

**Interfaces:**
- Consumes: active service from Task 2 and a provider API key entered by user.
- Produces: encrypted provider credential and a dashboard-issued unified API key.

- [ ] **Step 1: User creates local dashboard account**

Use first-run dashboard UI on localhost.
Expected: account session opens without LAN exposure.

- [ ] **Step 2: User adds one provider API key in dashboard**

Use dashboard Keys page. Do not paste provider key into chat, files, or terminal.
Expected: provider key reports usable status.

- [ ] **Step 3: Verify OpenAI-compatible routing**

Run a `/v1/chat/completions` request on loopback using dashboard-issued unified key and an enabled model.
Expected: HTTP success with provider response and no external listener.

- [ ] **Step 4: Record completed third-party measurement date**

Add date `2026-11-26` to deployment notes or adjacent service documentation with provider name and tested model.
Do not record secrets or prompt content.

- [ ] **Step 5: Verify durable restart**

Run: `systemctl --user restart freellmapi.service && systemctl --user is-active freellmapi.service && curl --fail --silent http://127.0.0.1:3001/api/ping`
Expected: active service and successful loopback health check after restart.
