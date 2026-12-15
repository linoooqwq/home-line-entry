# home-line-entry

VLESS-over-WebSocket relay entry for the free-home-line residential exit
(US URnetwork line). Runs on a free PaaS (Altare). Pure Node + `ws`.

- Client connects VLESS+WS+TLS to this entry; the entry dials TLS + HTTP
  CONNECT to the upstream URnetwork HTTPS proxy (residential exit) and
  forwards TCP both ways.
- Line config (uuid/path/upstream) is fetched from `CONFIG_URL` at boot and
  every 5 minutes, so rotating the upstream exit only means editing the
  config JSON, not redeploying.

## Deploy (Altare)

1. Console → Apps → New app → GitHub repository → this repo, branch `main`.
2. Runtime Node.js, start command `node index.js`.
3. Region Singapore, smallest size.
4. Env var: `CONFIG_URL` = the raw URL of the secret gist holding the line
   config JSON (contains the upstream token host — never make it public).
5. The app listens on `0.0.0.0` and `process.env.PORT`.

## Line config JSON shape

```json
{
  "lines": {
    "us": {"uuid": "<uuid>", "path": "/ws-us", "ur_host": "<token>.<edge host>", "ur_port": 7143}
  }
}
```

Each line gets its own uuid (revoke one line without touching the others).
