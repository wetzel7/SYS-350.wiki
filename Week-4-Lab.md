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
 
<img width="1114" height="519" alt="image" src="https://github.com/user-attachments/assets/499f018c-3e3f-4a5a-98de-7f580c953639" />
 
### Verify the Copied Image and Running VM
 
```bash
ls -lh /var/lib/libvirt/images/
virsh list --all
virsh dominfo <yourname>-dc1
```
<img width="807" height="503" alt="image" src="https://github.com/user-attachments/assets/d0b0f78f-52b4-4f22-a73d-122c8d05b18d" />
 
### Verify Display and IP
 
```bash
virsh vncdisplay <yourname>-dc1
virsh domifaddr <yourname>-dc1
```
 
<img width="782" height="174" alt="image" src="https://github.com/user-attachments/assets/5d29b9a3-035b-4972-aa58-80b28b86280a" />
 
### Verify State Tracks All Resources
 
```bash
terraform state list
terraform show
```
 
<img width="683" height="387" alt="image" src="https://github.com/user-attachments/assets/17d4c2a7-ce61-4abc-8f44-209854f1aa85" />

<img width="709" height="1110" alt="image" src="https://github.com/user-attachments/assets/c5e0fae2-a4bd-4ccb-98ec-f25f7ed90759" />

<img width="534" height="355" alt="image" src="https://github.com/user-attachments/assets/07bde7ab-c3a4-4e75-adee-f39470bffebb" />

 
### Access the VM via the Web GUI
 
<img width="1559" height="741" alt="image" src="https://github.com/user-attachments/assets/a7a9c692-b2c4-4400-b8c9-f6d75b954d05" />
 
 
### terraform destroy
 
```bash
terraform destroy
```
 
<img width="939" height="591" alt="image" src="https://github.com/user-attachments/assets/9722f465-66f6-47eb-b5d8-87c3f15cc39b" />
 
### Verify Cleanup
 
```bash
virsh list --all
ls -lh /var/lib/libvirt/images/
ls -lh /opt/images/
```
 
<img width="810" height="299" alt="image" src="https://github.com/user-attachments/assets/f5071575-aa79-4103-b542-0240ad3dac5d" />
 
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
 
<img width="657" height="138" alt="image" src="https://github.com/user-attachments/assets/39f956e8-e09b-465a-b28c-17bc21e9c789" />
 
<img width="727" height="630" alt="image" src="https://github.com/user-attachments/assets/8e51353a-e9ff-4b93-9ff4-a047a3b1e4e7" />
 
```bash
cd ~/sys350-infra
ls -R windows-server windows-client
```
 
<img width="689" height="163" alt="image" src="https://github.com/user-attachments/assets/3a2b8f81-23f2-4cdd-aad7-f8cd8415dc22" />
 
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
 
git c<img width="518" height="213" alt="image" src="https://github.com/user-attachments/assets/938719fc-ad7d-451e-a380-86fb2f415af0" />
 
### Commit
 
```bash
terraform fmt -recursive
git add .
git status
git commit -m "Add Terraform configs for Windows Server and Windows 11 client VMs"
```
 
<img width="720" height="346" alt="image" src="https://github.com/user-attachments/assets/2bcc1fa4-8bc7-4ac2-9e33-9cb38c1f0c14" />
 
### Push to GitHub
 
```bash
git branch -M main
git remote add origin <github-repo-url>
git push -u origin main
```
 
<img width="609" height="368" alt="image" src="https://github.com/user-attachments/assets/fa3164d9-15ec-41ae-936e-edeb8bd84a9e" />
 
### Confirm Tracked Files
 
```bash
git ls-files
```
 
<img width="468" height="246" alt="image" src="https://github.com/user-attachments/assets/d88a0e28-9dff-45f2-b657-26bb6cec6ad5" />
 
### GitHub Repository View
 
<img width="956" height="653" alt="image" src="https://github.com/user-attachments/assets/dee2e2b4-ae54-4cf9-bcb2-4c78a4ad383d" />
 
<img width="1581" height="454" alt="image" src="https://github.com/user-attachments/assets/df02f12e-ec8c-4db4-98f7-247aa490cc66" />
 
---
 
## Reflection Questions
 
1. What did you like the most about this exercise?
I enjoyed getting to know terraform better along with git. Definitely getting my skills up to par with infrastructure automation has been a highlight of the course thus far and will continue to be.
 
2. What did you like the least about this exercise?
I found some git things to be troublesome to make work, and am still in the process of learning exactly how to manipulate branches, stages, pushing and pulling
 
---
