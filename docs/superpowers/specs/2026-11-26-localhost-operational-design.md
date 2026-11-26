# FreeLLMAPI localhost operational deployment

**Date:** 2026-11-26
**Status:** Approved design

## Goal

Run the cloned FreeLLMAPI source as a durable local-only service on this machine.

The dashboard and OpenAI-compatible API must listen on `127.0.0.1:3001`.
The process must start automatically for the current user after login.

## Scope

- Install locked Node dependencies with `npm ci`.
- Generate a new 32-byte encryption key in repository `.env`.
- Set `PORT=3001` and `HOST=127.0.0.1`.
- Build server, CLI, and dashboard from source.
- Run `server/dist/index.js` through a `systemd --user` service.
- Verify HTTP health, dashboard delivery, and OpenAI-compatible API authentication behavior.
- Verify a real completion after the user adds a provider key through dashboard.

## Non-goals

- No LAN or Internet exposure.
- No Docker Compose installation.
- No provider API key is stored in source, shell history, or this specification.
- No edits to application behavior.
- No automatic dashboard account or provider-key setup.

## Design

`npm ci` installs versions pinned by `package-lock.json`.
`npm run build` produces static dashboard assets and server output.

A repository-local `.env` contains the generated `ENCRYPTION_KEY`, `PORT=3001`, and `HOST=127.0.0.1`.
The key protects provider credentials in SQLite and must remain stable after provider keys exist.

A user-level systemd service runs Node with `WorkingDirectory` set to this checkout.
It runs only after the network is available and restarts on unexpected failure.
No service binds outside loopback.

The dashboard creates its first account locally.
The user then supplies provider credentials through the dashboard.
The resulting unified API key remains in the encrypted SQLite database.

## Error handling

- Dependency or build failure stops service creation.
- A port collision stops service startup and is reported.
- Missing encryption key blocks startup rather than using a transient credential.
- Requests without a configured provider key return the router's expected no-route error.
- Provider credential failures remain visible in dashboard health and request logs.

## Verification

1. Confirm service is active through `systemctl --user`.
2. Request `http://127.0.0.1:3001/api/ping` and require a successful response.
3. Open dashboard from a managed browser and confirm first-run UI loads.
4. Call `/v1/models` with the unified API key after dashboard setup.
5. After user adds a provider key, call `/v1/chat/completions` using a configured model and require a provider response.

## Security

The application remains reachable only from localhost.
Repository `.env` remains untracked.
The service does not embed API credentials.
Provider setup occurs through the local authenticated dashboard.
