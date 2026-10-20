# SYS-350 Enterprise Build — Student A (lsavage)

Terraform-managed infrastructure on a shared KVM/Docker hypervisor: 3 isolated Docker networks running 9 containerized services, plus 3 KVM virtual machines (Windows Server, Windows 11, Ubuntu Server) on an isolated NAT network, all driven from a single `main.tf` + `terraform.tfvars`.

This page follows the build chronologically and is organized to match the grading rubric. Sections marked **✅ Complete** have proof attached below. Sections marked **🟡 Partial** have some proof attached with specific remaining items called out. Sections marked **🔲 TODO** list the exact steps left to finish and screenshot.

---

## 1. Project Setup & Variables

Terraform project scaffolded with `kreuzwerker/docker`, `dmacvicar/libvirt` (~> 0.9), and `hashicorp/tls` providers. Core variables defined: `student_name`, `networks`, `corp_octet`, `services` map, `vms` map, plus host-specific overrides (`win_server_image_path`, `hashed_passwd`, `bios_vms`).

---

## 2. Docker Networks — ✅ Complete (4 pts)

Three isolated bridge networks created, one per segment:

| Network | Services |
| --- | --- |
| `lsavage-devops-net` | gitea, drawio, excalidraw |
| `lsavage-internal-net` | vaultwarden, stirlingpdf, privatebin |
| `lsavage-web-net` | mysql, wordpress, homepage |

**Screenshot:** `docker network ls` output — drag in `01-docker-network-ls.png`

---

## 3. Docker Containers — ✅ Complete (10 pts)

All 9 containers deployed and running across the 3 networks (gitea, mysql, wordpress, drawio, vaultwarden, stirlingpdf, privatebin, excalidraw, homepage).

**Screenshot:** `docker ps` output showing all 9 containers up — drag in `02-docker-ps.png`

---

## 4. Container Functionality Screenshots — 🟡 Partial (12 pts)

Browser-driven proof that each service is not just running, but actually functional.

**✅ Done (4 of 8):**
- **gitea** — landing page loads cleanly — drag in `09-gitea-functional.png`
- **wordpress** — live front-end serving the default "Hello world!" post (also proves the MySQL connection works) — drag in `14-wordpress-functional.png`
- **drawio** — canvas loaded, empty diagram ready — drag in `10-drawio-functional.png`
- **stirlingpdf** — tool homepage with all tool tiles visible — drag in `12-stirlingpdf-functional.png`

**⚠️ Blocked, documented (2 of 8):** Both `vaultwarden` and `privatebin` use the browser's Web Crypto API for client-side encryption, which browsers only expose over a secure context (HTTPS, or `localhost`). Loading them over plain `http://192.168.3.212:...` throws a crypto error and blocks login/paste creation — this is a real infrastructure gap, not a screenshot problem.
- `vaultwarden` reachable, blocked by HTTPS requirement — drag in `11-vaultwarden-https-limitation.png`
- `privatebin` reachable, blocked by HTTPS requirement — drag in `13-privatebin-https-limitation.png`
- **Fix (optional, not yet done):** put a reverse proxy (Caddy/nginx) with a self-signed cert in front of both, or screenshot them from `localhost` on the hypervisor itself instead of over the LAN IP.

**🔲 Still TODO (1 of 8):**
- **mysql** — no web UI. Steps:
  ```bash
  docker exec -it lsavage-mysql mysql -u root -p -e "SHOW DATABASES;"
  ```
  Screenshot the output showing the `wordpress` database. Drag it in here when captured.

---

## 5. Network Isolation — 🔲 TODO (4 pts)

Rubric wants proof that a container on one network segment **cannot** reach a container on another segment.

**Steps:**
1. Pick a container on `lsavage-devops-net` and a container's IP on `lsavage-web-net` (e.g. `docker inspect lsavage-wordpress` to get its internal IP).
2. Run:
   ```bash
   docker run --rm --network lsavage-devops-net curlimages/curl curl -m 3 http://<web-segment-ip>:<port>
   ```
3. Screenshot the command and its failure/timeout output (proves isolation).
4. Drag the screenshot in under this section.

---

## 6. Docker Terraform (10 pts)

Graded directly from `main.tf`'s Docker resources (networks, containers, env vars, volumes) — no screenshot required. File is committed to the repo; see Git Repository section below.

---

## 7. Self-Hosted Apps — ✅ Complete (4 pts)

Two self-hosted picks from selfh.st/apps: **excalidraw** and **homepage**.

- **excalidraw** — canvas and toolbar loaded — drag in `15-excalidraw-functional.png`
- **homepage** — dashboard rendering widgets, groups, and bookmarks — drag in `16-homepage-functional.png`

**Notes on the fix applied to get `homepage` working:**
- Hit `"Host validation failed"` initially — newer `gethomepage/homepage` builds require an explicit `HOMEPAGE_ALLOWED_HOSTS` env var listing every hostname/IP:port it's served from. Added `HOMEPAGE_ALLOWED_HOSTS = "192.168.3.212:3009"` to the `homepage` service's `env` block in `terraform.tfvars`.
- That surfaced a second issue: the generic `docker_container.service` resource in `main.tf` had no `volumes` support at all, so `homepage` couldn't create its `/app/config` directory and crashed with `ENOENT` on `/app/config/settings.yaml`. Added a `dynamic "volumes"` block to the resource (driven by an optional `volumes` key on each service) and gave `homepage` an anonymous Docker-managed volume at `/app/config`.
- Also had to force a `terraform apply -replace=` the first time, since Terraform didn't treat the initial `env`-only change as forcing container recreation on its own.

---

## 8. KVM VMs — ✅ Complete (10 pts)

All 3 VMs (`lsavage-win-srv`, `lsavage-win11`, `lsavage-ubuntu-srv`) running on the shared hypervisor.

**Screenshots:** `virsh list --all` showing all 3 running — drag in `03-virsh-list-all-a.png` and `04-virsh-list-all-b.png`

**Notes on fixes applied to get here:**
- `lsavage-win-srv`'s golden image is Legacy BIOS/MBR-partitioned, not UEFI/GPT — added a `bios_vms` variable so `main.tf` boots it without OVMF/UEFI.
- Both Windows VMs needed `cpu = { mode = "host-passthrough" }` — the default QEMU CPU model lacks SSE4.2/POPCNT, which Windows 11 24H2 and Server 2025 require to boot at all.
- `cloud-init-server.yaml` was missing its required literal `#cloud-config` first line — cloud-init was silently discarding the entire user-data file (no user, password, or packages applied). Fixed and redeployed.

---

## 9. KVM Network — ✅ Complete (4 pts)

All 3 VMs share `lsavage-corp-lan` (`192.168.50.0/24`, NAT, DHCP `.100`–`.254`) and can reach each other.

**Screenshots:** `virsh net-list` / `net-dumpxml` / `domifaddr` showing 192.168.50.x addresses — drag in `05-kvm-network-a.png`, `06-kvm-network-b.png`, `07-kvm-network-c.png`

---

## 10. KVM Terraform (10 pts)

Graded directly from `main.tf`'s libvirt resources (domains, networks, cloud-init, disks) — no screenshot required. File is committed to the repo; see Git Repository section below.

---

## 11. VM Access Screenshots — 🔲 TODO (12 pts)

Need one screenshot per VM showing a **successful logged-in session** — SSH/console for Ubuntu, console/virt-viewer/Remmina desktop for each Windows VM.

**Steps:**
1. **Ubuntu:** `ssh <student_name>@<ubuntu-ip>` (or `virsh console lsavage-ubuntu-srv`) and screenshot a logged-in shell prompt. (Note: the last Ubuntu login screenshot on hand shows a login *failure* — this needs to be redone after the `#cloud-config` fix, confirming the new credentials actually work.)
2. **Windows Server:** `virt-viewer lsavage-win-srv` or Remmina (VNC/SPICE) — screenshot the logged-in desktop.
3. **Windows 11:** same approach — screenshot the logged-in desktop.
4. Drag all three screenshots in under this section.

---

## 12. RDP Screenshots — 🔲 TODO (8 pts)

Separate from VM Access above — this specifically requires an **actual RDP session** (not VNC/console) to each Windows VM.

**Steps:**
1. Inside each Windows VM (via console first), enable RDP:
   ```powershell
   Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
   Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
   ```
2. From Ubuntu (or your own machine), connect via RDP client:
   ```bash
   xfreerdp /v:<windows-vm-ip> /u:<username> /p:<password>
   ```
   or use Remmina in **RDP** mode (not VNC), or `mstsc` if connecting from a Windows machine.
3. Screenshot each active RDP session (showing the Windows desktop, with the RDP client's titlebar/connection bar visible so it's clearly RDP and not console).
4. Drag both screenshots in under this section.

---

## 13. NextTerm + RDP/SSH — 🔲 TODO (5 pts)

NextTerm container not yet deployed.

**Steps:**
1. Add a NextTerm container to `main.tf` (or deploy manually) on the Ubuntu VM — check the course wiki/lesson doc for the recommended NextTerm image.
2. Once up, open its web UI and screenshot it.
3. From NextTerm, open SSH sessions to both Windows VMs (if SSH server is enabled there) and screenshot the active connections.
4. From NextTerm's UI, open an RDP session to Windows 11 and screenshot it.
5. Drag all screenshots in under this section.

---

## 14. Git Repository — ✅ Complete (4 pts)

Repo contains `enterprise-build/main.tf`, `cloud-init-server.yaml`, `README.md`, `.gitignore`. `.gitignore` excludes `.terraform/`, `*.tfstate*`, `*.tfvars`. `terraform.tfvars` is **not** committed (contains host-specific paths/secrets) — a redacted example lives in the README instead.

**Screenshot:** `git add` / `git commit` / `git status` showing a clean working tree — drag in `08-git-commit-status.png`

---

## 15. Add/Remove Demo — 🔲 TODO (3 pts)

**Steps:**
1. Comment out one `services` entry (e.g. `excalidraw`) or one `vms` entry in `terraform.tfvars`.
2. Run `terraform plan` — screenshot it showing only that one resource will be destroyed.
3. Run `terraform apply` (not `destroy`) — screenshot the apply output.
4. Confirm via `docker ps` / `virsh list --all` that only that resource is gone and everything else is still running — screenshot that too.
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
