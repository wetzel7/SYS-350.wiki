# SYS-350 Lab 02: Terraform (Docker + libvirt)

## Setup: Environment Cleanup Verification

Before starting Terraform work, confirm the system was returned to a clean state per the Module 2 cleanup guide.

```bash
docker ps -a
docker volume ls
docker network ls
docker images
virsh list --all
virsh net-list --all
virsh pool-list --all
brctl show
ls /var/lib/libvirt/images/
systemctl is-active libvirtd
```

---

## Terraform Docker Code

### Project Directory and Provider Setup

```bash
mkdir ~/terraform-docker && cd ~/terraform-docker
```

Create `main.tf` with the `terraform` block and `docker` provider.

<img width="528" height="256" alt="image" src="https://github.com/user-attachments/assets/ac289cfd-ebe5-4a9b-acc4-abceabf90b0d" />

### student_name Variable

Add the required `student_name` variable with validation.

<img width="689" height="174" alt="image" src="https://github.com/user-attachments/assets/8729030b-1705-46e3-bd33-7ee9fa58d388" />

### Docker Image, Network, Volume, Container Resources

Build out `main.tf` to include, in order:
- `docker_image` "nginx"
- `docker_network` "lan" (`${var.student_name}-sys350-lan`)
- `docker_volume` "web_data" (`${var.student_name}-nginx-html`)
- `docker_container` "web_server" (`${var.student_name}-web-server`) with `ports`, `networks_advanced`, and `volumes` blocks
- `variable "host_port"` (default 8080, or your `+1` assignment)
- `output "container_ip"`

<img width="639" height="752" alt="image" src="https://github.com/user-attachments/assets/94f9ffaa-096f-4742-bd61-100093784963" />

<img width="590" height="596" alt="image" src="https://github.com/user-attachments/assets/7ce8db16-f67e-411d-8981-af39c02911d8" />


### terraform init

```bash
terraform init
```

<img width="827" height="509" alt="image" src="https://github.com/user-attachments/assets/fc9b5e08-21f7-4d2a-a8d8-53c4cc3813ea" />

### terraform plan

```bash
terraform plan -var="student_name=<yourname>"
```

<img width="908" height="976" alt="image" src="https://github.com/user-attachments/assets/b7bf0f56-d8dc-48f6-9abb-6020850eb7e0" />

<img width="639" height="1050" alt="image" src="https://github.com/user-attachments/assets/f1d137cc-d4cf-40a9-9a17-c7a766e824e6" />


### terraform apply

```bash
terraform apply -var="student_name=<yourname>" -var="host_port=<yourport>"
```

<img width="949" height="457" alt="image" src="https://github.com/user-attachments/assets/c94548ce-78ed-474a-9005-74eb8137718f" />

### Verify Container Is Running with Correct Name/Port/Volume

```bash
docker ps
curl http://localhost:<yourport>
```

<img width="938" height="645" alt="image" src="https://github.com/user-attachments/assets/f9f4abb1-1274-4b3e-a625-8f2e6d857bca" />

### Verify State Tracks All Resources

```bash
terraform state list
terraform show
```

<img width="937" height="515" alt="image" src="https://github.com/user-attachments/assets/26d73b48-6714-4a01-b1b0-450940940c95" />

---

## Terraform libvirt Code

### Project Directory and Provider Setup

```bash
mkdir ~/terraform-libvirt && cd ~/terraform-libvirt
```

Create `main-libvirt.tf` with the `terraform` block and `libvirt` provider (`uri = "qemu:///system"`).

> [SCREENSHOT: `cat main-libvirt.tf` showing `required_providers` + `provider "libvirt" {}`]

### student_name Variable

> [SCREENSHOT: variable block for `student_name` with validation]

### Network, Storage Pool, Volumes, Domain Resources

Build out `main-libvirt.tf` to include, in order:
- `libvirt_network` "lan" (`${var.student_name}-lan`, NAT forward, DHCP range)
- `libvirt_pool` "default" (`${var.student_name}-default`, with permissions block for AppArmor/QEMU access)
- `libvirt_volume` "ubuntu_base" (base cloud image, `create.content.url`)
- `libvirt_volume` "ubuntu_disk" (`${var.student_name}-ubuntu-server.qcow2`, `backing_store` pointing to base)
- `libvirt_domain` "ubuntu_server" (`${var.student_name}-ubuntu-server`, disks/interfaces/graphics)
- `variable "vm_memory"`, `variable "vm_vcpu"`
- `output` blocks for network name and VM name/IP

> [SCREENSHOT: full `main-libvirt.tf` contents showing all resources with `${var.student_name}-` prefix]

### AppArmor / QEMU Fix (if applicable)

If you hit "Permission denied" opening disk images:

```bash
sudo nano /etc/libvirt/qemu.conf   # set security_driver = "none"
sudo systemctl restart libvirtd
```

> [SCREENSHOT: qemu.conf change and/or the error before the fix]

### terraform init

```bash
terraform init
```

> [SCREENSHOT: successful init output, libvirt provider downloaded]

### terraform plan

```bash
terraform plan -var="student_name=<yourname>"
```

> [SCREENSHOT: plan output showing resources to be added]

### terraform apply

```bash
terraform apply -var="student_name=<yourname>"
```

> [SCREENSHOT: apply output, "Apply complete!", outputs shown]

### Verify VM Is Running with Correct Name/Network

```bash
virsh list --all
virsh net-list --all
virsh dominfo <studentname>-ubuntu-server
```

> [SCREENSHOT: `virsh list --all` showing running VM with correct prefixed name]
> [SCREENSHOT: `virsh net-list --all` showing the prefixed network]

### Verify State Tracks All Resources

```bash
terraform state list
terraform show
```

> [SCREENSHOT: `terraform state list` output listing network, pool, volumes, domain]

---

## Git Version Control

### Initialize Repository and .gitignore

```bash
cd ~/terraform-docker    # (repeat for terraform-libvirt, or use one combined repo)
git init
```

Create `.gitignore`:

```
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

> [SCREENSHOT: `.gitignore` contents]

### Commit .tf Files

```bash
git add *.tf .gitignore
git commit -m "Initial Terraform configuration"

terraform fmt
terraform validate

git add *.tf
git commit -m "Add Docker network and volume"   # example follow-up commit
```

> [SCREENSHOT: `git log --oneline` showing commit history]
> [SCREENSHOT: `git status` confirming `terraform.tfstate` and `.tfvars` are NOT tracked]

### Push to Remote (VM #3 or GitHub)

```bash
git remote add origin <remote-url>
git push -u origin main
```

> [SCREENSHOT: successful push output]
> [SCREENSHOT: remote repo (GitHub page or VM #3 bare repo listing) showing pushed files]

### Confirm State File Excluded from Repo

```bash
git ls-files
```

> [SCREENSHOT: `git ls-files` output — only `.tf`/`.gitignore` present, no `terraform.tfstate`]

---

## Destroy + Recreate (Demonstrating the IaC Lifecycle)

```bash
# Docker stack
terraform destroy -var="student_name=<yourname>"
docker ps -a
terraform apply -var="student_name=<yourname>"
docker ps

# libvirt stack
terraform destroy -var="student_name=<yourname>"
virsh list --all
terraform apply -var="student_name=<yourname>"
virsh list --all
```

> [SCREENSHOT: destroy output confirming resources removed]
> [SCREENSHOT: docker ps / virsh list --all showing resources gone]
> [SCREENSHOT: apply output recreating resources]
> [SCREENSHOT: docker ps / virsh list --all showing resources back and running]

---

## Reflection Questions

1. What did you like the most about this exercise?

*(your response)*

2. What did you like the least about this exercise?

*(your response)*

---

## Rubric Coverage Checklist

- [ ] `main.tf` (Docker): required_providers, provider, image, network, volume, container — all `${var.student_name}-` prefixed, port via variable, volume mounted, container verified running, `terraform state list` shown
- [ ] `main-libvirt.tf`: provider (qemu:///system), network w/ DHCP, pool w/ permissions, base volume, disk volume w/ backing_store, domain w/ disk/network/graphics — all prefixed, VM verified running via `virsh list --all`, `terraform state list` shown
- [ ] Git repo initialized, clean commit history, correct `.gitignore` (excludes state + tfvars + .terraform/), all `.tf` files committed with descriptive messages, pushed to remote with evidence
- [ ] Writing quality: proofread, correct terminology (Terraform, HCL, Docker, libvirt, KVM, IaC), clear headings, professional tone throughout