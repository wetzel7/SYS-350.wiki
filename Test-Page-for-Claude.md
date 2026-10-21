# SYS-350 Enterprise Build - Student A (lsavage)

Terraform-managed infrastructure on a shared KVM/Docker hypervisor: 3 isolated Docker networks running 9 containerized services, plus 3 KVM virtual machines (Windows Server, Windows 11, Ubuntu Server) on an isolated NAT network, all driven from a single `main.tf` + `terraform.tfvars`.

This page follows the build chronologically and is organized to match the grading rubric. Each section is marked with its current status: Complete, Partial, or TODO. TODO and Partial sections list the exact steps left to finish and screenshot.

---

## 1. Project Setup & Variables

Terraform project scaffolded with `kreuzwerker/docker`, `dmacvicar/libvirt` (~> 0.9), and `hashicorp/tls` providers. Core variables defined: `student_name`, `networks`, `corp_octet`, `services` map, `vms` map, plus host-specific overrides (`win_server_image_path`, `hashed_passwd`, `bios_vms`).

---

## 2. Docker Networks (4 pts) - Status: Complete

Three isolated bridge networks created, one per segment:

| Network | Services |
| --- | --- |
| `lsavage-devops-net` | gitea, drawio, excalidraw |
| `lsavage-internal-net` | vaultwarden, stirlingpdf, privatebin |
| `lsavage-web-net` | mysql, wordpress, homepage |

Screenshot: `docker network ls` output. Drag in `01-docker-network-ls.png`.

---

## 3. Docker Containers (10 pts) - Status: Complete

All 9 containers deployed and running across the 3 networks (gitea, mysql, wordpress, drawio, vaultwarden, stirlingpdf, privatebin, excalidraw, homepage).

Screenshot: `docker ps` output showing all 9 containers up. Drag in `02-docker-ps.png`.

---

## 4. Container Functionality Screenshots (12 pts) - Status: Complete

Browser-driven and CLI proof that each service is not just running, but actually functional.

**All 8 of 8 confirmed working:**
- gitea: landing page loads cleanly. Drag in `09-gitea-functional.png`.
- wordpress: live front-end serving the default "Hello world!" post. Drag in `14-wordpress-functional.png`.
- drawio: canvas loaded, empty diagram ready. Drag in `10-drawio-functional.png`.
- stirlingpdf: tool homepage with all tool tiles visible. Drag in `12-stirlingpdf-functional.png`.
- mysql: no web UI, verified via CLI. `docker exec -it lsavage-mysql mysql -u root -p -e "SHOW DATABASES;"` returns `information_schema`, `mysql`, `performance_schema`, `sys`, and `wordpress`, confirming the database WordPress connects to actually exists. Drag in `17-mysql-functional.png`.
- privatebin: created and submitted a real paste (AES-256 client-side encryption via the browser's Web Crypto API) through an SSH tunnel to `http://localhost:3004`. Web Crypto only requires a secure context, and `localhost` satisfies that over plain HTTP, so no TLS was needed here. Drag in `32-privatebin-functional.png`.
- vaultwarden: created an account and logged into a working vault. This app hard-checks `location.protocol === "https:"` in its own code (stricter than the Web Crypto secure-context rule), so the `localhost` trick alone wasn't enough. Fixed by running a throwaway Caddy container as a TLS front end with an internally-issued self-signed cert (`tls internal` in a Caddyfile, bound to hostname `localhost`, reverse-proxying to `lsavage-vaultwarden:80`), tunneled alongside the other ports and accessed at `https://localhost:3444`. Drag in `33-vaultwarden-functional.png`.

Notes on the HTTPS/secure-context issue (resolved):
- Both `vaultwarden` and `privatebin` initially failed over plain `http://192.168.3.212:...` because their client-side crypto requires a secure context, which plain HTTP over a LAN IP does not provide.
- `privatebin` only needs the actual Web Crypto API to be present, and browsers treat `localhost` as a secure context regardless of protocol — so tunneling the port and browsing `http://localhost:<port>` was enough.
- `vaultwarden` additionally enforces a literal `https:` protocol check in its own app code, so it needed real TLS. A disposable Caddy container (`caddy:latest`, not part of the Terraform-managed infra) was used purely to terminate TLS with an internally-issued cert in front of it for this proof, then removed with `docker rm -f vw-tls`.

---

## 5. Network Isolation (4 pts) - Status: Complete

Proof that a container on `lsavage-devops-net` cannot reach a container on `lsavage-web-net`.

```bash
docker inspect lsavage-wordpress --format '{{(index .NetworkSettings.Networks "lsavage-web-net").IPAddress}}'
# -> 172.20.0.3
docker run --rm --network lsavage-devops-net curlimages/curl curl -m 3 http://172.20.0.3:80
# -> curl: (28) Connection timed out after 3001 milliseconds
```

The timeout confirms the two Docker network segments are isolated from each other at the bridge level. Drag in `18-network-isolation.png`.

---

## 6. Docker Terraform (10 pts)

Graded directly from `main.tf`'s Docker resources (networks, containers, env vars, volumes). No screenshot required. File is committed to the repo; see Git Repository section below.

---

## 7. Self-Hosted Apps (4 pts) - Status: Complete

Two self-hosted picks from selfh.st/apps: excalidraw and homepage.

- excalidraw: canvas and toolbar loaded. Drag in `15-excalidraw-functional.png`.
- homepage: dashboard rendering widgets, groups, and bookmarks. Drag in `16-homepage-functional.png`.

Notes on the fix applied to get `homepage` working:
- Hit "Host validation failed" initially. Newer `gethomepage/homepage` builds require an explicit `HOMEPAGE_ALLOWED_HOSTS` env var listing every hostname/IP:port it's served from. Added `HOMEPAGE_ALLOWED_HOSTS = "192.168.3.212:3009"` to the `homepage` service's `env` block in `terraform.tfvars`.
- That surfaced a second issue: the generic `docker_container.service` resource in `main.tf` had no `volumes` support at all, so `homepage` couldn't create its `/app/config` directory and crashed with `ENOENT` on `/app/config/settings.yaml`. Added a `dynamic "volumes"` block to the resource (driven by an optional `volumes` key on each service) and gave `homepage` an anonymous Docker-managed volume at `/app/config`.
- Also had to force a `terraform apply -replace=` the first time, since Terraform didn't treat the initial `env`-only change as forcing container recreation on its own.

---

## 8. KVM VMs (10 pts) - Status: Complete

All 3 VMs (`lsavage-win-srv`, `lsavage-win11`, `lsavage-ubuntu-srv`) running on the shared hypervisor.

Screenshots: `virsh list --all` showing all 3 running. Drag in `03-virsh-list-all-a.png` and `04-virsh-list-all-b.png`.

Notes on fixes applied to get here:
- `lsavage-win-srv`'s golden image is Legacy BIOS/MBR-partitioned, not UEFI/GPT. Added a `bios_vms` variable so `main.tf` boots it without OVMF/UEFI.
- Both Windows VMs needed `cpu = { mode = "host-passthrough" }`. The default QEMU CPU model lacks SSE4.2/POPCNT, which Windows 11 24H2 and Server 2025 require to boot at all.
- `cloud-init-server.yaml` was missing its required literal `#cloud-config` first line. cloud-init was silently discarding the entire user-data file (no user, password, or packages applied). Fixed and redeployed.

---

## 9. KVM Network (4 pts) - Status: Complete

All 3 VMs share `lsavage-corp-lan` (`192.168.50.0/24`, NAT, DHCP `.100`-`.254`) and can reach each other.

Screenshots: `virsh net-list` / `net-dumpxml` / `domifaddr` showing 192.168.50.x addresses. Drag in `05-kvm-network-a.png`, `06-kvm-network-b.png`, `07-kvm-network-c.png`.

---

## 10. KVM Terraform (10 pts)

Graded directly from `main.tf`'s libvirt resources (domains, networks, cloud-init, disks). No screenshot required. File is committed to the repo; see Git Repository section below.

---

## 11. VM Access Screenshots (12 pts) - Status: Complete

One screenshot per VM showing a successful logged-in session.

- Ubuntu: SSH session as `lsavage@lsavage-ubuntu-srv`, confirming the `#cloud-config` fix works end to end. Drag in `19-ubuntu-ssh-access.png`.
- Windows Server: VNC console session (TigerVNC, tunneled over SSH from `virsh vncdisplay`), logged in as `win-7a8ntfqtr7h\administrator`, pinging the gateway and the Ubuntu VM successfully. Drag in `20-winsrv-console-access.png`.
- Windows 11: same VNC console approach, logged in, pinging both other VMs successfully. Drag in `22-win11-console-access.png`.

Note: connecting `virt-viewer` directly inside an SSH terminal session fails with a "cannot open display" error, since it's a GUI app with no X11 display to render on. Worked around this by using libvirt's built-in VNC graphics device (already configured in `main.tf`), tunneling the VNC port over SSH, and connecting with a local VNC client (TigerVNC Viewer) instead.

---

## 12. RDP Screenshots (8 pts) - Status: Complete

Separate from VM Access above. Requires an actual RDP session (not VNC/console) to each Windows VM.

- Windows Server: live `mstsc` session to `192.168.50.215`, `whoami` confirming `win-7a8ntfqtr7h\administrator` inside the session. Drag in `21-winsrv-rdp-session.png`.
- Windows 11: live RDP session via Nexterm's built-in RDP client, desktop visible with Settings open and PowerShell confirming `whoami` as `desktop-8qm7o7h\champuser`. Drag in `27-nexterm-rdp-win11.png`.

Notes on troubleshooting:
- The registry path `HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server` didn't exist on either image when attempted directly, so `Set-ItemProperty` failed. The `Win32_TerminalServiceSetting` WMI method worked instead and doesn't depend on that key already existing.
- Enabling RDP via registry/WMI doesn't always take effect immediately. A `Restart-Service TermService -Force` (or a full reboot) was needed before `Test-NetConnection -ComputerName localhost -Port 3389` returned `TcpTestSucceeded: True`.
- Windows 11 specifically refused direct `mstsc` connections with `STATUS_LOGON_FAILURE (0xC000006D)` even after confirming: RDP enabled via WMI, firewall rules enabled for all profiles, the account present in Remote Desktop Users, and Network Level Authentication disabled via `Win32_TSGeneralSetting.SetUserAuthenticationRequired(0)` followed by a reboot. The same credentials worked immediately over SSH (direct and through Nexterm) and over RDP through Nexterm's own browser-based client, confirming the account and RDP service were both fine — the failure was isolated to `mstsc`'s specific negotiation with this VM, not the credentials or the server. Nexterm's RDP client was used as the working alternative for the required screenshot.

---

## 13. NextTerm + RDP/SSH (5 pts) - Status: Complete

Nexterm (self-hosted SSH/RDP/VNC bastion, `nexterm/aio:latest`) deployed as a Docker container on the `devops` network, port 6989 mapped to 3010 externally.

- Nexterm web UI, logged in as admin, with winsrv/win11 connections listed. Drag in `23-nexterm-ui.png`.
- SSH session to Windows Server through Nexterm, `whoami` confirming the session is live. Drag in `25-nexterm-ssh-winsrv.png`.
- SSH session to Windows 11 through Nexterm, `whoami` confirming `desktop-8qm7o7h\champuser`. Drag in `26-nexterm-ssh-win11.png`.
- RDP session to Windows 11 through Nexterm (also used as the Section 12 RDP proof for Windows 11, see above). Drag in `27-nexterm-rdp-win11.png`.

Setup notes:
- OpenSSH Server was enabled on both Windows VMs (`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`, `Start-Service sshd`, firewall rule for port 22) so Nexterm could reach them over SSH.
- `ENCRYPTION_KEY` env var generated with `openssl rand -base64 32` and set in `terraform.tfvars` for the Nexterm service.

---

## 14. Git Repository (4 pts) - Status: Complete

Repo contains `enterprise-build/main.tf`, `cloud-init-server.yaml`, `README.md`, `.gitignore`. `.gitignore` excludes `.terraform/`, `*.tfstate*`, `*.tfvars`. `terraform.tfvars` is not committed (contains host-specific paths/secrets). A redacted example lives in the README instead.

Screenshot: `git add` / `git commit` / `git status` showing a clean working tree. Drag in `08-git-commit-status.png`.

---

## 15. Add/Remove Demo (3 pts) - Status: Complete

Removed and restored the `excalidraw` service as a live demo of Terraform-managed add/remove.

1. Commented out the `excalidraw` entry in `terraform.tfvars`.
2. `terraform plan` showed `Plan: 0 to add, 0 to change, 1 to destroy`, with only `docker_container.service["excalidraw"]` in the diff. Drag in `28-addremove-plan.png`.
3. `terraform apply` destroyed only that container: `Apply complete! Resources: 0 added, 0 changed, 1 destroyed.` Drag in `29-addremove-apply-destroy.png`.
4. `docker ps` confirmed `lsavage-excalidraw` was gone while all other 9 `lsavage-*` containers stayed up and healthy. Drag in `30-addremove-docker-ps-after.png`.
5. Uncommented the entry and ran `terraform apply` again: `Plan: 1 to add, 0 to change, 0 to destroy`, then applied successfully.
6. `docker ps` confirmed `lsavage-excalidraw` back up and healthy, alongside everything else. Drag in `31-addremove-docker-ps-restored.png`.

---

## Redacted `terraform.tfvars` Example

```hcl
student_name = "lsavage"
networks      = ["devops", "internal", "web"]
corp_octet    = 50

services = {
  gitea       = { image = "gitea/gitea:latest", network = "devops" }
  mysql       = { image = "mysql:8.0", network = "web" }
  wordpress   = { image = "wordpress:latest", network = "web" }
  drawio      = { image = "jgraph/drawio:latest", network = "devops" }
  vaultwarden = { image = "vaultwarden/server:latest", network = "internal" }
  stirlingpdf = { image = "frooodle/s-pdf:latest", network = "internal" }
  privatebin  = { image = "privatebin/nginx-fpm-alpine:latest", network = "internal" }
  excalidraw  = { image = "excalidraw/excalidraw:latest", network = "devops" }
  homepage    = {
    image   = "ghcr.io/gethomepage/homepage:latest"
    network = "web"
    ports   = [{ internal = 3000, external = 3009 }]
    env = {
      HOMEPAGE_ALLOWED_HOSTS = "192.168.3.212:3009"
    }
    volumes = [
      { container_path = "/app/config" }
    ]
  }
}

vms = {
  "lsavage-win-srv"    = { os = "win-server" }
  "lsavage-win11"      = { os = "win11" }
  "lsavage-ubuntu-srv" = { os = "ubuntu-server", memory_mb = 2048, vcpu = 1 }
}

win_server_image_path = "REDACTED_PATH"
hashed_passwd          = "REDACTED_SHA512_HASH"
bios_vms               = ["lsavage-win-srv"]
```
