# Barrows Cluster

Homelab Kubernetes cluster on Talos Linux, deployed with ArgoCD from this repo.
Node configuration and the Terraform bootstrap live in a separate private repo.

## Access

An app has up to two hostnames:

- **Internal:** `<app>.barrows.helegoeie.dev`, over LAN or Tailscale, through ingress-nginx.
- **Public:** `<app>.helegoeie.dev`, through a Cloudflare Tunnel. Only hostnames listed in
  [`apps/cloudflared/values.yaml`](apps/cloudflared/values.yaml) are reachable.
  Login is Cloudflare Access, except for `health`, which checks its own bearer tokens.

### Own apps

| App    | What it does                                   | Internal | Public |
|--------|------------------------------------------------|----------|--------|
| hub01  | Front page: today and the state of the homelab |          | [hub01](https://hub01.helegoeie.dev) |
| log01  | Workout and food log                           | [log01](https://log01.barrows.helegoeie.dev) | [log01](https://log01.helegoeie.dev) |
| vid01  | YouTube subscriptions without the algorithm    | [vid01](https://vid01.barrows.helegoeie.dev) | [vid01](https://vid01.helegoeie.dev) |
| read01 | Videos rewritten as EPUBs                      |          | [read01](https://read01.helegoeie.dev) |
| ward01 | Which clothes to buy next                      |          | [ward01](https://ward01.helegoeie.dev) |
| book01 | Book library, filled by ISBN scan (`apps/books`) | [book01](https://book01.barrows.helegoeie.dev) | [book01](https://book01.helegoeie.dev) |
| alb01  | Weekly album club (`apps/albums`)              |          | [alb01](https://alb01.helegoeie.dev) |
| crt01  | Phone remote that plays Plex on a CRT          | [crt01](https://crt01.barrows.helegoeie.dev) |        |
| health | Buffer for data sent by a phone Shortcut       |          | API only |

### Media

| App         | URL                                       |
|-------------|-------------------------------------------|
| Plex        | https://plex.barrows.helegoeie.dev        |
| Seerr       | https://seerr.barrows.helegoeie.dev       |
| Radarr      | https://radarr.barrows.helegoeie.dev      |
| Sonarr      | https://sonarr.barrows.helegoeie.dev      |
| Prowlarr    | https://prowlarr.barrows.helegoeie.dev    |
| Bazarr      | https://bazarr.barrows.helegoeie.dev      |
| qBittorrent | https://qbittorrent.barrows.helegoeie.dev |

Solvearr and Decluttarr run in the background and have no URL.

### Other services

| Service   | What it does                          | URL                                    |
|-----------|---------------------------------------|----------------------------------------|
| ArgoCD    | GitOps deployments                    | https://argocd.barrows.helegoeie.dev   |
| Forgejo   | Git, CI and container registry        | https://forgejo.barrows.helegoeie.dev  |
| Hubble    | Cilium network flows                  | https://hubble.barrows.helegoeie.dev   |
| files     | File sharing (dufs)                   | https://files.barrows.helegoeie.dev, https://files.helegoeie.dev |
| Ollama    | Local LLM for vid01's summaries       | in-cluster only                        |
| Minecraft | Game server with an RCON web console  | LAN/Tailscale (MetalLB)                |
| dbi       | Game dump server for DBI              | LAN only (MetalLB)                     |

## Stack

| Layer         | Tool                                             |
|---------------|--------------------------------------------------|
| OS            | Talos Linux                                      |
| GitOps        | ArgoCD (ApplicationSet)                          |
| Bootstrap     | OpenTofu (private repo)                          |
| Remote access | Tailscale, Cloudflare Tunnel + Access            |
| Load balancer | MetalLB                                          |
| Ingress       | ingress-nginx                                    |
| TLS           | cert-manager + Let's Encrypt (DNS-01, Cloudflare) |
| Network       | Cilium, with Hubble UI                           |
| Storage       | Longhorn                                         |
| Database      | CloudNativePG                                    |
| Backups       | Cloudflare R2 (Longhorn and Barman Cloud)        |
| Secrets       | Kubernetes secrets, created by hand, not in git  |
| Updates       | Renovate, weekly                                 |

`apps/workout` is shared infrastructure despite its name: its Postgres and Redis back Forgejo.

## Nodes

| Hostname | Role          | IP            |
|----------|---------------|---------------|
| ahrim    | control-plane | 192.168.1.201 |
| dharok   | worker        | 192.168.1.202 |
| guthan   | worker        | 192.168.1.203 |
| karil    | worker        | 192.168.1.204 |

## Backups

Longhorn backs up to R2 every night at 03:00 UTC and keeps three backups per volume.
**It is opt-in:** a volume without these labels on its PVC is not backed up.

```yaml
recurring-job-source.longhorn.io: enabled
recurring-job-group.longhorn.io/backup: enabled
```

For a volume that already exists, label the Longhorn volume too; see
[`recurring-job-backup.yaml`](apps/longhorn/templates/recurring-job-backup.yaml).
Postgres also archives its WAL to R2 and makes a base backup at 02:30 UTC.

## Adding a new app

Each app is a Helm chart in its own directory:

```
apps/<appname>/
├── app.yaml        # namespace: <namespace>
├── Chart.yaml      # own chart, or a wrapper with an upstream dependency
├── values.yaml     # chart values
└── templates/      # ingress.yaml, pvc.yaml, networkpolicy.yaml, ...
```

1. Create any secrets by hand; note the command as a comment in `app.yaml`.
2. Check the output with `helm template apps/<appname>`.
3. Push to `main`. ArgoCD finds every `apps/**/app.yaml` and deploys it.
4. For a public hostname, add a Cloudflare Access app first, then the entry in
   `apps/cloudflared/values.yaml`.
