# SYS-350 Enterprise Build: Docker + KVM with Terraform (Parts I & II)
 
> `student_name` is `lsavage`, hypervisor host is `192.168.3.212`, Student A (port range 3000-3012, `corp_octet` 50).
> Every line starting with `📸 SCREENSHOT` is a placeholder. Paste your image there and delete the placeholder line.
 
## Environment Overview
 
| Item | Value |
|------|-------|
| Hypervisor host | `192.168.3.212` |
| student_name | `lsavage` |
| Docker provider | kreuzwerker/docker ~> 3.0 |
| Libvirt provider | dmacvicar/libvirt ~> 0.9 |
| Other providers | hashicorp/tls ~> 4.0, hashicorp/time ~> 0.9 |
| KVM NAT network | `lsavage-corp-lan` (192.168.50.0/24) |
| Docker port range | 3000-3012 |
 
Project layout:
 
```text
enterprise-build/
├── main.tf
├── terraform.tfvars          # not committed
├── cloud-init-server.yaml
├── docker-compose.yml.tftpl
├── .gitignore
└── README.md
```
 
> 📸 SCREENSHOT: `ls -la ~/enterprise-build` showing all project files
 
---
 
# Part I: Docker Services and KVM VMs
 
## 1. Project Setup and Providers
 
Create the project, add the `terraform` block, both provider blocks, and the `student_name` variable with regex validation, then initialize.
 
```bash
mkdir -p ~/enterprise-build
cd ~/enterprise-build
touch main.tf terraform.tfvars
terraform init
terraform validate
```
 
> 📸 SCREENSHOT: `terraform init` output showing docker, libvirt, tls (and time) providers installed
> 📸 SCREENSHOT: `terraform validate` showing "Success! The configuration is valid."
 
## 2. Docker Networks
 
Three bridge networks are created from the `networks` list with `for_each`, each named `lsavage-<segment>-net`.
 
```hcl
resource "docker_network" "segment" {
  for_each = toset(var.networks)
  name     = "${var.student_name}-${each.value}-net"
  driver   = "bridge"
}
```
 
```bash
terraform plan
terraform apply
docker network ls --filter name=lsavage
```
 
> 📸 SCREENSHOT: `terraform plan` showing the three networks to be created
> 📸 SCREENSHOT: `docker network ls --filter name=lsavage` showing lsavage-devops-net, lsavage-internal-net, lsavage-web-net
 
## 3. Docker Containers
 
One `docker_container.service` resource uses `for_each` over the `services` map. All container names are prefixed with `lsavage-`.
 
```hcl
resource "docker_container" "service" {
  for_each = var.services
 
  name  = "${var.student_name}-${each.key}"
  image = each.value.image
 
  networks_advanced {
    name = "${var.student_name}-${each.value.network}-net"
  }
 
  dynamic "ports" {
    for_each = each.value.ports
    content {
      internal = ports.value.internal
      external = ports.value.external
    }
  }
 
  env     = [for k, v in each.value.env : "${k}=${v}"]
  restart = "unless-stopped"
}
```
 
### Services in terraform.tfvars (redacted)
 
| Service | Image | Segment | Internal | External |
|---------|-------|---------|----------|----------|
| Gitea | gitea/gitea:latest | devops | 3000 | 3000 |
| Draw.io | jgraph/drawio:latest | devops | 8080 | 3001 |
| Vaultwarden | vaultwarden/server:latest | internal | 80 | 3002 |
| StirlingPDF | frooodle/s-pdf:latest | internal | 8080 | 3003 |
| PrivateBin | privatebin/nginx-fpm-alpine:latest | internal | 8080 | 3004 |
| MySQL | mysql:8.0 | web | 3306 | 3006 |
| WordPress | wordpress:latest | web | 80 | 3007 |
| IT-Tools | corentinth/it-tools:latest | internal | 80 | 3008 |
| Memos | neosmart/memos:stable | internal | 5230 | 3009 |
 
```bash
terraform apply
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
terraform state list
```
 
> 📸 SCREENSHOT: `terraform apply` complete message with resource count
> 📸 SCREENSHOT: `docker ps` showing every container Up, with student-prefixed names and ports in the assigned range
> 📸 SCREENSHOT: `terraform state list` showing networks and containers
 
## 4. Container Functionality
 
Each service was opened in a browser at `http://192.168.3.212:<PORT>` to prove the application responds, not just that the container is up.
 
### Gitea (port 3000)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3000` showing the Gitea setup wizard or login page (host IP:port visible in address bar)
 
### Draw.io (port 3001)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3001` showing the Draw.io editor
 
### Vaultwarden (port 3002)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3002` showing the Vaultwarden login page
 
### StirlingPDF (port 3003)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3003` showing the StirlingPDF tools page
 
### PrivateBin (port 3004)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3004` showing the PrivateBin paste page
 
### WordPress (port 3007)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3007` showing the WordPress setup wizard (not a database error)
 
### MySQL (port 3006, no web UI)
MySQL has no browser interface, so functionality is shown by querying the database inside the container.
 
```bash
docker exec -it lsavage-mysql mysql -uwpuser -pwppass -e "SHOW DATABASES;"
```
 
> 📸 SCREENSHOT: MySQL query output listing the `wordpress` database
 
### IT-Tools (port 3008)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3008` showing the IT-Tools utility grid
 
### Memos (port 3009)
> 📸 SCREENSHOT: Browser at `http://192.168.3.212:3009` showing the Memos app loaded
 
## 5. Network Isolation
 
Containers on `lsavage-devops-net` must not be able to reach containers on `lsavage-web-net`. Segmentation was tested with a throwaway container on the devops network trying to reach the MySQL container on the web network.
 
```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' lsavage-mysql
docker run --rm --network lsavage-devops-net curlimages/curl \
  curl -m 3 http://<mysql-ip>:3306 || echo "Blocked (expected)"
```
 
A second test from the Gitea container (devops) to a web-segment container:
 
```bash
docker exec -it lsavage-gitea sh -c "wget -T 3 -qO- http://lsavage-wordpress || echo Blocked"
```
 
> 📸 SCREENSHOT: MySQL container IP lookup and the blocked curl from the devops network (timeout or refused)
> 📸 SCREENSHOT: Blocked connection from `lsavage-gitea` to a web-segment container
> 📸 SCREENSHOT (optional, positive control): Same-network test succeeding, e.g. WordPress reaching `lsavage-mysql`
 
## 6. Docker Terraform Review
 
The Docker side of `main.tf` uses the `kreuzwerker/docker` provider, `for_each` over the `networks` list and `services` map, and a `student_name` variable with regex validation.
 
> 📸 SCREENSHOT: `main.tf` required_providers block showing `kreuzwerker/docker`
> 📸 SCREENSHOT: `main.tf` `docker_network` and `docker_container` resources using `for_each`
> 📸 SCREENSHOT: `student_name` variable with the regex validation block
> 📸 SCREENSHOT (optional): Validation failing with a bad value, e.g. `terraform plan -var student_name=Bad1`
 
## 7. Self-Hosted Apps
 
Two additional apps were chosen from [selfh.st/apps](https://selfh.st/apps/).
 
| App | Image (Docker Hub) | Segment | Port | Why I chose it |
|-----|--------------------|---------|------|----------------|
| IT-Tools | corentinth/it-tools:latest | internal | 3008 | Single-container utility collection (JSON formatter, hash generator, etc.) with no env vars or database, so it comes up immediately |
| Memos | neosmart/memos:stable | internal | 3009 | Simple self-hosted note-taking app, no setup wizard or external dependencies needed before it's usable |
 
Both were added as entries in the `services` map only. No new HCL was needed.
 
> 📸 SCREENSHOT: selfh.st/apps page (or listing) showing the chosen apps
> 📸 SCREENSHOT: tfvars entries for the two apps (secrets redacted)
 
## 8. KVM Virtual Machines
 
Three VMs are defined in the `vms` map and share one NAT network. OS profiles in `locals` supply hardware defaults, and the Ubuntu entry overrides to 2 GB / 1 vCPU.
 
| VM | OS | vCPU | RAM | Firmware |
|----|----|------|-----|----------|
| `lsavage-win-srv` | Windows Server 2022 (vanilla) | 2 | 2 GB | UEFI |
| `lsavage-win11` | Windows 11 (vanilla) | 4 | 4 GB | UEFI |
| `lsavage-ubuntu-srv` | Ubuntu Server | 1 | 2 GB | BIOS |
 
```bash
df -h /var/lib/libvirt/images/
terraform validate
terraform plan
terraform apply
virsh list --all
virsh dominfo lsavage-win-srv
virsh dominfo lsavage-win11
virsh dominfo lsavage-ubuntu-srv
```
 
> 📸 SCREENSHOT: `df -h /var/lib/libvirt/images/` showing enough free space
> 📸 SCREENSHOT: `terraform plan` showing network, cloud-init disk, volumes, and three domains
> 📸 SCREENSHOT: `terraform apply` complete message
> 📸 SCREENSHOT: `virsh list --all` showing all 3 VMs running with the student prefix
> 📸 SCREENSHOT: `virsh dominfo` for each VM showing vCPU and memory
 
## 9. KVM Network
 
All three VMs sit on the `lsavage-corp-lan` NAT network (192.168.50.0/24) with DHCP.
 
```bash
virsh net-list --all
virsh net-dumpxml lsavage-corp-lan
virsh domifaddr lsavage-win-srv
virsh domifaddr lsavage-win11
virsh domifaddr lsavage-ubuntu-srv
```
 
Ping test between all VMs (run from each VM to the other two):
 
```bash
ping -c 4 <other-vm-ip>
```
 
| From | To | Result |
|------|----|--------|
| lsavage-ubuntu-srv | lsavage-win-srv | `<reply / loss>` |
| lsavage-ubuntu-srv | lsavage-win11 | `<reply / loss>` |
| lsavage-win-srv | lsavage-win11 | `<reply / loss>` |
 
> 📸 SCREENSHOT: `virsh net-list --all` showing `lsavage-corp-lan` active
> 📸 SCREENSHOT: `virsh domifaddr` for all three VMs showing IPs in the same /24
> 📸 SCREENSHOT: Ping from Ubuntu to both Windows VMs
> 📸 SCREENSHOT: Ping from a Windows VM to the other VMs (PowerShell / cmd)
 
## 10. KVM Terraform Review
 
The KVM side of `main.tf` uses `dmacvicar/libvirt` with `os_defaults` locals for all three profiles, a `terraform_data` resource that copies the Windows golden images with `sudo cp` (no qemu-img overlays), a `libvirt_domain` for each VM, and student-prefixed names throughout.
 
> 📸 SCREENSHOT: `main.tf` `required_providers` showing `dmacvicar/libvirt`
> 📸 SCREENSHOT: `locals` block with `os_defaults` for win-server, win11, and ubuntu-server
> 📸 SCREENSHOT: `terraform_data.windows_disk` resource showing `cp` (create) and `rm` (destroy) provisioners
> 📸 SCREENSHOT: `libvirt_domain` resources (windows and ubuntu)
> 📸 SCREENSHOT: `libvirt_network.corp` resource
 
## 11. VM Access
 
Interactive access to each VM, each showing a logged-in desktop or shell prompt.
 
### Ubuntu Server (SSH)
 
```bash
ssh lsavage@<ubuntu-ip>
# or with the Terraform-generated key
terraform output -raw deploy_private_key_pem > deploy_key
chmod 600 deploy_key
ssh -i deploy_key lsavage@<ubuntu-ip>
```
 
> 📸 SCREENSHOT: SSH session on Ubuntu showing shell prompt, hostname, and `ip a`
> 📸 SCREENSHOT: `cloud-init status` showing `status: done`
 
### Windows Server (console / RDP)
> 📸 SCREENSHOT: Windows Server logged-in desktop (virt-viewer, Cockpit console, or RDP) showing the IP address
 
### Windows 11 (console / RDP)
> 📸 SCREENSHOT: Windows 11 logged-in desktop (virt-viewer, Cockpit console, or RDP) showing the IP address
 
## 12. RDP Access
 
Separate RDP sessions to each Windows VM, showing an active remote desktop (not a connection dialog).
 
> 📸 SCREENSHOT: Active RDP session to Windows Server showing the desktop
> 📸 SCREENSHOT: Active RDP session to Windows 11 showing the desktop
 
---
 
# Part II: Docker Inside VMs and NextTerm
 
## 13. Cloud-Init Installs Docker
 
`cloud-init-server.yaml` was extended so the Ubuntu guest arrives with Docker installed: `docker.io`, `docker-compose-v2`, the student user in the `docker` group, `systemctl enable --now docker`, and the Terraform-generated SSH public key in `authorized_keys`.
 
```bash
terraform init -upgrade
terraform validate
```
 
> 📸 SCREENSHOT: `cloud-init-server.yaml` showing the Docker packages, `usermod -aG docker`, and `ssh_authorized_keys`
> 📸 SCREENSHOT: `terraform init` showing the `hashicorp/time` provider installed
> 📸 SCREENSHOT: `terraform validate` success
 
## 14. docker_apps in terraform.tfvars
 
Containers inside the Ubuntu VM are defined in `docker_apps`. The key must match the VM key in `vms`.
 
```hcl
docker_apps = {
  "lsavage-ubuntu-srv" = [
    {
      name  = "nexterm"
      image = "nexterm/aio:latest"
      ports = [{ internal = 3000, external = 3000 }]
    }
  ]
}
```
 
```bash
terraform plan
terraform apply
terraform output docker_apps
```
 
> 📸 SCREENSHOT: tfvars `docker_apps` block
> 📸 SCREENSHOT: `terraform apply` showing start_vm, get_ip, wait_cloudinit, docker_deploy completing
> 📸 SCREENSHOT: `terraform output docker_apps` showing VM IP, app list, and Compose path
 
## 15. Verify Docker on the Guest
 
```bash
ssh -i deploy_key lsavage@<ubuntu-ip>
docker ps
cat ~/docker-compose.yml
curl http://localhost:3000
```
 
> 📸 SCREENSHOT: `docker ps` on the Ubuntu guest showing the NextTerm container Up
> 📸 SCREENSHOT: `cat ~/docker-compose.yml` showing the rendered Compose file matches `docker_apps`
> 📸 SCREENSHOT: `curl http://localhost:3000` returning NextTerm HTML
 
## 16. NextTerm: SSH and RDP Sessions
 
NextTerm runs inside the Ubuntu VM on port 3000 and is reached from the corp LAN at `http://<UBUNTU_IP>:3000`.
 
> 📸 SCREENSHOT: NextTerm UI loaded in a browser at `http://<UBUNTU_IP>:3000`
> 📸 SCREENSHOT: NextTerm connection list showing SSH entries for the Windows VMs and the RDP entry for Windows 11
> 📸 SCREENSHOT: Active NextTerm SSH session to a Windows VM (shell prompt visible)
> 📸 SCREENSHOT: Active NextTerm RDP session to Windows 11 (logged-in desktop, not a connection dialog)
 
---
 
# Add / Remove Demo
 
A service was commented out in `terraform.tfvars` and `terraform apply` was run (not `terraform destroy`). Only that resource was removed and all others kept running.
 
```hcl
services = {
  gitea = { ... }
  # drawio = {
  #   image   = "jgraph/drawio:latest"
  #   network = "devops"
  #   ports   = [{ internal = 8080, external = 3001 }]
  # }
  ...
}
```
 
```bash
docker ps                # before
terraform plan
terraform apply
docker ps                # after: only drawio is gone
```
 
Then the entry was restored and applied again to bring it back.
 
> 📸 SCREENSHOT: tfvars with the service commented out
> 📸 SCREENSHOT: `terraform plan` showing `Plan: 0 to add, 0 to change, 1 to destroy` for only that resource
> 📸 SCREENSHOT: `docker ps` after apply showing the other services still running
> 📸 SCREENSHOT: `terraform apply` after uncommenting, showing the service is recreated
 
---
 
# Git Repository
 
The repository contains `main.tf`, `cloud-init-server.yaml`, `docker-compose.yml.tftpl`, `.gitignore`, `README.md`, and the screenshots. `terraform.tfvars`, state files, and `.terraform/` are excluded.
 
```text
# .gitignore
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
 
```bash
git init
git add .
git status
git commit -m "Enterprise Build Parts I and II"
git ls-files
```
 
> 📸 SCREENSHOT: `git status` showing `terraform.tfvars` and `.terraform/` are NOT staged
> 📸 SCREENSHOT: `git ls-files` showing only the intended files
> 📸 SCREENSHOT: Repository page (GitHub/Gitea) showing the files
 
### Redacted terraform.tfvars Example
 
```hcl
student_name     = "lsavage"
corp_octet       = 50
networks         = ["devops", "internal", "web"]
cloud_image_path = "/opt/images/ubuntu-22.04-server-cloudimg-amd64.img"
 
services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports   = [{ internal = 3000, external = 3000 }]
  }
  drawio = {
    image   = "jgraph/drawio:latest"
    network = "devops"
    ports   = [{ internal = 8080, external = 3001 }]
  }
  vaultwarden = {
    image   = "vaultwarden/server:latest"
    network = "internal"
    ports   = [{ internal = 80, external = 3002 }]
    env = {
      ADMIN_TOKEN                       = "<REDACTED>"
      I_REALLY_WANT_VOLATILE_STORAGE    = "true"
    }
  }
  stirlingpdf = {
    image   = "frooodle/s-pdf:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 3003 }]
  }
  privatebin = {
    image   = "privatebin/nginx-fpm-alpine:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 3004 }]
  }
  mysql = {
    image   = "mysql:8.0"
    network = "web"
    ports   = [{ internal = 3306, external = 3006 }]
    env = {
      MYSQL_ROOT_PASSWORD = "<REDACTED>"
      MYSQL_DATABASE      = "wordpress"
      MYSQL_USER          = "wpuser"
      MYSQL_PASSWORD      = "<REDACTED>"
    }
  }
  wordpress = {
    image   = "wordpress:latest"
    network = "web"
    ports   = [{ internal = 80, external = 3007 }]
    env = {
      WORDPRESS_DB_HOST     = "lsavage-mysql"
      WORDPRESS_DB_USER     = "wpuser"
      WORDPRESS_DB_PASSWORD = "<REDACTED>"
      WORDPRESS_DB_NAME     = "wordpress"
    }
  }
  it-tools = {
    image   = "corentinth/it-tools:latest"
    network = "internal"
    ports   = [{ internal = 80, external = 3008 }]
  }
  memos = {
    image   = "neosmart/memos:stable"
    network = "internal"
    ports   = [{ internal = 5230, external = 3009 }]
  }
}
 
vms = {
  "lsavage-win-srv" = { os = "win-server" }
  "lsavage-win11"   = { os = "win11" }
  "lsavage-ubuntu-srv" = {
    os        = "ubuntu-server"
    memory_mb = 2048
    vcpu      = 1
  }
}
 
docker_apps = {
  "lsavage-ubuntu-srv" = [
    {
      name  = "nexterm"
      image = "nexterm/aio:latest"
      ports = [{ internal = 3000, external = 3000 }]
    }
  ]
}
```
 
 
