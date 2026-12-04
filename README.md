# Frappe Framework for Olares

Self-hosted [Frappe Framework](https://frappe.io) 16 packaged as an [Olares](https://www.olares.com) app.

Frappe Framework is the open-source, batteries-included Python/JavaScript full-stack
framework that powers ERPNext: a metadata-driven admin UI (Desk), role-based
permissions, REST APIs, background jobs, file attachments, web forms and a low-code
DocType builder.

## What this chart deploys

| Component        | Image                          | Notes                                  |
|------------------|--------------------------------|----------------------------------------|
| Frappe bench 16  | `ghcr.io/abidals/frappe`       | Backend (gunicorn), frontend (nginx), websocket, 2 queue workers, scheduler |
| MariaDB          | `mariadb:11.8.10`              | Data in the Olares app data volume     |
| Redis            | `redis:7.4.12-alpine`          | Cache / queue / socketio, AOF persisted |

- Multi-arch image: `linux/amd64` and `linux/arm64`.
- All state (site, database, uploaded files, backups) lives in the app data volume,
  so data survives chart upgrades and normal reinstalls.
- Daily site backup (database + files) with 14-day retention, stored in the app
  data volume.
- Public entrance (the Frappe login page) with self-signup disabled — only
  registered or invited users can sign in.
- Administrator email/password are chosen on the install screen.

## Repository layout

```
├── frappe/                       Olares chart (OlaresManifest.yaml + Helm templates)
├── image/
│   ├── Dockerfile                Builds the pure-Frappe bench image (multi-arch)
│   ├── entrypoint.sh             Links baked assets into the sites volume at start
│   ├── start.sh                  Gunicorn entrypoint
│   └── github-actions-build-image.yml   Builds and pushes the image to GHCR
├── screenshots/                  Market listing screenshots
├── icon.png                      App icon (from frappe/frappe framework-logo-new.svg)
├── PLAN-frappe.md                Maintenance, upgrade and context plan
└── README.md
```

## Build and release

1. Bump `FRAPPE_VERSION` / `IMAGE_TAG` in `image/github-actions-build-image.yml`
   (and the matching values in `frappe/values.yaml`, `frappe/Chart.yaml` and
   `frappe/OlaresManifest.yaml`) — see `PLAN-frappe.md` for the full checklist.
2. Push to `main`; GitHub Actions builds and pushes
   `ghcr.io/abidals/frappe:<tag>` for amd64 + arm64.
3. Package and install the chart with the Olares CLI:

```sh
olares-cli chart lint frappe
olares-cli chart package frappe
olares-cli market upload frappe-<version>.tgz
olares-cli market install frappe -s upload --watch
```

## License

Chart and image assembly: MIT. Frappe Framework is MIT licensed
(https://github.com/frappe/frappe).
