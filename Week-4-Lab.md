# SYS-350 Lab 03: Windows VMs with KVM and Terraform
 
## Setup: Prerequisites Verification
 
Before starting, confirm the KVM host is ready, libvirt is running, and the base qcow2 image is in `/opt/images/`.
 
```bash
kvm-ok
systemctl is-active libvirtd
terraform version
virsh list --all
virsh net-list --all
ls -lh /opt/images/
```
 
<img width="867" height="486" alt="image" src="https://github.com/user-attachments/assets/9ed716cf-e644-4a04-a51c-1ce953054040" />

> Vm is lab partner's
 
If the Windows Server image is not already present, download it:
 
```bash
sudo mkdir -p /opt/images
wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2
ls -lh /opt/images/
```
 

---
 
## Terraform Provider and Configuration (main.tf)
 
### Project Directory
 
```bash
mkdir -p ~/sys350-infra/windows-server && cd ~/sys350-infra/windows-server
```
 
### Provider Setup
 
Create `main.tf` with the `terraform` block (`dmacvicar/libvirt`, version `~> 0.9`) and the `libvirt` provider (`uri = "qemu:///system"`):
 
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
 
<img width="751" height="286" alt="image" src="https://github.com/user-attachments/assets/30998e77-9cf5-4c17-9932-1bc2e2e0ee7e" />
 
### terraform init
 
```bash
terraform init
```
 
<img width="747" height="494" alt="image" src="https://github.com/user-attachments/assets/0eb05893-de3a-4ae6-bc65-23dd3174c436" />
 
---
 
## Variables and Student Isolation (variables.tf)
 
Create `variables.tf` with all five variables. No values are hardcoded in resource blocks; everything comes from these variables.
 
```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
 
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
 
variable "cpu_cores" {
  description = "Number of CPU cores"
  type        = number
  default     = 4
}
 
variable "ram_size" {
  description = "RAM in KiB (2097152 = 2 GB)"
  type        = number
  default     = 2097152
}
 
variable "image_path" {
  description = "URL or path to the qcow2 base image"
  type        = string
  default     = "/opt/images/win2k25.qcow2"
}
 
variable "vm_name" {
  description = "Name of the virtual machine"
  type        = string
  default     = "dc1"
}
```
 
<img width="724" height="679" alt="image" src="https://github.com/user-attachments/assets/44b1340a-5fcc-4478-b2ad-2f89d42ecd82" />
 
### Validation Check (student_name regex)
 
Confirm the regex rejects an invalid name:
 
```bash
terraform plan -var="student_name=Bad_Name1"
```
 
<img width="906" height="313" alt="image" src="https://github.com/user-attachments/assets/8bddd6ac-7a30-41ad-8a7d-d4407c94758f" />
 
---
 
## Disk Copy with terraform_data
 
Add the `terraform_data` resource to `main.tf`. On apply it copies the base image from `/opt/images/` into the libvirt storage pool with the `student_name-vm_name` prefix. On destroy it removes the copied image using `self.input.name`.
 
```hcl
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }
 
  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }
 
  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
```
 
<img width="927" height="623" alt="image" src="https://github.com/user-attachments/assets/7b6d8705-4b9a-45a0-ad02-48f1a819140f" />
 
---
 
## Domain (VM) Configuration
 
Add the `libvirt_domain` resource to `main.tf`: student-prefixed name, memory and vCPU from variables, `host-passthrough` CPU, `hvm`/`q35` OS, the copied qcow2 disk, `default` network with `e1000e`, Spice graphics, serial console, and `depends_on` the disk copy.
 
```hcl
resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true
 
  cpu = {
    mode = "host-passthrough"
  }
 
  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }
 
  features = {
    acpi = true
    apic = {}
  }
 
  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = {
          type = "qcow2"
        }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]
 
    interfaces = [
      {
        source = {
          network = {
            network = "default"
          }
        }
        model = {
          type = "e1000e"
        }
      }
    ]
 
    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]
 
    serials = [
      {
        type = "pty"
      }
    ]
 
    consoles = [
      {
        type = "pty"
        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }
 
  depends_on = [
    terraform_data.disk
  ]
}
```
 
<img width="803" height="462" alt="image" src="https://github.com/user-attachments/assets/4a34420c-2547-465f-b620-421b9072cc82" />
 
<img width="705" height="930" alt="image" src="https://github.com/user-attachments/assets/3c357afc-e22d-4d16-8f90-dff25e469b2d" />
 
### Format and Validate
 
```bash
terraform fmt
terraform validate
```
 
<img width="643" height="136" alt="image" src="https://github.com/user-attachments/assets/f62d2fcd-c094-492c-a61a-f94bf6da9c00" />
 
---
 
## Outputs and terraform.tfvars
 
### outputs.tf
 
Create `outputs.tf`:
 
```hcl
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}
 
output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```
 
<img width="576" height="145" alt="image" src="https://github.com/user-attachments/assets/db69fb71-0eaa-472a-a4b7-24a63d074fcf" />
 
### terraform.tfvars
 
Create `terraform.tfvars` (auto-loaded by Terraform) with your personal identifier and the other defaults:
 
```hcl
student_name = "<yourname>"
image_path   = "/opt/images/win2k25.qcow2"
cpu_cores    = 4
ram_size     = 2097152
vm_name      = "dc1"
```
 
<img width="613" height="115" alt="image" src="https://github.com/user-attachments/assets/35ddbe02-3e97-4dda-8e96-1feaa8984651" />
 
### Project Layout
 
```bash
ls -l
```
 
<img width="591" height="118" alt="image" src="https://github.com/user-attachments/assets/8d67cb80-d86d-4a7d-b95f-2ce7a85badf8" />
 
---
 
## Deployment and Verification
 
### terraform plan
 
```bash
terraform plan
```
 
<img width="930" height="957" alt="image" src="https://github.com/user-attachments/assets/53ddfcb1-91c9-4370-b7a3-5a6f71b6271a" />
 
<img width="937" height="676" alt="image" src="https://github.com/user-attachments/assets/b3e92a05-b43b-4794-b687-ec213ce487fa" />
 
### terraform apply
 
```bash
terraform apply
```
 
> **[SCREENSHOT]** `terraform apply` completing with "Apply complete!" and the `vm_name` and `vnc_display` outputs displayed.
 
### Verify the Copied Image and Running VM
 
```bash
ls -lh /var/lib/libvirt/images/
virsh list --all
virsh dominfo <yourname>-dc1
```
 
> **[SCREENSHOT]** `/var/lib/libvirt/images/` showing `<yourname>-dc1.qcow2`, and `virsh list --all` showing `<yourname>-dc1` in the `running` state.
 
### Verify Display and IP
 
```bash
virsh vncdisplay <yourname>-dc1
virsh domifaddr <yourname>-dc1
```
 
> **[SCREENSHOT]** `virsh vncdisplay` returning a display number, and `virsh domifaddr` showing the VM's IP address.
 
### Verify State Tracks All Resources
 
```bash
terraform state list
terraform show
```
 
> **[SCREENSHOT]** `terraform state list` showing `terraform_data.disk` and `libvirt_domain.windows_server`.
 
### Access the VM (Spice or RDP)
 
Spice (display port = 5900 + display number):
 
```bash
remote-viewer spice://localhost:<port>
```
 
RDP (port 3389, user `Administrator`, password `ChamplainWaze!`):
 
```bash
xfreerdp /v:<vm-ip> /u:Administrator /p:'ChamplainWaze!' /cert:ignore
```
 
> **[SCREENSHOT]** Windows Server 2025 desktop reached through Spice or RDP, with the connection method visible.
 
### terraform destroy
 
```bash
terraform destroy
```
 
> **[SCREENSHOT]** `terraform destroy` completing with "Destroy complete!".
 
### Verify Cleanup
 
```bash
virsh list --all
ls -lh /var/lib/libvirt/images/
ls -lh /opt/images/
```
 
> **[SCREENSHOT]** The VM is gone from `virsh list --all`, the copied qcow2 is gone from `/var/lib/libvirt/images/`, and the original `win2k25.qcow2` is still in `/opt/images/`.
 
---
 
## Windows Client Directory
 
Create the second per-VM directory using the same structure. It reuses the same files with different values for the Windows 11 image.
 
```bash
cd ~/sys350-infra
mkdir windows-client
cp windows-server/main.tf windows-server/variables.tf windows-server/outputs.tf windows-client/
sed -i 's/windows_server/windows_client/' windows-client/main.tf
```
 
Create `windows-client/terraform.tfvars`:
 
```hcl
student_name = "<yourname>"
image_path   = "/opt/images/win11.qcow2"
cpu_cores    = 2
ram_size     = 4194304
vm_name      = "client1"
```
 
```bash
cd windows-client
terraform init
terraform validate
```
 
> **[SCREENSHOT]** `windows-client/terraform.tfvars` contents.
 
> **[SCREENSHOT]** `terraform init` and `terraform validate` succeeding in `windows-client/`.
 
```bash
cd ~/sys350-infra
ls -R windows-server windows-client
```
 
> **[SCREENSHOT]** Directory listing showing `main.tf`, `variables.tf`, `outputs.tf`, and `terraform.tfvars` in both `windows-server/` and `windows-client/`.
 
---
 
## Git Version Control and GitHub Push
 
### Initialize Repository and .gitignore
 
```bash
cd ~/sys350-infra
git init
```
 
Create `.gitignore` in the repo root. Note that `terraform.tfvars` is intentionally **not** ignored for this lab:
 
```
.terraform/
terraform.tfstate
terraform.tfstate.*
*.backup
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
 
> **[SCREENSHOT]** `.gitignore` contents (`.terraform/`, `terraform.tfstate`, and `*.backup` excluded; no `*.tfvars` line).
 
### Commit
 
```bash
terraform fmt -recursive
git add .
git status
git commit -m "Add Terraform configs for Windows Server and Windows 11 client VMs"
```
 
> **[SCREENSHOT]** `git status` showing the `.tf` files, `terraform.tfvars`, and `.gitignore` staged, with no state files or `.terraform/` directories.
 
> **[SCREENSHOT]** `git commit` output with the commit message.
 
### Push to GitHub
 
```bash
git branch -M main
git remote add origin <github-repo-url>
git push -u origin main
```
 
> **[SCREENSHOT]** `git push` output showing the branch pushed to `origin/main`.
 
### Confirm Tracked Files
 
```bash
git ls-files
```
 
> **[SCREENSHOT]** `git ls-files` showing `windows-server/` and `windows-client/` files including `terraform.tfvars`, and no `terraform.tfstate` or `.terraform/` contents.
 
### GitHub Repository View
 
> **[SCREENSHOT]** The `sys350-infra` repository on GitHub showing the `windows-server/` and `windows-client/` directories and `.gitignore`.
 
> **[SCREENSHOT]** Inside `windows-server/` on GitHub showing `main.tf`, `variables.tf`, `outputs.tf`, and `terraform.tfvars`.
 
---
 
## Reflection Questions
 
1. What did you like the most about this exercise?
_(write your answer)_
 
2. What did you like the least about this exercise?
_(write your answer)_
 
---
