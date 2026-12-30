# Navidrome Music Hub (navidrome-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Navidrome.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/ping` probes the configured upstream Navidrome
  `/ping` endpoint (default `http://127.0.0.1:4533`).
- **Webhook bridge**: `POST /v2/proxy/navidrome-sso/api/webhook` normalizes Navidrome event payloads
  (`type`/`action` or `event` strings; `media`/`track`/`playlist`/`scan`/`user`/`data` blocks):
  - scans: `scan-started`/`scan-completed` (low), `scan-event` (medium), `scan-failed` (high)
  - playlists: `playlist-created`/`playlist-updated` (low), `playlist-deleted` (medium)
  - media / playback: `media-added`/`media-updated`/`track-played` (low), `media-deleted` (medium), `media-error`/`play-error` (high)
  - favorites / shares: `favorite-added`/`favorite-removed`, `share-created`/`share-deleted`
  - users / auth: `user-*`, `login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=navidrome-sso --name="Navidrome Music Hub" \
  --adapter=navidrome --upstream=http://127.0.0.1:4533 \
  --repo=https://github.com/yv-meng/navidrome-sso --version=1.0.0
python3 test_deb_local.py navidrome-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/navidrome-sso.sock` | TOS platform proxy |
| `/usr/local/navidrome-sso/data`, `logs` | config + audit logs |
| system user/group `navidrome-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
