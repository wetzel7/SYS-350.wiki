# SYS-350 Enterprise Build with Terraform (Part I)

Student: lsavage · Role: Student A · Host IP: 192.168.3.212

## 1. Project Setup & Providers

Create the project directory, declare both providers, and set `student_name = "lsavage"`.

**Commands to run:**

```bash
mkdir -p ~/enterprise-build
cd ~/enterprise-build
touch main.tf terraform.tfvars
```

**Add to `main.tf` — terraform block + providers:**

```hcl
# main.tf: Phase 1, providers and student_name

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
  # Local Docker daemon on the hypervisor host. No extra config needed.
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

**Add to `main.tf` — `student_name` variable:**

```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```

**Create `.gitignore`:**

```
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

**Initialize:**

```bash
terraform init
```

<img width="753" height="619" alt="image" src="https://github.com/user-attachments/assets/96fce864-0570-4839-8622-12ad814a0022" />

<img width="720" height="668" alt="image" src="https://github.com/user-attachments/assets/e256400b-6c3a-4acd-b9c3-ed7e0e9bfce4" />

## 2. Variables & the Control Panel

Define the maps that drive every Docker service and KVM VM, plus the per-OS hardware defaults, then write the first `terraform.tfvars`.

**Append to `main.tf` — `services` variable:**

```hcl
variable "services" {
  description = "Docker services on the host. Key = short name (gitea, wordpress)."
  type = map(object({
    image   = string
    network = string
    ports = optional(list(object({
      internal = number
      external = number
    })), [])
    env = optional(map(string), {})
  }))
  default = {}
}
```

**Append to `main.tf` — `vms` variable:**

```hcl
variable "vms" {
  description = "KVM virtual machines. Key = domain name (prefix with student_name)."
  type = map(object({
    os        = string
    memory_mb = optional(number)
    vcpu      = optional(number)
  }))
  default = {}

  validation {
    condition = alltrue([
      for v in values(var.vms) :
      contains(["win-server", "win11", "ubuntu-server"], v.os)
    ])
    error_message = "OS must be one of: win-server, win11, ubuntu-server"
  }
}
```

**Append to `main.tf` — `networks`, `corp_octet`, image path variables:**

```hcl
variable "networks" {
  description = "Docker network segments. Each becomes student_name-NAME-net"
  type        = list(string)
  default     = ["devops", "internal", "web"]
}

variable "corp_octet" {
  description = "Third octet of the KVM NAT subnet (192.168.CORP_OCTET.0/24). Student A: 50. Student B: 51."
  type        = number
  default     = 50

  validation {
    condition     = var.corp_octet >= 1 && var.corp_octet <= 254
    error_message = "corp_octet must be between 1 and 254."
  }
}

variable "cloud_image_path" {
  description = "Path to the Ubuntu cloud image on the hypervisor host"
  type        = string
  default     = "/opt/images/ubuntu-26.04-server-cloudimg-amd64.img"
}

variable "win_server_image_path" {
  description = "Path to the golden Windows Server qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/windows-server-2022.qcow2"
}

variable "win11_image_path" {
  description = "Path to the golden Windows 11 qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/aliyah-win11.qcow2"
}
```

If images live elsewhere on the host, override these in `terraform.tfvars` — do not edit the defaults in `main.tf`.

**Append to `main.tf` — `locals` with OS profiles:**

```hcl
locals {
  os_defaults = {
    win-server = {
      image      = var.win_server_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    win11 = {
      image      = var.win11_image_path
      vcpu       = 4
      memory_mb  = 4096
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    ubuntu-server = {
      image      = var.cloud_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "virtio"
      disk_dev   = "vda"
      nic        = "virtio"
      uefi       = false
      loader     = null
      nvram_tmpl = null
      cloud_init = true
    }
  }

  # Merged VM map: student overrides win, profile defaults fill the rest
  vms = { for name, cfg in var.vms : name => {
    os         = cfg.os
    image      = local.os_defaults[cfg.os].image
    memory     = (coalesce(cfg.memory_mb, local.os_defaults[cfg.os].memory_mb)) * 1024
    vcpu       = coalesce(cfg.vcpu, local.os_defaults[cfg.os].vcpu)
    disk_bus   = local.os_defaults[cfg.os].disk_bus
    disk_dev   = local.os_defaults[cfg.os].disk_dev
    nic        = local.os_defaults[cfg.os].nic
    uefi       = local.os_defaults[cfg.os].uefi
    loader     = local.os_defaults[cfg.os].loader
    nvram_tmpl = local.os_defaults[cfg.os].nvram_tmpl
    cloud_init = local.os_defaults[cfg.os].cloud_init
  } }
}
```

**Create/edit `terraform.tfvars` — first draft:**

```hcl
# terraform.tfvars: Student A (lsavage)

student_name = "lsavage"

# Docker segments. Each becomes lsavage-NAME-net
networks = ["devops", "internal", "web"]

# KVM NAT subnet third octet. Student A uses 50, Student B uses 51.
corp_octet = 50

# services and vms are added in Lessons 3-5
# services = { ... }
# vms      = { ... }
```

**Commands to run:**

```bash
terraform validate
terraform plan
```

<img width="1091" height="313" alt="image" src="https://github.com/user-attachments/assets/12643294-bfa7-479b-8aad-3c321c320b8d" />

<img width="462" height="998" alt="image" src="https://github.com/user-attachments/assets/72c25335-bc8a-4cf5-bf48-93ede5f6d067" />

## 3. Docker Networks & Gitea

**Append to `main.tf` — `docker_network` resource:**

```hcl
# main.tf: Phase 3, Docker networks and containers

resource "docker_network" "segment" {
  for_each = toset(var.networks)

  name   = "${var.student_name}-${each.value}-net"
  driver = "bridge"
}
```

**Append to `main.tf` — `docker_container` resource:**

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

  env = [for k, v in each.value.env : "${k}=${v}"]

  restart = "unless-stopped"
}
```

**Add Gitea to `terraform.tfvars` (Student A → host port 3000):**

```hcl
services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports = [
      { internal = 3000, external = 3000 }
    ]
  }
}
```

**Commands to run:**

```bash
terraform plan
terraform apply
```

**Verify:**

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
docker network ls --filter name=lsavage
```

Browse to `http://192.168.3.212:3000` and complete the Gitea setup wizard once to create the admin account.

<img width="812" height="1066" alt="image" src="https://github.com/user-attachments/assets/f507432f-3f85-47a1-bc53-848872ecbe21" />

<img width="714" height="1084" alt="image" src="https://github.com/user-attachments/assets/326c119a-bdb2-4154-bb92-772eb8fe302b" />

<img width="811" height="817" alt="image" src="https://github.com/user-attachments/assets/f8322db1-a18d-41e2-abfb-59a7bd8e08d6" />

<img width="941" height="182" alt="image" src="https://github.com/user-attachments/assets/9ce6484d-c33b-41df-aec0-b6733213a317" />

<img width="1914" height="633" alt="image" src="https://github.com/user-attachments/assets/dfe2a1fc-0822-47db-9432-90334ef76091" />

<img width="426" height="81" alt="image" src="https://github.com/user-attachments/assets/b86f4380-5eef-4053-9724-81cd4ada26f5" />

## 4. WordPress + MySQL + Remaining Required Services

No new `main.tf` code — `docker_network`/`docker_container` already handle every `services` entry. Extend `terraform.tfvars` only.

**Extend `terraform.tfvars` — add `mysql` and `wordpress`:**

```hcl
services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports   = [{ internal = 3000, external = 3000 }]
  }

  mysql = {
    image   = "mysql:8.0"
    network = "web"
    ports   = [{ internal = 3306, external = 3006 }]
    env = {
      MYSQL_ROOT_PASSWORD = "rootpass"
      MYSQL_DATABASE      = "wordpress"
      MYSQL_USER          = "wpuser"
      MYSQL_PASSWORD      = "wppass"
    }
  }

  wordpress = {
    image   = "wordpress:latest"
    network = "web"
    ports   = [{ internal = 80, external = 3007 }]
    env = {
      WORDPRESS_DB_HOST     = "lsavage-mysql"
      WORDPRESS_DB_USER     = "wpuser"
      WORDPRESS_DB_PASSWORD = "wppass"
      WORDPRESS_DB_NAME     = "wordpress"
    }
  }
}
```

`WORDPRESS_DB_HOST` is the literal container name (`lsavage-mysql`), not a Terraform expression — `tfvars` cannot reference `var.student_name`.

**Commands to run:**

```bash
terraform apply
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

<img width="706" height="1034" alt="image" src="https://github.com/user-attachments/assets/654513fe-7da7-4e57-aadb-9d14ae58e1a3" />

<img width="718" height="953" alt="image" src="https://github.com/user-attachments/assets/f1c1caef-1e81-4dae-9664-b20426ac7d45" />

<img width="557" height="92" alt="image" src="https://github.com/user-attachments/assets/dd235281-63a9-4a43-b64c-ac8771c84944" />

<img width="1913" height="963" alt="image" src="https://github.com/user-attachments/assets/d5ab9f6d-fe84-4ca9-ab59-7d0badb3f447" />


**Cross-network isolation check:**

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' lsavage-mysql
docker run --rm --network lsavage-devops-net curlimages/curl \
  curl -m 3 http://<mysql-ip>:3306 || echo "Blocked (expected)"
```

<img width="725" height="88" alt="image" src="https://github.com/user-attachments/assets/6c044693-5cb9-48ea-a113-dea1ba1f8336" />

**Remaining required services (Student A ports):**

| Service | Image | Segment | Internal | External (A) |
| --- | --- | --- | --- | --- |
| Draw.io | `jgraph/drawio:latest` | devops | 8080 | 3001 |
| Vaultwarden | `vaultwarden/server:latest` | internal | 80 | 3002 |
| StirlingPDF | `frooodle/s-pdf:latest` | internal | 8080 | 3003 |
| PrivateBin | `privatebin/nginx-fpm-alpine:latest` | internal | 8080 | 3004 |

Vaultwarden needs `ADMIN_TOKEN` (any lab string) and `I_REALLY_WANT_VOLATILE_STORAGE=true` env vars.

**Two self-hosted apps (your choice from selfh.st/apps):** add each as a `services` entry on devops/internal/web with unique external ports in your range (3008–3012 remain open for Student A).

| My self-hosted app | Image | Segment | Internal | External |
| --- | --- | --- | --- | --- |
| excalidraw | excalidraw/excalidraw:latest | devops | 80 | 3008 |
| homepage | ghcr.io/gethomepage/homepage:latest | web | 3000 | 3009 |

<img width="598" height="997" alt="image" src="https://github.com/user-attachments/assets/a88bd8da-465e-4c1f-96ad-23db86e46629" />

<img width="601" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7171e48-f673-432c-a4f2-f40aae232930" />


<img width="1787" height="427" alt="image" src="https://github.com/user-attachments/assets/aab3d932-4608-47f7-be06-b92853ebf513" />

<img width="693" height="460" alt="image" src="https://github.com/user-attachments/assets/f68542af-0a4b-495e-8a42-d3200d7c10ad" />

**Checkpoint:** `main.tf` unchanged since Lesson 3. `terraform.tfvars` carries the full `services` map.

## 5. KVM VMs & Cloud-Init

**Append to `main.tf` — the corporate LAN network:**

```hcl
# main.tf: Phase 4, libvirt network, cloud-init, volumes, domains

resource "libvirt_network" "corp" {
  name      = "${var.student_name}-corp-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [{
    address = "192.168.${var.corp_octet}.1"
    prefix  = 24
    family  = "ipv4"
    dhcp = {
      ranges = [{
        start = "192.168.${var.corp_octet}.100"
        end   = "192.168.${var.corp_octet}.254"
      }]
    }
  }]
}
```

Student A (`corp_octet = 50`) gets gateway `192.168.50.1` and DHCP leases `192.168.50.100`–`192.168.50.254`.

**Generate the SSH/console password hash on the hypervisor host:**

```bash
openssl passwd -6
```

<img width="883" height="92" alt="image" src="https://github.com/user-attachments/assets/34b10aa9-bba6-4fa3-956b-4b5f9321b421" />

$6$WMMR50u7C/x04zZR$I3DceiSg72qK504LmZxyEzsrdMGo0q44swtMrp1UoQbnNKsHezcYg/7EXFhMtxtgFeTG.TPj/T63A1vYuF65d0

Copy the full `$6$...` line — paste it into `cloud-init-server.yaml` twice (once for the student user, once for `root`).

**Append to `main.tf` — SSH keypair (Terraform-generated):**

```hcl
resource "tls_private_key" "deploy" {
  algorithm = "ED25519"
}

output "deploy_private_key_pem" {
  value     = tls_private_key.deploy.private_key_pem
  sensitive = true
}
```

**Create `cloud-init-server.yaml` in the project directory:**

```yaml
#cloud-config
# cloud-init-server.yaml: Part I, no Docker packages yet
hostname: ${hostname}
fqdn: ${hostname}.local

users:
  - default
  - name: ${student_name}
    gecos: "Student User"
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    groups: users, admin
    shell: /bin/bash
    lock_passwd: false
    hashed_passwd: $6$rounds=65536$REPLACE_SALT$REPLACE_HASH
    ssh_authorized_keys:
      - ${ssh_public_key}

ssh_pwauth: true

package_update: true
packages:
  - openssh-server
  - curl
  - wget
  - vim
  - git
  - net-tools

runcmd:
  - echo 'root:$6$rounds=65536$REPLACE_SALT$REPLACE_HASH' | chpasswd -e
  - systemctl restart sshd
  - echo "${hostname} - SYS-350 Enterprise VM" > /etc/motd
```

Replace both `REPLACE_SALT$REPLACE_HASH` placeholders with the `openssl passwd -6` output (keep the `$6$rounds=65536$` prefix). The first line must stay exactly `#cloud-config`.

**Append to `main.tf` — cloud-init disk + Ubuntu volumes:**

```hcl
resource "libvirt_cloudinit_disk" "init" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-cloudinit.iso"

  user_data = templatefile("${path.module}/cloud-init-server.yaml", {
    hostname       = each.key
    student_name   = var.student_name
    ssh_public_key = tls_private_key.deploy.public_key_openssh
  })

  meta_data = yamlencode({
    instance-id    = "${each.key}-cloudinit"
    local-hostname = each.key
  })
}

resource "libvirt_volume" "ubuntu_base" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-base.qcow2"
  pool = "default"

  target = {
    format = { type = "qcow2" }
  }

  create = {
    content = {
      url = each.value.image
    }
  }
}

resource "libvirt_volume" "vm_disk" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name     = "${each.key}.qcow2"
  pool     = "default"
  capacity = 21474836480 # 20 GB thin provisioned

  target = {
    format = { type = "qcow2" }
  }

  backing_store = {
    path   = libvirt_volume.ubuntu_base[each.key].path
    format = { type = "qcow2" }
  }
}
```

**Append to `main.tf` — Windows golden-image copy provisioner:**

```hcl
resource "terraform_data" "windows_disk" {
  for_each = { for k, v in local.vms : k => v if !v.cloud_init }

  input = {
    name  = each.key
    image = each.value.image
  }

  provisioner "local-exec" {
    command = "sudo cp ${each.value.image} /var/lib/libvirt/images/${each.key}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
```

**Append to `main.tf` — `libvirt_domain.windows`:**

```hcl
resource "libvirt_domain" "windows" {
  for_each = { for k, v in local.vms : k => v if v.uefi }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  features = {
    acpi = true
    apic = {}
    smm  = { state = "on" }
  }

  os = {
    type            = "hvm"
    type_arch       = "x86_64"
    type_machine    = "q35"
    firmware        = "efi"
    loader          = each.value.loader
    loader_readonly = "yes"
    loader_type     = "pflash"
    loader_format   = "raw"
    nv_ram = {
      nv_ram          = "/var/lib/libvirt/qemu/nvram/${each.key}_VARS.fd"
      template        = each.value.nvram_tmpl
      template_format = "raw"
      format          = "raw"
    }
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [{
      source = {
        file = { file = "/var/lib/libvirt/images/${each.key}.qcow2" }
      }
      driver = { type = "qcow2" }
      target = {
        dev = each.value.disk_dev
        bus = each.value.disk_bus
      }
    }]
    interfaces = [{
      model  = { type = each.value.nic }
      source = { network = { network = libvirt_network.corp.name } }
    }]
    graphics = [{ vnc = { auto_port = true } }]
    serials  = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [terraform_data.windows_disk]
}
```

**Append to `main.tf` — `libvirt_domain.ubuntu`:**

```hcl
resource "libvirt_domain" "ubuntu" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  features = {
    acpi = true
    apic = {}
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "default"
            volume = libvirt_volume.vm_disk[each.key].name
          }
        }
        driver = { type = "qcow2" }
        target = {
          dev = each.value.disk_dev
          bus = each.value.disk_bus
        }
      },
      {
        source = {
          file = { file = libvirt_cloudinit_disk.init[each.key].path }
        }
        target = { dev = "sdb", bus = "sata" }
        device = "cdrom"
      }
    ]
    interfaces = [{
      model  = { type = each.value.nic }
      source = { network = { network = libvirt_network.corp.name } }
    }]
    graphics = [{ vnc = { auto_port = true } }]
    serials  = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [
    libvirt_volume.vm_disk,
    libvirt_cloudinit_disk.init
  ]
}
```

**Add the three VMs to `terraform.tfvars` (Student A):**

```hcl
vms = {
  "lsavage-win-srv" = {
    os = "win-server"
  }
  "lsavage-win11" = {
    os = "win11"
  }
  "lsavage-ubuntu-srv" = {
    os        = "ubuntu-server"
    memory_mb = 2048
    vcpu      = 1
  }
}
```

<img width="427" height="46" alt="image" src="https://github.com/user-attachments/assets/ccb9d14a-69a5-4d65-830a-4423ddbdf1de" />

<img width="353" height="53" alt="image" src="https://github.com/user-attachments/assets/e6108869-c422-4d5e-97f0-61951a426a6a" />

<img width="724" height="1028" alt="image" src="https://github.com/user-attachments/assets/81042800-c80c-4d2d-8dc1-e3b6419f32fb" />

<img width="463" height="1095" alt="image" src="https://github.com/user-attachments/assets/c8d25995-f9f3-4d92-81a0-bb8305788b8d" />

<img width="486" height="1073" alt="image" src="https://github.com/user-attachments/assets/34ce7b34-25d7-4bf4-8c7f-088d97152973" />

<img width="764" height="629" alt="image" src="https://github.com/user-attachments/assets/1f0cc038-6a0d-41e1-b862-0233187fd4bc" />

## 6. Deploy & Verify

**Append to `main.tf` — outputs:**

```hcl
output "docker_services" {
  description = "Docker services deployed on the host"
  value = {
    for name, svc in var.services : name => {
      container = "${var.student_name}-${name}"
      image     = svc.image
      network   = "${var.student_name}-${svc.network}-net"
      ports     = [for p in svc.ports : "${p.external}->${p.internal}"]
    }
  }
}

output "kvm_vms" {
  description = "KVM virtual machines"
  value = {
    for name, vm in libvirt_domain.ubuntu : name => "ubuntu | ${vm.memory / 1024}MB | ${vm.vcpu} vCPU"
  }
  depends_on = [libvirt_domain.windows]
}

output "corp_network" {
  description = "KVM NAT network"
  value       = libvirt_network.corp.name
}
```

**Run the full apply:**

```bash
terraform apply
```

Windows VMs take several minutes to copy and define. Ubuntu cloud-init needs 30–60 seconds after first boot before it has an IP.

<img width="945" height="1064" alt="image" src="https://github.com/user-attachments/assets/2bd60217-c321-4e43-8cce-ec8fe70c8433" />

**Verification checklist:**

| Check | Command | Expected result |
| --- | --- | --- |
| Docker containers | `docker ps` | All services Up, prefixed `lsavage-` |
| Docker networks | `docker network ls --filter name=lsavage` | `devops`, `internal`, `web` bridge networks |
| Browser: Gitea | `http://192.168.3.212:3000` | Gitea setup wizard / login page |
| Browser: WordPress | `http://192.168.3.212:3007` | WordPress setup wizard, not a DB error |
| Cross-network block | curl from devops container to a web-segment container IP | Blocked (timeout/refused) |
| KVM domains | `virsh list --all` | 3 VMs, all prefixed `lsavage-` |
| KVM network | `virsh net-list --all` | `lsavage-corp-lan` active |
| VM IPs | `virsh domifaddr <vm>` | IPs in `192.168.50.0/24` |
| VM ping | `ping` between VMs on corp-lan | Replies from all peers |
| State | `terraform state list` | Networks, containers, volumes, domains, cloud-init disks |

<img width="1787" height="427" alt="image" src="https://github.com/user-attachments/assets/aab3d932-4608-47f7-be06-b92853ebf513" />

<img width="818" height="114" alt="image" src="https://github.com/user-attachments/assets/77d3688a-3ca1-4167-a56f-6c3c8caaa011" />

<img width="665" height="230" alt="image" src="https://github.com/user-attachments/assets/72f7f6c1-847e-40a5-9694-0eaf267d4048" />

<img width="663" height="148" alt="image" src="https://github.com/user-attachments/assets/f1680457-c445-43db-b856-9a87aedf7008" />

VM IPs

<img width="744" height="275" alt="image" src="https://github.com/user-attachments/assets/8a7de1b6-ec44-4d36-87bb-765c8fb6cf14" />


Pings between VMs

<img width="588" height="446" alt="image" src="https://github.com/user-attachments/assets/6a8bdaa4-db4a-4a62-acd3-8dc113eea4a5" />

<img width="1862" height="883" alt="image" src="https://github.com/user-attachments/assets/b316a07f-6f5a-4039-9d3e-07f6bbbcf274" />

<img width="1275" height="734" alt="image" src="https://github.com/user-attachments/assets/fc4e59ab-3165-439c-818d-dbfa5ce7b9a5" />


Full resource list

<img width="669" height="470" alt="image" src="https://github.com/user-attachments/assets/4f8acc1c-7884-4633-83e3-b451b1b6a74c" />

**The edit loop (reference, no action needed yet):**

| Task | Edit | Command |
| --- | --- | --- |
| Add a Docker service | `services` map in tfvars | `terraform apply` |
| Remove a Docker service | Delete its tfvars entry | `terraform apply` |
| Add a KVM VM | `vms` map in tfvars | `terraform apply` |
| Resize a VM | `memory_mb` or `vcpu` | `terraform apply` |
| Preview changes | Any tfvars edit | `terraform plan` |
| Tear down everything | None | `terraform destroy` |

`terraform destroy` removes resources in reverse dependency order and deletes the Windows disk copies under `/var/lib/libvirt/images/`. Golden images in `/opt/images/orig/` are never touched. Do not use `terraform destroy` to remove a single service — comment out that one tfvars entry and apply instead (see Lesson 7).

**Commit to Git:**

```bash
git add main.tf cloud-init-server.yaml .gitignore README.md
git commit -m "Enterprise Build Part I: Docker services + KVM VMs via Terraform"
```

Do not commit `terraform.tfvars` or any state file.

- [ ] Screenshot: `git status` showing only `main.tf`, `cloud-init-server.yaml`, `.gitignore`, `README.md` staged

## 7. Add/Remove Demo

Rubric requirement: prove the tfvars-driven workflow by removing one resource through `terraform apply`, not `terraform destroy`.

**Steps:**

1. In `terraform.tfvars`, comment out one `services` entry (or one `vms` entry) — e.g.:

```hcl
services = {
  gitea = { ... }
  # mysql = {
  #   image   = "mysql:8.0"
  #   ...
  # }
  wordpress = { ... }
}
```

2. Run `terraform plan` and confirm only that one resource is marked for destruction.
3. Run `terraform apply` and confirm only that resource was removed — everything else keeps running.
4. Uncomment the entry and `terraform apply` again to restore it (optional, but proves the loop is reversible).

**Commands to run:**

```bash
terraform plan
terraform apply
docker ps   # or: virsh list --all
```

- [ ] Screenshot: `terraform.tfvars` diff showing the commented-out entry
- [ ] Screenshot: `terraform plan` showing exactly 1 to destroy, 0 to add, 0 to change
- [ ] Screenshot: `terraform apply` confirming 1 destroyed
- [ ] Screenshot: `docker ps` (or `virsh list --all`) showing the resource gone and everything else still running
