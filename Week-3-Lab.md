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

<img width="682" height="307" alt="image" src="https://github.com/user-attachments/assets/5d6ba44c-cf6c-4bef-869f-b04fdacfaa2c" />

### student_name Variable

<img width="719" height="182" alt="image" src="https://github.com/user-attachments/assets/45df6a3b-5a49-49a3-a825-fe166cd145a2" />

### Network, Storage Pool, Volumes, Domain Resources

Build out `main-libvirt.tf` to include, in order:
- `libvirt_network` "lan" (`${var.student_name}-lan`, NAT forward, DHCP range)
- `libvirt_pool` "default" (`${var.student_name}-default`, with permissions block for AppArmor/QEMU access)
- `libvirt_volume` "ubuntu_base" (base cloud image, `create.content.url`)
- `libvirt_volume` "ubuntu_disk" (`${var.student_name}-ubuntu-server.qcow2`, `backing_store` pointing to base)
- `libvirt_domain` "ubuntu_server" (`${var.student_name}-ubuntu-server`, disks/interfaces/graphics)
- `variable "vm_memory"`, `variable "vm_vcpu"`
- `output` blocks for network name and VM name/IP

<img width="929" height="920" alt="image" src="https://github.com/user-attachments/assets/57f27131-6e84-4f2a-a8f8-658eb828aff3" />

<img width="714" height="855" alt="image" src="https://github.com/user-attachments/assets/0ad9003c-9ec1-4f52-8f31-01577b782244" />


### AppArmor / QEMU Fix (if applicable)

If you hit "Permission denied" opening disk images:

```bash
sudo nano /etc/libvirt/qemu.conf   # set security_driver = "none"
sudo systemctl restart libvirtd
```


### terraform init

```bash
terraform init
```

<img width="786" height="495" alt="image" src="https://github.com/user-attachments/assets/c26b8c85-4bf0-4a8e-a4eb-eb898b0dbf58" />

### terraform plan

```bash
terraform plan -var="student_name=<yourname>"
```

<img width="926" height="1037" alt="image" src="https://github.com/user-attachments/assets/7ca74528-567c-4145-9c99-da65f4895a49" />

<img width="448" height="144" alt="image" src="https://github.com/user-attachments/assets/c87ab0c1-1e82-478c-a2b8-a713277301a9" />


### terraform apply

```bash
terraform apply -var="student_name=<yourname>"
```

<img width="912" height="367" alt="image" src="https://github.com/user-attachments/assets/c1f98c92-dff9-45fe-8d76-854a71bd38ea" />

### Verify VM Is Running with Correct Name/Network

```bash
virsh list --all
virsh net-list --all
virsh dominfo <studentname>-ubuntu-server
```

<img width="705" height="529" alt="image" src="https://github.com/user-attachments/assets/d407a9c9-b82d-4e37-99d9-97a76f14081a" />

### Verify State Tracks All Resources

```bash
terraform state list
terraform show
```

<img width="750" height="1059" alt="image" src="https://github.com/user-attachments/assets/ee0fd572-5621-428e-afe5-aea2384d9449" />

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

<img width="536" height="254" alt="image" src="https://github.com/user-attachments/assets/9c4108fa-00d3-40ad-8f98-db03738cb3d0" />

### Commit .tf Files

```bash
git add *.tf .gitignore
git commit -m "Initial Terraform configuration"

terraform fmt
terraform validate

git add *.tf
git commit -m "Add Docker network and volume"   # example follow-up commit
```

<img width="667" height="46" alt="image" src="https://github.com/user-attachments/assets/42d226b4-ea8c-4a4e-afc4-ee0e8771e315" />
<img width="769" height="144" alt="image" src="https://github.com/user-attachments/assets/65b8af57-4843-4234-b16a-f90750e6dce0" />

### Push to Remote (VM #3 or GitHub)

```bash
git remote add origin <remote-url>
git push -u origin main
```

<img width="618" height="192" alt="image" src="https://github.com/user-attachments/assets/f6a74ed0-faaf-4082-80b9-6c7fb3b031d5" />

<img width="686" height="339" alt="image" src="https://github.com/user-attachments/assets/178c1241-1b23-4c7c-a50d-675729c7074d" />

### Confirm State File Excluded from Repo

```bash
git ls-files
```

<img width="366" height="130" alt="image" src="https://github.com/user-attachments/assets/6e4f5900-c4c0-4b45-a44a-7c8e965661ac" />

---

## Reflection Questions

1. What did you like the most about this exercise?

I really enjoyed writing the config files for terraform, yaml formatting is one of the most satisfying in my opinion and having it work first try is really the best feeling

2. What did you like the least about this exercise?

I disliked the git portion, everytime I work with git it just seems to bug out so i spent a decent time troubleshooting that but in the end got it working

---
