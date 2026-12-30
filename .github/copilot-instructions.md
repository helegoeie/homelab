# Homelab — Copilot Instructions

Public GitOps repo for the **Barrows Cluster** — a Talos Linux + Kubernetes homelab deployed
via ArgoCD. This repo contains Helm charts/values and ArgoCD manifests, no application source
code except the small `health` service (`apps/health/files/`). Node provisioning and Terraform live in the sibling
`homelab-private` repo (never made public).

## Architecture

- **Bootstrap:** `bootstrap/root-app.yaml` (ArgoCD root Application) + `bootstrap/appset.yaml`
  (an ApplicationSet that auto-discovers every `apps/**/app.yaml`). Adding an app = adding a
  directory under `apps/`; no manual ArgoCD registration needed.
- **App layout:** each `apps/<name>/` (media apps: `apps/media/<name>/`) is a Helm chart:
  ```
  apps/<name>/
  ├── app.yaml        # only `namespace: <namespace>`; the ApplicationSet builds the Application
  ├── Chart.yaml      # own chart, or an upstream dependency when wrapping a public chart
  ├── values.yaml     # chart values, committed to git
  └── templates/      # ingress.yaml, pvc.yaml, networkpolicy.yaml, etc.
  ```
- **After bootstrap, everything is deployed via ArgoCD — never `kubectl apply` directly.**
  Changing a running app means editing `values.yaml`/`templates/` here and letting ArgoCD sync.
- **Ingress duality** — every app is reachable on at most two hostnames, and both must be
  wired independently:
  - Internal: `<app>.barrows.helegoeie.dev` → A record → 192.168.1.240 (MetalLB) → ingress-nginx.
  - Public: `<app>.helegoeie.dev` → CNAME → Cloudflare Tunnel → cloudflared → ClusterIP. Public
    exposure additionally requires an entry under `ingress:` in `apps/cloudflared/values.yaml`
    (its tunnel catch-all 404s anything not listed there).
  - Never put Plex/streaming behind the Cloudflare Tunnel (violates Cloudflare free-plan ToS).
- All Ingress resources use `cert-manager.io/cluster-issuer: letsencrypt` (DNS01 via Cloudflare).
- Public hostnames sit behind Cloudflare Access; create the Access app before adding the tunnel
  entry. The exception is `health`, which checks its own bearer tokens.
- The source of the self-built apps (log01, vid01, alb01, book01, read01, hub01, ward01, crt01) lives in
  separate repos; Forgejo Actions builds the images. This repo only holds their charts.

## Key conventions

- One ArgoCD Application per tool/app; app name = directory name under `apps/`.
- Helm values live in git next to the Application manifest — no external values stores.
- Media-stack app wiring (Prowlarr → *arr apps → qBittorrent/Solvearr, Seerr → Plex, etc.) is
  done once through each app's own UI, not declared in Helm values. Decluttarr reads its
  `RADARR_KEY`/`SONARR_KEY`/`QBITTORRENT_*` values from a Kubernetes secret.
- Secrets are created by hand and never committed: this repo is public. The `kubectl create
  secret` command goes as a comment in the app's `app.yaml` (sometimes `values.yaml` or the
  template that uses it).
- Most apps carry their own ingress-only NetworkPolicy. A new caller of an app (e.g. another app
  using Ollama or the shared Redis) must be added to that policy.

There is no build/test/lint tooling in this repo — validate changes by checking the rendered
Helm output (`helm template apps/<name>`) and letting ArgoCD reconcile.

## Backups

- Longhorn backs up to Cloudflare R2 every night at 03:00 UTC and keeps three per volume.
  **It is opt-in:** a PVC needs both labels, or the volume is not backed up:
  `recurring-job-source.longhorn.io: enabled` and
  `recurring-job-group.longhorn.io/backup: enabled`.
- Longhorn copies PVC labels only when it creates a volume. For an existing volume, also label
  the Longhorn volume; the command is in `apps/longhorn/templates/recurring-job-backup.yaml`.
- `workout-pg` also archives its WAL to R2 and makes a base backup at 02:30 UTC (Barman Cloud).
- **Before deleting a PVC, check that its volume has a recent backup.** Without the label, the
  data is unrecoverable.
- `kubectl get backup` resolves to Longhorn; use `backups.postgresql.cnpg.io` for Postgres.
- The R2 bucket should stay under the 10 GB free tier, so think before opting in a large volume.

## ⚠️ Critical: `apps/workout` is shared infrastructure, not a leftover app

Despite its name, `apps/workout` (namespace `workout`) hosts the **shared CNPG Postgres cluster
(`workout-pg`) and Redis** that back **Forgejo** (`apps/forgejo/values.yaml`). It is *not* a
database for `log01`, which is self-contained on SQLite.

- **Before deleting or modifying any namespace/service here, grep every other app's
  `values.yaml` for references to that namespace** (e.g. `workout.svc.cluster.local`,
  `workout-pg`, `workout-redis`). Don't assume a namespace is single-purpose just because its
  name matches one app.
- DB roles are declared via `spec.managed.roles` on the `Cluster` resource, with a
  `passwordSecret` ref. Spell out the CNPG defaults (`connectionLimit`, `inherit`): ArgoCD
  compares list items whole, and leaving them out keeps the app OutOfSync.
- Zitadel was removed; there is no SSO provider in the cluster.

## Other gotchas

- The Forgejo ingress (`apps/forgejo/templates/ingress.yaml`) needs
  `nginx.ingress.kubernetes.io/proxy-body-size: 512m` for its container registry — nginx's
  1MB default causes `docker push` to fail with `413 Request Entity Too Large` on image layers.
