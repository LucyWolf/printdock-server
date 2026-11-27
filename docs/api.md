# API v1 – PrintDock app ↔ PrintDock Server

The desktop app [PrintDock](https://github.com/LucyWolf/printdock) speaks this interface (implemented from v1.0.49).
All requests and responses are JSON. HTTPS is expected; the app warns before sending a password over plain `http://`
(except to `localhost`).

The app stores the server address, the user name and the token – **never the password**.

## Authentication

### `POST /api/v1/login`

```json
{"username": "jdoe", "password": "…"}
```

Response `200`:

```json
{"token": "opaque-string", "user": {"name": "Jane Doe", "role": "user"}}
```

- `role`: `"admin"` or `"user"`.
- Wrong credentials: `401`.

Every further request sends `Authorization: Bearer <token>`. An expired or revoked token answers `401`; the app then
deletes the token and shows the login dialog again.

### `POST /api/v1/logout`

Invalidates the token. Body `{}`. The app ignores errors here (the token is deleted locally anyway).

## Printers

### `GET /api/v1/printers`

The printers **released for the logged-in user**:

```json
[
  {"id": "p-214", "name": "Office 2.14", "model": "HP Color Laser MFP 178nwg",
   "host": "10.20.2.14", "uri": "ipp://10.20.2.14:631/ipp/print", "location": "Building A, room 2.14"}
]
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | stable id on the server |
| `name` | no | display name in the app |
| `model` | no | model name as the device reports it (used to load the printer template) |
| `host` | `host` or `uri` | IP address or host name of the device |
| `uri` | `host` or `uri` | `ipp://` or `ipps://` address; without it the app uses `ipp://<host>:631/ipp/print` |
| `location` | no | shown in the app's printer list and overview |

The app sets up every printer it does not have yet as a local CUPS queue (driverless, `-m everywhere`), all with
**one** password prompt. Printing goes **directly to the device**; the server only manages and monitors
(roadmap step 1–2). Printers that the user already has (same address) are only marked as "server".

Errors: `401` (login needed), `403` (no permission), other codes are shown as "server reports an error (HTTP …)".

## Planned (not yet used by the app)

- `GET /api/v1/printers/<id>/status` – levels and faults as collected by the server (for devices the PC cannot reach).
- `POST /api/v1/printers/<id>/scan` – scan from the PC via the server.
- `POST /api/v1/scan-claims` – "next scan at device X to me".
