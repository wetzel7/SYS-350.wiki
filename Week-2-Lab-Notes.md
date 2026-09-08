192.168.3.212

# SYS-350 Module 1: Enterprise Virtualization — Lab Tasks

This page walks through every task from Module 1 on hypervisors, KVM, virt-install, snapshots, and Docker.

## Task 1: Verify KVM Kernel Module and CPU Support

Before doing anything else, confirm that the KVM kernel modules are present on the system.

```bash
lsmod | grep kvm
```

Next confirm that the processor itself exposes virtualization extensions.

```bash
grep -E 'vmx|svm' /proc/cpuinfo | head -5
```

If either command returns no output, virtualization support is either missing from the CPU or disabled in the BIOS/UEFI firmware.

## Task 2: Check Hardware Virtualization Support

Before installing KVM, verify that the CPU supports Intel VT-x or AMD-V and that the flags are visible to the operating system.

```bash
grep -c -E '(vmx|svm)' /proc/cpuinfo
```

The result should be a number greater than 0, corresponding to one match per CPU core or thread.

## Task 3: Install KVM on Ubuntu Server

Update the package index and install the full KVM toolchain, including libvirt, virt-manager, and Cockpit.

```bash
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines
```

Add the current user to the libvirt and kvm groups so that virsh commands can run without sudo.

```bash
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
```

Start and enable the libvirtd service.

```bash
sudo systemctl enable --now libvirtd
```

Confirm the installation by listing all defined virtual machines.

```bash
virsh list --all
```

## Task 4: Verify KVM Installation

Once KVM is installed, run kvm-ok to confirm that hardware acceleration is available.

```bash
kvm-ok
```

The expected output is that /dev/kvm exists and KVM acceleration can be used.

Confirm the kernel modules are still loaded.

```bash
lsmod | grep kvm
```

Run a full hardware validation pass to catch any missing dependencies.

```bash
sudo virt-host-validate
```

## Task 5: Create a Linux VM with virt-install

virt-install generates the libvirt XML definition for a new VM and launches the installation process in a single command.

```bash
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

Before taking a snapshot, shut down the VM.

Create a named, described snapshot of the VM's disk.

```bash
virsh snapshot-create-as --domain ubuntu-server --name "pre-upgrade" --description "Snapshot before system upgrade"
```

List all snapshots currently associated with the VM.

```bash
virsh snapshot-list ubuntu-server
```

If the upgrade fails, revert the VM back to the pre-upgrade snapshot.

```bash
virsh snapshot-revert ubuntu-server --snapshotname "pre-upgrade"
```

Once the snapshot is no longer needed, delete it to reclaim disk space.

```bash
virsh snapshot-delete ubuntu-server --snapshotname "pre-upgrade"
```

## Task 7: Essential Docker Commands

Install Docker and the Compose plugin.

```bash
sudo apt install docker.io docker-compose-v2
```

Pull the nginx image from the default registry.

```bash
docker pull nginx:latest
```

Run the container in detached mode with a port mapping and a read-only bind mount.

```bash
docker run -d --name web-server -p 8080:80 -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest
```

List running containers.

```bash
docker ps
```

List all containers, including stopped ones.

```bash
docker ps -a
```

Follow the container's logs in real time.

```bash
docker logs -f web-server
```

Open an interactive shell inside the running container.

```bash
docker exec -it web-server /bin/bash
```

Stop and remove the container once it's no longer needed.

```bash
docker stop web-server
docker rm web-server
```

Remove the underlying image.

```bash
docker rmi nginx:latest
```

## Task 8: Run a Multi-Container App with Docker Compose

This task assumes the three-tier docker-compose.yml file (web, app, and db services) has already been created in the working directory.

Start all services defined in the file in the background.

```bash
docker compose up -d
```

Check the status of each running service.

```bash
docker compose ps
```

Follow the combined logs of every service.

```bash
docker compose logs -f
```

Stop and remove all containers and networks created by the compose file.

```bash
docker compose down
```

Stop and remove everything, including named volumes.

```bash
docker compose down -v
```

1. What did you like the most about this exercise?

2. 1. What did you like the least about this exercise?

<img width="405" height="125" alt="image" src="https://github.com/user-attachments/assets/5afb686b-9c55-4a0c-93f1-7a8f04a76a36" />
<img width="1348" height="834" alt="image" src="https://github.com/user-attachments/assets/0d3170c6-4191-4787-80a3-21306392d4c7" />
