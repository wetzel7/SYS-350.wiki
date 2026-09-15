# Module 2: Introduction to Terraform

## Manual Infrastructure

As completed in the previous lab, I built everything by hand. This included `virt-install` to create VMs, `virsh net-define` to create networks, and `docker run` to start containers. While this procedure works well for learning environments, it does not work equally as well for production:

- **Not Reproducible:** _[Fill in — why is a hand-built server hard to rebuild?]_
- **Not Version-Controlled:** _[Fill in — how would you know when a config changed, or what the old config was?]_
- **Not Scalable:** _[Fill in — what happens if you needed 50 of these instead of 1?]_
- **Not Auditable:** _[Fill in — how would you know what changed if something broke?]_

With these downsides in mind, it is important to focus on alternative methods of managing infrastructure.

**Infrastructure as Code (IaC):** the practice of managing infrastructure through machine-readable configuration files instead of manual commands.

For our infrastructure, we will be using **Terraform**. It is not the only existing IaC tool, but it is the dominant one for infrastructure provisioning.

> _[Optional: add any additional Terraform notes or documentation links here]_

---

## Terraform + Docker

> Rubric target: **Terraform Docker Code** — a complete `main.tf` with `required_providers`/`provider "docker"`, `docker_image`, `docker_network`, `docker_volume`, and `docker_container`, every resource name prefixed with `${var.student_name}-`, a variable-driven (not hardcoded) port, the volume mounted into the container, and verification via `docker ps` and `terraform state list`.

In Module 1, I ran these commands to deploy Nginx on my VM:

```bash
# Module 1: manual Docker deployment
docker pull nginx:latest
docker run -d --name web-server -p 8080:80 nginx:latest
```

_[Screenshot: Module 1 manual `docker run`]_

From this, I converted the deployment over to Terraform using the Docker provider.

### The Docker Provider

I installed Terraform on my server, using the [[Terraform documentation](https://developer.hashicorp.com/terraform/install)](https://developer.hashicorp.com/terraform/install) to guide the process.

```bash
# [Fill in the exact commands you used to install Terraform]

```

_[Screenshot: `terraform -version` confirming the install]_

I created a new file named `main.tf` and placed it inside its own directory, `[your folder name]`, so each of my Terraform deployments has its own working folder.

```hcl
# main.tf - required_providers + provider block
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}
```

### The student_name Variable

Because this server is shared with a partner, every resource name in my configuration is prefixed with `${var.student_name}-` so my resources cannot collide with theirs.

```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "host_port" {
  description = "Host port for the web server (coordinate with your partner)"
  type        = number
  default     = 8080
}
```

### Docker Image Resource

Before creating a container, I need an image. The `docker_image` resource pulls or builds an image for me. I added this block to my `main.tf` below the provider block:

```hcl
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

### Docker Network Resource

As done previously with libvirt, I created a virtual network. With Docker, I create networks with the `docker_network` resource:

```hcl
resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}
```

### Docker Volume Resource

Volumes persist data beyond the container's lifetime. This is the Terraform equivalent of `docker volume create` and the `-v` flag:

```hcl
resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}
```

### Docker Container Resource

Now I added the `docker_container` resource, which defines a running container — the equivalent of `docker run` — and attaches the network and volume above:

```hcl
resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port   # variable, not a hardcoded port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}

output "container_ip" {
  description = "IP address of the container"
  value       = docker_container.web_server.network_data[0].ip_address
}
```

### The Complete Docker Stack

Below is my completed configuration, containing the provider block, both variables, the image, network, volume, container, and output blocks:

```hcl
# [Paste your full, final main.tf here]

```

_[Screenshot: full main.tf in editor/terminal]_

### Testing Configuration

**1. Initialize the working directory:**

```bash
terraform init
```

_[Screenshot: terraform init output, showing the docker provider downloaded]_

**2. Preview what Terraform will create:**

```bash
terraform plan -var="student_name=[your_name]"
```

_[Screenshot: terraform plan output]_

**3. Create the resources:**

```bash
terraform apply -var="student_name=[your_name]" -var="host_port=[your_port]"
```

_[Screenshot: terraform apply output, typed "yes" when prompted]_

**4. Verify the container is running with the correct name prefix:**

```bash
docker ps
```

_[Screenshot: docker ps showing the container as `[your_name]-web-server`]_

**5. Confirm Terraform is tracking every resource in state:**

```bash
terraform state list
```

Expected resources: `docker_container.web_server`, `docker_image.nginx`, `docker_network.lan`, `docker_volume.web_data`.

_[Screenshot: terraform state list output]_

**6. Tear down all resources when done:**

```bash
terraform destroy -var="student_name=[your_name]"
```

_[Screenshot: terraform destroy output]_

---

## Terraform and libvirt

> Rubric target: **Terraform libvirt Code** — a complete `main-libvirt.tf` with the libvirt provider (`uri = "qemu:///system"`), a `libvirt_network` with DHCP, a `libvirt_pool` with permissions, a `libvirt_volume` for the base image (created from a URL) plus a `libvirt_volume` for the VM disk (using `backing_store`), and a `libvirt_domain` with disks/network/graphics configured — every resource name prefixed with `${var.student_name}-`, verified running via `virsh list --all` and tracked with `terraform state list`.

The `dmacvicar/libvirt` provider lets Terraform manage KVM/libvirt resources — networks, storage pools, volumes, and VM domains.

```hcl
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

Below are the differences between the work I did in Module 1 and Module 2:

**Module 1: XML + virsh**
- Write XML file manually
- `virsh net-define lan.xml`
- `virsh net-start lan`
- `virsh net-autostart lan`
- Three commands + XML file

**Module 2: Terraform HCL**
- Define network in `main-libvirt.tf`
- `terraform apply`
- One command, one file
- Includes autostart, DHCP, DNS
- Easily destroyed and recreated

### libvirt Network Resource

```hcl
resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [
    {
      address = "192.168.100.1"
      prefix  = 24
      family  = "ipv4"

      dhcp = {
        ranges = [
          {
            start = "192.168.100.100"
            end   = "192.168.100.254"
          }
        ]
      }
    }
  ]
}
```

### libvirt Storage Pool

The `libvirt_pool` resource replaces `virsh pool-define-as`. The `permissions` block ensures QEMU can read the images directory:

```hcl
resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"

  target = {
    path = "/var/lib/libvirt/images"
    permissions = {
      owner = 64055
      group = 64055
      mode  = "0750"
    }
  }
}
```

### libvirt Volumes (Base Image + VM Disk)

The base-image volume replaces manually downloading the cloud image with `wget`. It is created directly from a URL:

```hcl
resource "libvirt_volume" "ubuntu_base" {
  name = "ubuntu-base.qcow2"
  pool = "${var.student_name}-default"

  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    }
  }

  depends_on = [libvirt_pool.default]
}
```

The VM disk volume replaces `qemu-img create -b`, using `backing_store` to chain it to the base image:

```hcl
resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960 # 40 GB

  target = {
    format = {
      type = "qcow2"
    }
  }

  backing_store = {
    path = libvirt_volume.ubuntu_base.path
    format = {
      type = "qcow2"
    }
  }
}
```

### libvirt Domain (VM) Resource

The `libvirt_domain` resource replaces `virt-install` and manual XML definitions, wiring together the disk, network, and graphics console:

```hcl
resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "${var.student_name}-default"
            volume = libvirt_volume.ubuntu_disk.name
          }
        }
        target = {
          bus = "virtio"
          dev = "vda"
        }
        driver = {
          type = "qcow2"
        }
      }
    ]

    interfaces = [
      {
        type  = "network"
        model = { type = "virtio" }
        source = {
          network = {
            network = libvirt_network.lan.name
          }
        }
      }
    ]

    graphics = [
      {
        vnc = {
          auto_port = true
          listen    = "127.0.0.1"
        }
      }
    ]
  }

  running = true
}

output "vm_network_name" {
  value = libvirt_network.lan.name
}

output "vm_name" {
  value = libvirt_domain.ubuntu_server.name
}
```

### The Complete libvirt Stack

I created the file `main-libvirt.tf` in a new directory, `[your path]`. It contains the provider block, the `student_name`/`vm_memory`/`vm_vcpu` variables, the network, pool, both volumes, the domain, and the two outputs above.

```hcl
# [Paste your full, final main-libvirt.tf here]

```

_[Screenshot: full main-libvirt.tf in editor/terminal]_

> **Known Issue — AppArmor on Ubuntu:** _[Fill in if you hit the "Permission denied" QEMU disk error, and what fix you applied — e.g., setting `security_driver = "none"` in `/etc/libvirt/qemu.conf` and restarting libvirtd]_

### Testing Configuration

**1. Initialize the working directory:**

```bash
terraform init
```

_[Screenshot: terraform init output, showing the libvirt provider downloaded]_

**2. Preview what Terraform will create:**

```bash
terraform plan -var="student_name=[your_name]"
```

_[Screenshot: terraform plan output]_

**3. Create the resources:**

```bash
terraform apply -var="student_name=[your_name]"
```

_[Screenshot: terraform apply output, typed "yes" when prompted]_

**4. Verify the VM is running and the network exists, with the correct name prefix:**

```bash
virsh list --all
virsh net-list --all
```

_[Screenshot: virsh list --all showing `[your_name]-ubuntu-server`]_
_[Screenshot: virsh net-list --all showing `[your_name]-lan`]_

**5. Confirm Terraform is tracking every resource in state:**

```bash
terraform state list
```

Expected resources: `libvirt_domain.ubuntu_server`, `libvirt_network.lan`, `libvirt_pool.default`, `libvirt_volume.ubuntu_base`, `libvirt_volume.ubuntu_disk`.

_[Screenshot: terraform state list output]_

**6. Tear down all resources when done:**

```bash
terraform destroy -var="student_name=[your_name]"
```

_[Screenshot: terraform destroy output]_

> This replaces the entire Module 1 KVM workflow: network definition, storage pool setup, disk image creation, and VM provisioning.

---

## State Management and Git

> Rubric target: **Git Version Control** — a Git repository initialized in the Terraform project directory, all `.tf` files committed with descriptive messages, a `.gitignore` that correctly excludes `terraform.tfstate`, `terraform.tfstate.backup`, `*.tfvars`, and `.terraform/`, and evidence the code was pushed to a remote (VM #3 or GitHub).

The state file (`terraform.tfstate`) is Terraform's memory. It stores the mapping between your configuration and the real infrastructure — resource IDs, attributes, dependencies, and metadata. Without it, Terraform cannot know what it manages.

```bash
# View the current state
terraform show

# List all resources in state
terraform state list

# Show details of a specific resource
terraform state show [resource.name]

# Remove a resource from state (does not destroy it)
terraform state rm [resource.name]
```

_[Screenshot: terraform state list / terraform show output]_

> **State should NEVER be committed to public Git, as it may contain sensitive data such as resource IDs, IP addresses, and sometimes secrets.**

```bash
# .gitignore for Terraform projects
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
!example.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

### Version Control with Git

I initialized a Git repository in my Terraform project directory, committed all `.tf` files and the `.gitignore` with descriptive commit messages, and pushed the result to a remote.

```bash
# Initialize the repo
git init
git add *.tf .gitignore
git commit -m "[your first commit message]"

# After making changes
terraform fmt
terraform validate
git add *.tf
git commit -m "[a second, descriptive commit message]"

# Push to a remote (VM #3 or GitHub)
git remote add origin [your remote URL]
git push -u origin main
```

_[Screenshot: git log --oneline showing a clean commit history]_
_[Screenshot: git push output, or the remote/GitHub repo showing your committed .tf files]_
_[Screenshot or note: confirm terraform.tfstate and .terraform/ do NOT appear in the repo]_

---

## Reflection

**1. What did you like the most about this exercise?**

_[Fill in — use complete sentences and specific technical terms (Terraform, HCL, Docker, libvirt, KVM, IaC) rather than vague statements.]_

**2. What did you like the least about this exercise?**

_[Fill in]_

This concludes my work for this lab.