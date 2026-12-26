<p align="center">
  <img src="docs/app-icon.png" width="128" height="128" alt="Ostgate app icon">
</p>

<h1 align="center">Ostgate</h1>

<p align="center">
  SSH, RDP, SFTP and TCP tunnels to Google Compute Engine VMs through Identity-Aware Proxy,<br>
  GKE clusters and Cloud Shell. A native macOS app. No public IPs, no gcloud.
</p>

<p align="center">
  <a href="https://github.com/ostgate/ostgate-iap-app/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://ostgate.app">Website</a> ·
  <a href="https://ostgate.app/docs">Docs</a> ·
  <a href="https://ostgate.app/security">Security</a> ·
  <a href="CHANGELOG.md">Release notes</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ssh-dark.png">
  <img src="docs/screenshots/ssh-light.png" alt="An SSH terminal tab in Ostgate">
</picture>

Ostgate reaches Google Compute Engine (GCE) VMs on Google Cloud (GCP) through Identity-Aware
Proxy (IAP): SSH terminals, RDP desktops, SFTP and TCP tunnels to instances with no public
IP and no bastion host. It runs entirely on your Mac and talks to Google's APIs as you;
there is no Ostgate server in the path. If you know Google's Windows-only IAP Desktop,
Ostgate is IAP Desktop for the Mac: the same IAP TCP forwarding and project setup, as a
native macOS app. Since 0.0.8 it also browses GKE clusters, private ones included, and opens
each account's Cloud Shell. Since 0.1.0 AI agents on your Mac can work in Google Cloud
through it, as far as the levels you set allow.

This repository hosts the release builds, release notes and issue tracker. The source code is
not public.

## Features

- **Connections.** SSH terminal tabs, embedded Remote Desktop (RDP) for Windows VMs, an SFTP
  file browser, and TCP tunnels from any VM port to `127.0.0.1` with presets for PostgreSQL,
  MySQL, SQL Server, Redis and HTTP(S).
- **Bastion forwards.** One SSH session through a chosen VM carries several forwards to
  anything that VM can reach, such as an internal load balancer or a Cloud SQL private IP.
  A forward with a host alias can listen on a port below 1024, such as 443 or 22, through
  the Ostgate port helper, which you allow once in System Settings.
- **Cloud SQL and Cloud Run.** Open a tunnel to a Cloud SQL private IP, or an internal-only
  Cloud Run service in the browser, through IAP.
- **GKE clusters.** Every pinned project's clusters in one list; pods, workloads, Services,
  Ingresses, ConfigMaps, Secrets, nodes and events with live updates, read-only YAML, pod
  logs, port-forwards, a shell in a container, single-file copies to and from a container,
  restarts, cost and rightsizing, security findings, Workload Identity and traffic-path
  checks. Private clusters work through the DNS endpoint, the Connect gateway or a bastion
  VM over IAP. Upload needs Kubernetes 1.30 or later and does not work through the Connect
  gateway; Download works in both cases. Neither works on a cluster Ostgate reaches only
  through its public endpoint. **Use with kubectl…** lets kubectl and k9s sign in through
  Ostgate, without gcloud.
- **Cloud Shell.** Each account's Cloud Shell in a terminal tab, with gcloud signed in as that
  account, and in a file browser.
- **AI agents.** An MCP server per account for Claude Code, Claude Desktop, Cursor, VS Code,
  Codex and Antigravity. Agents are off until you turn them on.
  [What agents can do and what you decide](#ai-agents).
- **Several Google accounts side by side,** each with its own tokens, SSH key, tunnels and
  settings, in a rail on the left with a problems badge per account and `⌥⌘1…9` to switch.
- **Menu bar.** The icon counts live and failed connections; its panel lists them by
  account with Copy, Stop, Diagnose and Retry, plus open sessions and Quick Connect.
- **Sessions that say where they go.** Every SSH and RDP tab carries a session bar with its
  status, account, `user@vm`, address, route and Disconnect.
- **Files.** Upload and download whole folders. A download of a folder, or of five or more
  items, is packed with `tar` on the VM and sent over the same connection, with nothing
  written to the VM's disk. Without GNU `tar` there, the files come over SFTP.
- **Tunnels that stay up** through relay drops, Wi-Fi outages and sleep, with a choice of the
  VM's network interface and a per-tunnel access level (Ostgate only, your processes, or any
  local process).
- **SSH keys generated on your Mac** (Secure Enclave P-256 where available) and published
  through OS Login or instance metadata. The host keys of VMs are verified.
- **Terminal integration.** One click adds a `Host *.gcp` block to `~/.ssh/config`, so
  `ssh INSTANCE.ZONE.PROJECT.gcp` works from any terminal, IDE or script. Before ssh or
  kubectl gets an account's token, Ostgate names who asked and takes Touch ID or your Mac's
  password. The permission ends after 2 hours unused, and after 12 hours at most.
- **Connection Doctor** checks why a connection failed. It names a missing
  `roles/iap.tunnelResourceAccessor` or a stopped VM and gives the command that fixes it. When
  IAP can't reach the port, it lists what to check, first the firewall rule for
  `35.235.240.0/20`.

<table>
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/resources-dark.png">
        <img src="docs/screenshots/resources-light.png" alt="Resources: instances across projects and accounts">
      </picture>
    </td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/tunnels-dark.png">
        <img src="docs/screenshots/tunnels-light.png" alt="Tunnels and bastion forwards">
      </picture>
    </td>
  </tr>
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/gke-pods-dark.png">
        <img src="docs/screenshots/gke-pods-light.png" alt="GKE: a cluster's pods with CPU and memory use">
      </picture>
    </td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/gke-logs-dark.png">
        <img src="docs/screenshots/gke-logs-light.png" alt="GKE: a pod's logs in a tab, with search">
      </picture>
    </td>
  </tr>
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/cloudsql-dark.png">
        <img src="docs/screenshots/cloudsql-light.png" alt="Resources: Cloud SQL instances across projects and accounts">
      </picture>
    </td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/cloudshell-dark.png">
        <img src="docs/screenshots/cloudshell-light.png" alt="Cloud Shell: one card per account, one running and one stopped, with Open Terminal and Browse Files">
      </picture>
    </td>
  </tr>
</table>

## AI agents

Ostgate runs an MCP server for each Google account. An agent connected to it works as that
account, so Google Cloud IAM still decides what it can reach, and your levels can only narrow
that.

What agents can do, where you allow it:

- Read projects, VMs, GKE clusters, Kubernetes objects, Cloud Run, Cloud SQL and Pub/Sub
  topics, serial output, events, logs and metrics, and other Google Cloud resources through a
  list of read-only Google API methods.
- Run a command on a Linux VM or in a pod, open a tunnel to a VM, and check why a connection
  fails.
- Start and stop VMs, restart GKE workloads, delete pods, split a Cloud Run service's traffic,
  and create, change or delete other Google Cloud resources, one per request, with the
  methods Ostgate offers.
- Read the value of a Kubernetes Secret key or a Secret Manager version.

What you decide, in the **Agents** area:

- Agents are off until you turn them on. You set a level per account, folder, project or
  resource.

  | Level | What an agent gets |
  | --- | --- |
  | Off | Nothing |
  | Read | Reads. Secret values ask you each time |
  | Ask | Reads, and changes, commands and tunnels that you approve first |
  | Full | Also changes without asking, where Ostgate knows the kind of change. Changes that deploy code or run something, calls that only cost money, commands and tunnels still ask |

- Deletes, secret values and pod commands ask every time. For a command or tunnel on a VM you
  can allow that VM for a session of at most 60 minutes.
- IAM and access changes, keys and tokens, and free-form requests are denied until you open
  them, and then every such call asks you.
- Turning agents on or widening their access needs Touch ID or your Mac's password. **Stop
  All** in the menu bar turns agents off everywhere, and a journal on your Mac records each
  request that Ostgate decides by your levels, with the decision.

The levels cover what an agent does through Ostgate. Credentials that are already on the Mac,
such as gcloud logins and `~/.kube/config`, are outside them, and the sheet that turns agents
on warns about those it finds. The [AI agents](https://ostgate.app/docs/agents) page lists
every tool, the limits and the client setup.

## Screen recordings

The recordings use invented projects and VMs.

SSH to a GCP VM without an external IP: ⌘K opens Quick Open, part of the VM's name finds
it, and Return opens an SSH tab through IAP.

![SSH to a GCP VM without an external IP from a Mac, opened from Quick Open in Ostgate](docs/media/ssh-quick-open.gif)

SFTP to a GCP VM from a Mac: a folder uploads, then a remote folder downloads as one ZIP.

![SFTP to a GCP VM from a Mac: folder upload and ZIP download in Ostgate's file browser](docs/media/sftp-transfer.gif)

Port forwarding over IAP: the PostgreSQL preset forwards port 5432 of a VM to
`127.0.0.1:5432` on the Mac.

![Port forwarding to a GCP VM over IAP: a PostgreSQL tunnel listening on 127.0.0.1:5432](docs/media/postgres-tunnel.gif)

Several Google accounts in one window: the account rail switches between them, and
Resources lists only the selected account's VMs.

![Several Google accounts on a Mac: switching Google Cloud accounts in Ostgate's account rail](docs/media/account-switch.gif)

RDP to a Windows VM on Google Cloud from a Mac: the credential form, the connection stages,
then the Windows desktop in a tab.

![RDP to a Windows VM on Google Cloud from a Mac through IAP, in an Ostgate tab](docs/media/rdp-session.gif)

Cloud SQL on a private IP: Open Tunnel… in the Cloud SQL tab forwards a PostgreSQL
instance through a bastion VM over IAP to `127.0.0.1:5432`.

![Cloud SQL private IP from a Mac: a tunnel through a bastion VM over IAP to 127.0.0.1:5432 in Ostgate](docs/media/cloudsql-tunnel.gif)

## Requirements

- macOS 15 or later, Apple Silicon.
- A Google account with access to a Google Cloud project that allows IAP TCP forwarding: the
  `roles/iap.tunnelResourceAccessor` role and a firewall rule admitting `35.235.240.0/20`.
  [Project setup](https://ostgate.app/docs/google-cloud-setup) walks through it.
- No gcloud SDK.

## Install

1. Download `Ostgate-<version>.dmg` from [Releases](https://github.com/ostgate/ostgate-iap-app/releases/latest).
2. Open it and drag **Ostgate** onto **Applications**.
3. Launch Ostgate and sign in with Google in your own browser.

Every build is signed with a Developer ID certificate and notarized by Apple, so it opens
without Gatekeeper warnings. To check a download yourself:

```sh
shasum -a 256 Ostgate-<version>.dmg            # compare with the release notes
spctl -a -vv -t open --context context:primary-signature Ostgate-<version>.dmg
codesign -dv /Applications/Ostgate.app 2>&1 | grep TeamIdentifier   # C83FBCDMHY
```

## Guides

Step-by-step pages on [ostgate.app/guides](https://ostgate.app/guides), each with the manual
route through the Cloud Console and gcloud first:

- [IAP Desktop for Mac: what carries over](https://ostgate.app/iap-desktop-mac)
- [gcloud start-iap-tunnel vs Ostgate: IAP on a Mac](https://ostgate.app/guides/gcloud-start-iap-tunnel-vs-ostgate)
- [SSH to a VM without a public IP from a Mac](https://ostgate.app/guides/ssh-gce-without-public-ip-mac)
- [GCP VM SSH not working: permission denied, port 22](https://ostgate.app/guides/gcp-vm-ssh-not-working)
- [VS Code Remote-SSH to a GCP VM through IAP on a Mac](https://ostgate.app/guides/vscode-remote-ssh-gcp-vm-iap-mac)
- [Several Google accounts on a Mac with gcloud and Ostgate](https://ostgate.app/guides/multiple-google-accounts-gcp-mac)
- [SFTP to a GCP VM from a Mac, no external IP](https://ostgate.app/guides/sftp-gcp-vm-mac)
- [scp and rsync to a GCP VM without an external IP](https://ostgate.app/guides/scp-rsync-gcp-vm-iap-mac)
- [RDP to a Windows VM on Google Cloud from a Mac](https://ostgate.app/guides/rdp-windows-vm-gcp-mac)
- [RDP errors on Compute Engine Windows VMs: 0x204, 0x4, license servers](https://ostgate.app/guides/rdp-errors-gcp-windows-vm)
- [Set or reset a GCP Windows VM password from a Mac](https://ostgate.app/guides/gcp-windows-vm-password)
- [Port forwarding to a GCP VM over IAP](https://ostgate.app/guides/port-forwarding-gcp-vm-iap-mac)
- [Cloud SQL on a private IP from a Mac](https://ostgate.app/guides/cloud-sql-private-ip-mac)
- [DBeaver, DataGrip or TablePlus to a Cloud SQL private IP](https://ostgate.app/guides/cloud-sql-dbeaver-datagrip-tableplus-mac)
- [Connect to Memorystore Redis or Valkey from a local machine](https://ostgate.app/guides/memorystore-redis-valkey-from-mac)
- [Forward ports 443 and 22 to your Mac over IAP](https://ostgate.app/guides/forward-ports-below-1024-mac)
- [Reach any internal load balancer from a Mac through an IAP bastion](https://ostgate.app/guides/internal-load-balancer-iap-bastion-mac)
- [Open an internal Cloud Run service from a Mac](https://ostgate.app/guides/cloud-run-functions-internal-mac)
- [IAP TCP forwarding: the 35.235.240.0/20 firewall rule and IAM checklist](https://ostgate.app/guides/iap-tcp-forwarding-firewall)
- [IAP tunnel slow or disconnecting on a Mac](https://ostgate.app/guides/iap-tunnel-slow-disconnecting-mac)
- [IAP tunnel error codes 4003, 4033, 4047](https://ostgate.app/guides/iap-tunnel-errors)
- [The Azure Bastion and AWS Session Manager equivalent in GCP](https://ostgate.app/guides/azure-bastion-equivalent-gcp)
- [gcloud crashed (DatabaseError): file is not a database](https://ostgate.app/guides/gcloud-file-is-not-a-database)
- [PuTTY and WinSCP for GCP VMs on a Mac, over IAP](https://ostgate.app/guides/putty-winscp-gcp-vm-mac)
- [Termius with GCP VMs over IAP on a Mac](https://ostgate.app/guides/termius-gcp-vm-iap-mac)
- [Royal TSX with GCP VMs over IAP on a Mac](https://ostgate.app/guides/royal-tsx-gcp-vm-iap-mac)
- [Let Claude Code or Cursor work on a private GCP VM](https://ostgate.app/guides/ai-agent-ssh-gcp-vm-iap-mac)

GKE:

- [kubectl to a private GKE cluster from a Mac](https://ostgate.app/guides/private-gke-cluster-kubectl-mac)
- [kubectl for GKE without gcloud on a Mac](https://ostgate.app/guides/kubectl-gke-without-gcloud-mac)
- [gke-gcloud-auth-plugin on a Mac](https://ostgate.app/guides/gke-gcloud-auth-plugin-mac)
- [kubectl times out on a GKE cluster: find the setting that blocks it](https://ostgate.app/guides/gke-kubectl-timeout-authorized-networks)
- [x509: certificate signed by unknown authority on the GKE DNS endpoint](https://ostgate.app/guides/gke-dns-endpoint-x509-unknown-authority)
- [Port-forward to a GKE Service that survives pod restarts](https://ostgate.app/guides/kubectl-port-forward-gke-mac)
- [kubectl exec on GKE: pods/exec forbidden, the wrong container, no shell](https://ostgate.app/guides/kubectl-exec-forbidden-gke)
- [kubectl logs from all pods of a Deployment at once](https://ostgate.app/guides/kubectl-logs-all-pods-deployment)
- [Which pods use this ConfigMap or Secret?](https://ostgate.app/guides/kubernetes-configmap-secret-used-by)
- [OOMKilled and exit code 137 on GKE](https://ostgate.app/guides/gke-oomkilled-exit-code-137)
- [GKE Ingress shows unhealthy backends while pods are ready](https://ostgate.app/guides/gke-ingress-unhealthy-backends)

## Licence and trial

Ostgate is commercial software. It starts with a 7-day free trial, with no sign-up; after
that it needs a licence key, which covers the whole app. Personal: $79 a year or $9 a month,
one person on two Macs. Business: $129 per user a year or $14 per user a month, two Macs per
user. See [Pricing](https://ostgate.app/pricing).
Use of the app is governed by the [Terms of Service](https://ostgate.app/terms); see
[LICENSE](LICENSE).

## Privacy

Your Google tokens are stored in the macOS Keychain. API calls go directly from your Mac to
Google. There is no telemetry. The [Privacy Policy](https://ostgate.app/privacy) lists what
each OAuth scope is used for and where data is stored.
For a security review, the [security overview](https://ostgate.app/security) covers the data
flow, keys, local listeners, hosts to allow and signing.

What an AI agent reads through Ostgate goes to that agent, and an agent that uses a cloud model
sends it on to its AI provider. At launch and once a day Ostgate fetches signed lists of agent
restrictions and methods from catalog.ostgate.app. The request carries no licence key, account
or device ID.

## Support

- Bugs and feature requests: [open an issue](https://github.com/ostgate/ostgate-iap-app/issues/new/choose).
- Security problems: see [SECURITY.md](SECURITY.md); please do not file them as public issues.
- Everything else: [support@ostgate.app](mailto:support@ostgate.app).

---

Not affiliated with, endorsed by, or sponsored by Google. Google Cloud, Compute Engine and
Identity-Aware Proxy are trademarks of Google LLC.
