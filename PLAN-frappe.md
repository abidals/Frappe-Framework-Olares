# PLAN-frappe.md — Frappe Framework Olares app

Living plan and context for maintaining, upgrading and extending the
**Frappe Framework** Olares app. Read this before any future update.

## 1. Identity

| Field        | Value                                          |
|--------------|------------------------------------------------|
| Chart name   | `frappe` (folder `frappe/`, `Chart.yaml.name`, `metadata.name`, `metadata.appid` — all four must stay identical, `^[a-z][a-z0-9]{0,29}$`) |
| Title        | Frappe Framework                               |
| Category     | `workspace`                                    |
| Tags         | framework, low-code, python, javascript, backend, admin, forms, workflow, rest-api, development |
| Submitter    | abidals                                        |
| Developer    | Frappe Technologies (https://github.com/frappe/frappe) |
| License      | MIT (framework)                                |
| Docs         | https://docs.frappe.io/framework/user/en/introduction |
| Image        | `ghcr.io/abidals/frappe` (multi-arch amd64 + arm64) |
| Entrance     | single HTTP entrance named `frappe`, port 8080, `authLevel: public`, `openMethod: window` |

Versioning convention (keep in sync on every release):

- `metadata.version` — chart/market version, e.g. `1.0.0` (bump for any chart change).
- `spec.versionName` — upstream framework version, e.g. `16.63.1`.
- `Chart.yaml` `version` — same as `metadata.version`; `appVersion` — same as `spec.versionName`.
- `image/github-actions-build-image.yml` `IMAGE_TAG` — `<framework-version>-r<N>`
  (bump `r<N>` when rebuilding the same framework version, e.g. base-image or
  nginx-template changes).
- `values.yaml` `image.tag` must equal `IMAGE_TAG`.

The entrance host is derived by the platform from the app name — never hardcode
it. Inside templates it is `.Values.domain.frappe` (key = entrance name).

## 2. Architecture

```
[Olares entrance :443] → [Service frappe :8080]
                            └─ Deployment frappe (pod, uid 1000, all single-replica, Recreate)
                                ├─ frontend    nginx :8080  (2g upload cap, 1h read timeout)
                                ├─ backend     gunicorn :8000 (2 workers / 4 threads / 300s)
                                ├─ websocket   node socketio.js :9000
                                ├─ queue-short bench worker (short,default)
                                ├─ queue-long  bench worker (long,default,short)
                                └─ scheduler   bench schedule
[Service frappe-mariadb :3306] ← Deployment frappe-mariadb (MariaDB 11.8.10)
[Service frappe-redis :6379]   ← Deployment frappe-redis (Redis 7.4 AOF, db0/1/2)
[CronJob frappe-backup]        daily 03:00, bench backup --with-files, 14-day retention
```

Everything persists in the app data volume (`.Values.userspace.appData`):

```
<data>/mariadb/     database files        <data>/sites/     bench sites (incl. attachments)
<data>/redis/       redis AOF             <data>/logs/      bench logs
<data>/backups/     (reserved)            <data>/secrets/   db-root-password (generated once)
```

### Image build (image/Dockerfile)

Two-stage, arch-safe:

1. `assets` stage on `$BUILDPLATFORM`: `bench init` of the `frappe` app only
   (JS/CSS bundles are arch-independent) — avoids running bundlers under QEMU.
2. `runtime` stage on the target platform: second `bench init --skip-assets`
   (correct-arch Python env/wheels), then grafts the assets from stage 1.

Patched at build time: nginx template `Origin` header rewritten from the
internal site name to `$proxy_x_forwarded_proto://$host` — required for
Socket.IO behind the public Olares hostname (`Invalid origin` errors otherwise).
Re-apply this patch on any image rebuild over a newer `frappe/base`.

Gotchas learned:

- Never `WORKDIR /home/frappe/frappe-bench` before `bench init` — bench refuses
  to init into an existing directory ("Bench instance already exists").
- `frappe/base` and `frappe/build` tags track the framework version tag
  (e.g. `v16.63.1`); they are multi-arch.
- The entrypoint links baked `/home/frappe/frappe-bench/assets` into
  `sites/assets` at every container start — keep that script intact.

## 3. Security model

- Single public entrance (Frappe has its own login page). `disable_signup`
  is set on the site and Website Settings during init: **invite-only**, users
  are added by the Administrator from Desk (User list) or invited via email.
- No shared default credentials: `ADMIN_EMAIL` / `ADMIN_PASSWORD` (min 12
  chars) are chosen on the install screen and stored in a k8s Secret with
  `helm.sh/resource-policy: keep` (survives upgrades; regenerated only if the
  namespace is deleted).
- MariaDB root password: 64-hex generated once into `<data>/secrets/db-root-password`
  with a mkdir lock; kept with the data so reinstalls never rotate it.
- Container hardening: uid 1000, non-root, `allowPrivilegeEscalation: false`,
  all capabilities dropped, seccomp RuntimeDefault; the only root container is
  the `init-permissions` busybox initContainer (non-recursive chown of data dirs).
- `apiTimeout: 0` disables the entrance proxy timeout so large uploads/streams
  complete; nginx allows `client_max_body_size 2g`, site `max_file_size` 2 GB.
- Outbound ports limited to 465/587 (SMTP) plus defaults; telemetry disabled
  during site init.
- Local AI API: Frappe Framework 16 core has no OpenAI-compatible LLM setting,
  so the chart does not wire the Olares Router. Custom apps built on top can
  call the local AI API from server scripts.

### Data protection (reinstall/update/upgrade)

- Database and site live in the app data volume — not in the pod or chart — so
  upgrade/reinstall never deletes data unless an explicit delete-data uninstall
  is chosen.
- `strategy: Recreate` (single replica) avoids two pods racing on the same
  volume; hostPath + rolling updates are incompatible.
- init container is idempotent: existing site → kept and re-configured, never
  re-created (`bench new-site` only runs when `site_config.json` is missing).
- Daily `bench backup --with-files` + 14-day retention in the app data volume.

## 4. Upgrade playbook

Framework upgrade (e.g. 16.63.1 → 16.65.0):

1. Check the upstream release notes for breaking changes (frappe/frappe releases)
   and confirm MariaDB 11.8 and Redis 7.4 compatibility.
2. Bump versions everywhere (see §1 checklist): workflow env, `values.yaml`,
   `Chart.yaml`, `OlaresManifest.yaml` (`spec.versionName`, `upgradeDescription`).
3. Push to `main` → GH Actions builds the multi-arch image; verify on GHCR
   (both arches listed, digest present).
4. Locally: `olares-cli chart lint frappe`, `olares-cli chart package frappe`,
   `olares-cli market upload frappe-<ver>.tgz`, then
   `olares-cli market upgrade frappe -s upload --watch`.
5. After upgrade verify: login page loads, Desk loads, a document save works,
   Socket.IO connects (no `Invalid origin` in console), backup CronJob ran.
6. If the release notes require a migration, run it explicitly:

```sh
kubectl -n <namespace> exec deploy/frappe -c backend -- bash \
  -c 'cd /home/frappe/frappe-bench && bench --site all migrate'
```

Do not rely on implicit auto-migration at boot; Frappe does not migrate
automatically on gunicorn restart.

Rebuild of the same framework version (image changes only):

- Bump the `-r<N>` suffix, update `values.yaml` + workflow `IMAGE_TAG`, rebuild,
  then a chart upload + `market upgrade` to restart workloads on the new image.

MariaDB major upgrade: never jump majors in-place in the running volume without
a backup; take a fresh `bench backup --with-files`, test the new major in a
throwaway install with a restored copy, then upgrade.

## 5. Release checklist (repo)

- [ ] `image/Dockerfile` + `image/start.sh` + `image/entrypoint.sh` changes tested locally for amd64
- [ ] GH Actions workflow builds and pushes both arches
- [ ] `olares-cli chart lint frappe` passes
- [ ] Versions in sync (§1), `upgradeDescription` updated
- [ ] Screenshots still current (update `screenshots/` if the UI changed)
- [ ] No secrets, internal hostnames, IPs or user identifiers in the repo
      (manifest references only public raw.githubusercontent.com URLs)
- [ ] Tag the release, e.g. `v1.0.0`

## 6. Known limitations / future ideas

- Single replica per workload (fine for invite-only teams; scale via resources
  before replicas — the shared volume assumes one writer per role).
- Backups go to the app data volume only; wire restic (restic is present in the
  image) or an external target for off-device copies.
- wkhtmltopdf is not shipped (Frappe 16 prefers headless Chromium, included).
- If an upstream AI/LLM feature lands in core, revisit wiring the Olares
  Router endpoint (base URL + key) as install-screen envs.
- Consider `options.appScope` / shared-subchart pattern if a second app should
  reuse this bench.
