# SYS-350 Enterprise Build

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

Screenshot: `docker network ls` output. 

<img width="818" height="114" alt="01-docker-network-ls" src="https://github.com/user-attachments/assets/b28748fc-2a0d-4943-8384-14ac34c29f68" />


---

## 3. Docker Containers (10 pts) - Status: Complete

All 9 containers deployed and running across the 3 networks (gitea, mysql, wordpress, drawio, vaultwarden, stirlingpdf, privatebin, excalidraw, homepage).

Screenshot: `docker ps` output showing all 9 containers up.

<img width="949" height="803" alt="02-docker-ps" src="https://github.com/user-attachments/assets/6a7de3b6-b52f-4696-89ce-05572543da74" />

---

## 4. Container Functionality Screenshots (12 pts) - Status: Complete

Browser-driven and CLI proof that each service is not just running, but actually functional.

**All 8 of 8 confirmed working:**
- gitea: landing page loads cleanly. Drag in `09-gitea-functional.png`.

<img width="443" height="678" alt="09-gitea-functional" src="https://github.com/user-attachments/assets/e0535219-32a7-4373-b4f3-5211278576d8" />

- wordpress: live front-end serving the default "Hello world!" post. Drag in `14-wordpress-functional.png`.

<img width="443" height="678" alt="14-wordpress-functional" src="https://github.com/user-attachments/assets/18aecfd0-8c11-49dd-92da-aaf51e354df4" />

- drawio: canvas loaded, empty diagram ready. Drag in `10-drawio-functional.png`.

<img width="443" height="678" alt="10-drawio-functional" src="https://github.com/user-attachments/assets/e3e69426-5cd0-4e77-acbf-1291e8b80d6c" />

- stirlingpdf: tool homepage with all tool tiles visible. Drag in `12-stirlingpdf-functional.png`.

<img width="443" height="678" alt="12-stirlingpdf-functional" src="https://github.com/user-attachments/assets/2e762064-4442-4e6a-9f79-839ca004df3f" />

- mysql: no web UI, verified via CLI. `docker exec -it lsavage-mysql mysql -u root -p -e "SHOW DATABASES;"` returns `information_schema`, `mysql`, `performance_schema`, `sys`, and `wordpress`, confirming the database WordPress connects to actually exists. 

<img width="845" height="238" alt="17-mysql-functional" src="https://github.com/user-attachments/assets/53df25e0-0d35-4f67-975d-ae4a8bc24566" />

- privatebin: created and submitted a real paste (AES-256 client-side encryption via the browser's Web Crypto API) through an SSH tunnel to `http://localhost:3004`. Web Crypto only requires a secure context, and `localhost` satisfies that over plain HTTP, so no TLS was needed here. Drag in `32-privatebin-functional.png`.

<img width="752" height="973" alt="32-privatebin-functional" src="https://github.com/user-attachments/assets/96596bfa-6ff3-4429-88d0-cfc03a6fb6a0" />

- vaultwarden: created an account and logged into a working vault. This app hard-checks `location.protocol === "https:"` in its own code (stricter than the Web Crypto secure-context rule), so the `localhost` trick alone wasn't enough. Fixed by running a throwaway Caddy container as a TLS front end with an internally-issued self-signed cert (`tls internal` in a Caddyfile, bound to hostname `localhost`, reverse-proxying to `lsavage-vaultwarden:80`), tunneled alongside the other ports and accessed at `https://localhost:3444`. Drag in `33-vaultwarden-functional.png`.

<img width="1473" height="906" alt="33-vaultwarden-functional" src="https://github.com/user-attachments/assets/96d619a4-437b-48e7-918a-b802ce59ddf6" />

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

<img width="1064" height="75" alt="18-network-isolation" src="https://github.com/user-attachments/assets/2fc56899-952e-4c33-ab40-e1e49bfac9db" />

---

## 6. Docker Terraform (10 pts)

Graded directly from `main.tf`'s Docker resources (networks, containers, env vars, volumes). No screenshot required. File is committed to the repo; see Git Repository section below.

---

## 7. Self-Hosted Apps (4 pts) - Status: Complete

Two self-hosted picks from selfh.st/apps: excalidraw and homepage.

- excalidraw: canvas and toolbar loaded. Drag in `15-excalidraw-functional.png`.

<img width="443" height="678" alt="15-excalidraw-functional" src="https://github.com/user-attachments/assets/5d3d3150-60e7-4426-afeb-6e7f3935619b" />

- homepage: dashboard rendering widgets, groups, and bookmarks. Drag in `16-homepage-functional.png`.

<img width="1615" height="763" alt="16-homepage-functional" src="https://github.com/user-attachments/assets/613ab82a-7340-4177-bb8e-53cc58fa33d5" />

Notes on the fix applied to get `homepage` working:
- Hit "Host validation failed" initially. Newer `gethomepage/homepage` builds require an explicit `HOMEPAGE_ALLOWED_HOSTS` env var listing every hostname/IP:port it's served from. Added `HOMEPAGE_ALLOWED_HOSTS = "192.168.3.212:3009"` to the `homepage` service's `env` block in `terraform.tfvars`.
- That surfaced a second issue: the generic `docker_container.service` resource in `main.tf` had no `volumes` support at all, so `homepage` couldn't create its `/app/config` directory and crashed with `ENOENT` on `/app/config/settings.yaml`. Added a `dynamic "volumes"` block to the resource (driven by an optional `volumes` key on each service) and gave `homepage` an anonymous Docker-managed volume at `/app/config`.
- Also had to force a `terraform apply -replace=` the first time, since Terraform didn't treat the initial `env`-only change as forcing container recreation on its own.

---

## 8. KVM VMs (10 pts) - Status: Complete

All 3 VMs (`lsavage-win-srv`, `lsavage-win11`, `lsavage-ubuntu-srv`) running on the shared hypervisor.

Screenshots: `virsh list --all` showing all 3 running. Drag in `03-virsh-list-all-a.png` and `04-virsh-list-all-b.png`.

<img width="887" height="506" alt="03-virsh-list-all-a" src="https://github.com/user-attachments/assets/0e805695-5889-471e-b3bc-575d62084eef" />

<img width="676" height="656" alt="04-virsh-list-all-b" src="https://github.com/user-attachments/assets/b243acae-917c-4689-9e4e-77dfe3708ed5" />

Notes on fixes applied to get here:
- `lsavage-win-srv`'s golden image is Legacy BIOS/MBR-partitioned, not UEFI/GPT. Added a `bios_vms` variable so `main.tf` boots it without OVMF/UEFI.
- Both Windows VMs needed `cpu = { mode = "host-passthrough" }`. The default QEMU CPU model lacks SSE4.2/POPCNT, which Windows 11 24H2 and Server 2025 require to boot at all.
- `cloud-init-server.yaml` was missing its required literal `#cloud-config` first line. cloud-init was silently discarding the entire user-data file (no user, password, or packages applied). Fixed and redeployed.

---

## 9. KVM Network (4 pts) - Status: Complete

All 3 VMs share `lsavage-corp-lan` (`192.168.50.0/24`, NAT, DHCP `.100`-`.254`) and can reach each other.

Screenshots: `virsh net-list` / `net-dumpxml` / `domifaddr` showing 192.168.50.x addresses. Drag in `05-kvm-network-a.png`, `06-kvm-network-b.png`, `07-kvm-network-c.png`.

<img width="1116" height="148" alt="06-kvm-network-b" src="https://github.com/user-attachments/assets/1823bf35-e17a-4cbb-9f20-74ea7a441fb7" />

<img width="764" height="349" alt="07-kvm-network-c" src="https://github.com/user-attachments/assets/f0e9ef43-5e25-4db3-a77a-5b7ae2d0e70a" />

<img width="758" height="316" alt="05-kvm-network-a" src="https://github.com/user-attachments/assets/d748faf4-f0b7-4ba9-98a3-98307d89207f" />

---

## 10. KVM Terraform (10 pts)

Graded directly from `main.tf`'s libvirt resources (domains, networks, cloud-init, disks). No screenshot required. File is committed to the repo; see Git Repository section below.

---

## 11. VM Access Screenshots (12 pts) - Status: Complete

One screenshot per VM showing a successful logged-in session.

- Ubuntu: SSH session as `lsavage@lsavage-ubuntu-srv`, confirming the `#cloud-config` fix works end to end. Drag in `19-ubuntu-ssh-access.png`.

<img width="819" height="638" alt="19-ubuntu-ssh-access" src="https://github.com/user-attachments/assets/ec73aa07-7130-474f-b30d-105f1662fbe2" />

- Windows Server: VNC console session (TigerVNC, tunneled over SSH from `virsh vncdisplay`), logged in as `win-7a8ntfqtr7h\administrator`, pinging the gateway and the Ubuntu VM successfully. Drag in `20-winsrv-console-access.png`.

<img width="1027" height="786" alt="20-winsrv-console-access" src="https://github.com/user-attachments/assets/62b319de-d77a-479a-87a5-c00d39f5539d" />

- Windows 11: same VNC console approach, logged in, pinging both other VMs successfully. Drag in `22-win11-console-access.png`.

<img width="799" height="631" alt="22-win11-console-access" src="https://github.com/user-attachments/assets/5383143e-5db0-4bc5-b63e-fa4a2c9327f7" />

Note: connecting `virt-viewer` directly inside an SSH terminal session fails with a "cannot open display" error, since it's a GUI app with no X11 display to render on. Worked around this by using libvirt's built-in VNC graphics device (already configured in `main.tf`), tunneling the VNC port over SSH, and connecting with a local VNC client (TigerVNC Viewer) instead.

---

## 12. RDP Screenshots (8 pts) - Status: Complete

Separate from VM Access above. Requires an actual RDP session (not VNC/console) to each Windows VM.

- Windows Server: live `mstsc` session to `192.168.50.215`, `whoami` confirming `win-7a8ntfqtr7h\administrator` inside the session. Drag in `21-winsrv-rdp-session.png`.

<img width="804" height="571" alt="21-winsrv-rdp-session" src="https://github.com/user-attachments/assets/fbf414af-c6a7-410c-b974-51332e53285e" />

- Windows 11: live RDP session via Nexterm's built-in RDP client, desktop visible with Settings open and PowerShell confirming `whoami` as `desktop-8qm7o7h\champuser`. Drag in `27-nexterm-rdp-win11.png`.

<img width="1144" height="524" alt="27-nexterm-rdp-win11" src="https://github.com/user-attachments/assets/ec3ac713-50dc-44cf-8a3a-ab6f6d2ca6fc" />

Notes on troubleshooting:
- Enabling RDP via registry/WMI doesn't always take effect immediately. A `Restart-Service TermService -Force` (or a full reboot) was needed before `Test-NetConnection -ComputerName localhost -Port 3389` returned `TcpTestSucceeded: True`.
- Windows 11 specifically refused direct `mstsc` connections with `STATUS_LOGON_FAILURE (0xC000006D)` even after confirming: RDP enabled via WMI, firewall rules enabled for all profiles, the account present in Remote Desktop Users, and Network Level Authentication disabled via `Win32_TSGeneralSetting.SetUserAuthenticationRequired(0)` followed by a reboot. The same credentials worked immediately over SSH (direct and through Nexterm) and over RDP through Nexterm's own browser-based client, confirming the account and RDP service were both fine — the failure was isolated to `mstsc`'s specific negotiation with this VM, not the credentials or the server. Nexterm's RDP client was used as the working alternative for the required screenshot.

---

## 13. NextTerm + RDP/SSH (5 pts) - Status: Complete

Nexterm (self-hosted SSH/RDP/VNC bastion, `nexterm/aio:latest`) deployed as a Docker container on the `devops` network, port 6989 mapped to 3010 externally.

- Nexterm web UI, logged in as admin, with winsrv/win11 connections listed. Drag in `23-nexterm-ui.png`.

<img width="782" height="984" alt="23-nexterm-ui" src="https://github.com/user-attachments/assets/a528f78f-3675-4722-a3f3-d04421cdbe45" />

- SSH session to Windows Server through Nexterm, `whoami` confirming the session is live. Drag in `25-nexterm-ssh-winsrv.png`.

<img width="781" height="640" alt="25-nexterm-ssh-winsrv" src="https://github.com/user-attachments/assets/31eeeb3e-b636-4d64-b267-62156be4af81" />

- SSH session to Windows 11 through Nexterm, `whoami` confirming `desktop-8qm7o7h\champuser`. Drag in `26-nexterm-ssh-win11.png`.

<img width="1301" height="569" alt="26-nexterm-ssh-win11" src="https://github.com/user-attachments/assets/224eb79d-aa0a-4bea-a501-5ddeaacb9169" />

- RDP session to Windows 11 through Nexterm (also used as the Section 12 RDP proof for Windows 11, see above). Drag in `27-nexterm-rdp-win11.png`.

<img width="1144" height="524" alt="27-nexterm-rdp-win11" src="https://github.com/user-attachments/assets/5dc3522d-3d8e-4520-9180-ac30a757bd0b" />

Setup notes:
- OpenSSH Server was enabled on both Windows VMs (`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`, `Start-Service sshd`, firewall rule for port 22) so Nexterm could reach them over SSH.
- `ENCRYPTION_KEY` env var generated with `openssl rand -base64 32` and set in `terraform.tfvars` for the Nexterm service.

---

## 14. Git Repository (4 pts) - Status: Complete

Repo contains `enterprise-build/main.tf`, `cloud-init-server.yaml`, `README.md`, `.gitignore`. `.gitignore` excludes `.terraform/`, `*.tfstate*`, `*.tfvars`. `terraform.tfvars` is not committed (contains host-specific paths/secrets). A redacted example lives in the README instead.

Screenshot: `git add` / `git commit` / `git status` showing a clean working tree. Drag in `08-git-commit-status.png`.

<img width="1108" height="387" alt="08-git-commit-status" src="https://github.com/user-attachments/assets/e6b37fee-252d-4a37-903e-906e3ceee0c3" />

---

## 15. Add/Remove Demo (3 pts) - Status: Complete

Removed and restored the `excalidraw` service as a live demo of Terraform-managed add/remove.

1. Commented out the `excalidraw` entry in `terraform.tfvars`.
2. `terraform plan` showed `Plan: 0 to add, 0 to change, 1 to destroy`, with only `docker_container.service["excalidraw"]` in the diff. Drag in `28-addremove-plan.png`.

<img width="1097" height="406" alt="28-addremove-plan" src="https://github.com/user-attachments/assets/63c4c3a6-0d59-4003-9346-fbfd97887c21" />

3. `terraform apply` destroyed only that container: `Apply complete! Resources: 0 added, 0 changed, 1 destroyed.` Drag in `29-addremove-apply-destroy.png`.

<img width="1100" height="152" alt="29-addremove-apply-destroy" src="https://github.com/user-attachments/assets/70807c6c-cec7-475b-9626-fd5fab83b90d" />

4. `docker ps` confirmed `lsavage-excalidraw` was gone while all other 9 `lsavage-*` containers stayed up and healthy. Drag in `30-addremove-docker-ps-after.png`.

<img width="1108" height="588" alt="30-addremove-docker-ps-after" src="https://github.com/user-attachments/assets/2c8bdd95-ec27-439c-a389-e061a851691c" />

5. Uncommented the entry and ran `terraform apply` again: `Plan: 1 to add, 0 to change, 0 to destroy`, then applied successfully.
6. `docker ps` confirmed `lsavage-excalidraw` back up and healthy, alongside everything else. Drag in `31-addremove-docker-ps-restored.png`.

<img width="1105" height="618" alt="31-addremove-docker-ps-restored" src="https://github.com/user-attachments/assets/0df58555-a69e-438a-ae79-db0d3f14350c" />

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
