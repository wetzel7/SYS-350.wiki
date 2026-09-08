192.168.3.212

# SYS-350 Module 1: Enterprise Virtualization — Lab Tasks

This page walks through every hands-on task from the Module 1 slides on hypervisors, KVM, virt-install, snapshots, and Docker.

## Task 1: Verify KVM Kernel Module and CPU Support

Confirm that the KVM kernel modules are loaded and that the processor exposes virtualization extensions.

```bash
# Check if KVM modules are loaded
lsmod | grep kvm

# Check processor virtualization support
grep -E 'vmx|svm' /proc/cpuinfo | head -5
```

If either command returns no output, virtualization support is either missing from the CPU or disabled in the BIOS/UEFI firmware.

## Task 2: Check Hardware Virtualization Support

Before installing KVM, verify that the CPU supports Intel VT-x or AMD-V and that the flags are visible to the operating system.

```bash
# Check for virtualization support in CPU flags
grep -c -E '(vmx|svm)' /proc/cpuinfo
```

The result should be a number greater than 0, corresponding to one match per CPU core or thread.

## Task 3: Install KVM on Ubuntu Server

Install the KVM toolchain, add the current user to the required groups, enable the libvirtd service, and confirm the installation.

```bash
# Update package index and install KVM packages
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines

# Add your user to the libvirt group
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# Start and enable the libvirtd service
sudo systemctl enable --now libvirtd

# Verify installation
virsh list --all
```

## Task 4: Verify KVM Installation

Run a series of checks to confirm KVM is functioning correctly after installation.

```bash
# Check if KVM is available and hardware acceleration is possible
kvm-ok

# Verify kernel modules are loaded
lsmod | grep kvm

# Comprehensive hardware validation
sudo virt-host-validate
```

## Task 5: Create a Linux VM with virt-install

Use virt-install to generate the libvirt XML definition for a new VM and launch the installation process.

```bash
# Essential flags for virt-install
virt-install \
  --name vm-name \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/vm-name.qcow2,size=20 \
  --cdrom /path/to/install.iso \
  --os-variant ubuntu22.04 \
  --network bridge=virbr0 \
  --graphics vnc,listen=0.0.0.0 \
  --boot uefi
```

Always include format=qcow2 in the --disk option. Leaving it out defaults to raw format, which does not support snapshots.

## Task 6: Create a Snapshot Before an Upgrade

Before taking a snapshot, shut down the VM. Then create, list, revert, and delete a snapshot as needed.

```bash
# Create a snapshot of a running VM's disk
virsh snapshot-create-as --domain ubuntu-server --name "pre-upgrade" --description "Snapshot before system upgrade"

# List snapshots for a VM
virsh snapshot-list ubuntu-server

# Revert to a snapshot
virsh snapshot-revert ubuntu-server --snapshotname "pre-upgrade"

# Delete a snapshot
virsh snapshot-delete ubuntu-server --snapshotname "pre-upgrade"
```

## Task 7: Essential Docker Commands

Install Docker, pull an image, run a container, inspect it, and clean it up.

```bash
# Install Docker
sudo apt install docker.io docker-compose-v2

# Pull an image from a registry
docker pull nginx:latest

# Run a container (detached, with port mapping)
docker run -d --name web-server -p 8080:80 -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# View container logs
docker logs -f web-server

# Execute a command in a running container
docker exec -it web-server /bin/bash

# Stop and remove a container
docker stop web-server
docker rm web-server

# Remove an image
docker rmi nginx:latest
```

## Task 8: Run a Multi-Container App with Docker Compose

This task assumes the three-tier docker-compose.yml file (web, app, and db services) has already been created in the working directory.

```bash
# Start all services defined in docker-compose.yml
docker compose up -d

# View running services
docker compose ps

# View logs for all services
docker compose logs -f

# Stop and remove all services
docker compose down

# Stop and remove including volumes
docker compose down -v
```

> formatted with claude

1. What did you like the most about this exercise?
I enjoyed troubleshooting the cockpit page when it wasn't working and getting that up and running, as well as the focus on making sure we're aware of the environment we're working in. Seeing the actual server that machines run on in Freeman was very cool, as well as starting to make our own.

2. What did you like the least about this exercise?
I found some of it repetitive to things I've learned about previously but nothing majorly awful about the assignment

<img width="405" height="125" alt="image" src="https://github.com/user-attachments/assets/5afb686b-9c55-4a0c-93f1-7a8f04a76a36" />
<img width="1348" height="834" alt="image" src="https://github.com/user-attachments/assets/0d3170c6-4191-4787-80a3-21306392d4c7" />
