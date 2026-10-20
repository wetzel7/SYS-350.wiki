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

**Done (6 of 8):**
- gitea: landing page loads cleanly. Drag in `09-gitea-functional.png`.
- wordpress: live front-end serving the default "Hello world!" post. Drag in `14-wordpress-functional.png`.
- drawio: canvas loaded, empty diagram ready. Drag in `10-drawio-functional.png`.
- stirlingpdf: tool homepage with all tool tiles visible. Drag in `12-stirlingpdf-functional.png`.
- mysql: no web UI, verified via CLI. `docker exec -it lsavage-mysql mysql -u root -p -e "SHOW DATABASES;"` returns `information_schema`, `mysql`, `performance_schema`, `sys`, and `wordpress`, confirming the database WordPress connects to actually exists. Drag in `17-mysql-functional.png`.

**Blocked, documented (2 of 8):** Both `vaultwarden` and `privatebin` use the browser's Web Crypto API for client-side encryption, which browsers only expose over a secure context (HTTPS, or `localhost`). Loading them over plain `http://192.168.3.212:...` throws a crypto error and blocks login/paste creation. This is a real infrastructure gap, not a screenshot problem.
- `vaultwarden` reachable, blocked by HTTPS requirement. Drag in `11-vaultwarden-https-limitation.png`.
- `privatebin` reachable, blocked by HTTPS requirement. Drag in `13-privatebin-https-limitation.png`.
- Fix (optional, not yet done): put a reverse proxy (Caddy/nginx) with a self-signed cert in front of both, or screenshot them from `localhost` on the hypervisor itself instead of over the LAN IP.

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

## 12. RDP Screenshots (8 pts) - Status: Partial

Separate from VM Access above. Requires an actual RDP session (not VNC/console) to each Windows VM.

**Done (1 of 2):**
- Windows Server: live `mstsc` session to `192.168.50.215`, `whoami` confirming `win-7a8ntfqtr7h\administrator` inside the session. Drag in `21-winsrv-rdp-session.png`.

**Still TODO (1 of 2):**
- Windows 11: same steps as Windows Server.
  1. In the Windows 11 console (already accessible via VNC), enable RDP:
     ```powershell
     (Get-WmiObject -Class "Win32_TerminalServiceSetting" -Namespace root\cimv2\terminalservices).SetAllowTsConnections(1,1)
     Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
     ```
  2. From your own machine, `mstsc` to `192.168.50.254` (its IP from `ipconfig`).
  3. Screenshot the connected session. Drag it in here when captured.

Notes on troubleshooting that applied to both VMs:
- The registry path `HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server` didn't exist on this image when attempted directly, so `Set-ItemProperty` failed. The `Win32_TerminalServiceSetting` WMI method worked instead and doesn't depend on that key already existing.
- Enabling RDP via registry/WMI doesn't always take effect immediately. A `Restart-Service TermService -Force` (or a full reboot) was needed before `Test-NetConnection -ComputerName localhost -Port 3389` returned `TcpTestSucceeded: True`.

---

## 13. NextTerm + RDP/SSH (5 pts) - Status: TODO

NextTerm container not yet deployed.

Steps:
1. Add a NextTerm container to `main.tf` (or deploy manually) on the Ubuntu VM. Check the course wiki/lesson doc for the recommended NextTerm image.
2. Once up, open its web UI and screenshot it.
3. From NextTerm, open SSH sessions to both Windows VMs (if SSH server is enabled there) and screenshot the active connections.
4. From NextTerm's UI, open an RDP session to Windows 11 and screenshot it.
5. Drag all screenshots in under this section.

---

## 14. Git Repository (4 pts) - Status: Complete

Repo contains `enterprise-build/main.tf`, `cloud-init-server.yaml`, `README.md`, `.gitignore`. `.gitignore` excludes `.terraform/`, `*.tfstate*`, `*.tfvars`. `terraform.tfvars` is not committed (contains host-specific paths/secrets). A redacted example lives in the README instead.

Screenshot: `git add` / `git commit` / `git status` showing a clean working tree. Drag in `08-git-commit-status.png`.

---

## 15. Add/Remove Demo (3 pts) - Status: TODO

Steps:
1. Comment out one `services` entry (e.g. `excalidraw`) or one `vms` entry in `terraform.tfvars`.
2. Run `terraform plan`. Screenshot it showing only that one resource will be destroyed.
3. Run `terraform apply` (not `destroy`). Screenshot the apply output.
4. Confirm via `docker ps` / `virsh list --all` that only that resource is gone and everything else is still running. Screenshot that too.
5. Uncomment the entry and `terraform apply` again to restore it.
6. Drag the plan/apply/confirmation screenshots in under this section.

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
