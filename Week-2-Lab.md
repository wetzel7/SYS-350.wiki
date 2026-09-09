# SYS-350 Lab 01: Enterprise Virtualization (KVM & Docker)

This page documents each required task for Lab 01, including the exact commands used and the verification step that proves the task was completed successfully.

## Creating a KVM VM

Before installing KVM, confirm the CPU supports Intel VT-x or AMD-V.

```bash
grep -c -E '(vmx|svm)' /proc/cpuinfo
```
<img width="538" height="42" alt="image" src="https://github.com/user-attachments/assets/c1456edd-8793-4eb1-a65a-380bf7332a64" />

A result greater than 0 confirms virtualization is supported and enabled in firmware.

Install the KVM toolchain, add the current user to the required groups, and enable the libvirtd service.

```bash
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
sudo systemctl enable --now libvirtd
```
<img width="696" height="103" alt="image" src="https://github.com/user-attachments/assets/8586f7fb-da70-4590-95c4-78229a8c8eab" />

Confirm the installation and hardware acceleration before creating a VM.

```bash
virsh list --all
kvm-ok
sudo virt-host-validate
```

<img width="857" height="300" alt="image" src="https://github.com/user-attachments/assets/387ffeb0-cb51-41d6-a06d-6c26af9d27b9" />


Create the VM with virt-install, specifying qcow2 format so snapshots are supported later.

```bash
virt-install \
  --name ubuntu-server \
  --ram 4096 \
  --vcpus 4 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
  --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
  --os-variant ubuntu22.04 \
  --network bridge=virbr0 \
  --graphics vnc,listen=127.0.0.1,port=-1 \
  --boot uefi
```

<img width="725" height="198" alt="image" src="https://github.com/user-attachments/assets/351cf5fd-4d27-47ea-a8bd-59edc0d67dbe" />


Complete the OS installation through the VNC console or Cockpit, then log in to the guest to confirm it booted successfully.

<img width="568" height="578" alt="image" src="https://github.com/user-attachments/assets/46416213-7cf1-4f57-9249-39994c165c6f" />

>ubuntu server vm

## KVM VM Lifecycle Management


```bash
# List all VMs and statuses
virsh list --all

# Start ubuntu-server 
virsh start ubuntu-server

# Shutdown ubuntu server 
virsh shutdown ubuntu-server

# Suspend
virsh suspend ubuntu-server

# Resume
virsh resume ubuntu-server

# Force stop
virsh destroy ubuntu-server
```

Use `virsh shutdown` for a graceful stop whenever possible, and reserve `virsh destroy` only for a guest that is unresponsive, since it does not give the OS a chance to shut down cleanly.

<img width="667" height="677" alt="image" src="https://github.com/user-attachments/assets/bd6e95da-4d71-417e-b38b-d0b53ed8a123" />


## Task 3: KVM VM Snapshots and Recovery

Shut the VM down before taking a snapshot.

```bash
virsh shutdown ubuntu-server
virsh list --all
```

Create a named snapshot with a description.

```bash
virsh snapshot-create-as --domain ubuntu-server --name "pre-upgrade" --description "Snapshot before system upgrade"
```

List the snapshot to confirm it was created.

```bash
virsh snapshot-list ubuntu-server
```

Make a change to the VM to simulate an upgrade, such as creating a test file after booting it, then shut it down again and revert to the snapshot.

```bash
virsh shutdown ubuntu-server
virsh snapshot-revert ubuntu-server --snapshotname "pre-upgrade"
```

Start the VM back up and confirm the test change from step four is gone, proving the revert restored the correct earlier state.

```bash
virsh start ubuntu-server
```

<img width="884" height="368" alt="image" src="https://github.com/user-attachments/assets/9a7fea81-f88f-4501-87cc-12987e4e5032" />

<img width="794" height="203" alt="image" src="https://github.com/user-attachments/assets/40cee1e5-89c9-45d2-b539-81b547ad0094" />


## Task 4: Create and Run a Docker Container

Install Docker and pull an image.

```bash
sudo apt install docker.io docker-compose-v2
docker pull nginx:latest
```

Run the container with an explicit port mapping and a bind-mounted volume so both options are demonstrated.

```bash
docker run -d --name web-server -p 8080:80 -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest
```

Verify the container is running with the correct port and volume configuration.

```bash
docker ps
```

Confirm the container is actually serving content and stop it cleanly when finished.

```bash
curl http://localhost:8080
docker stop web-server
docker ps -a
```

### Screenshot: Running Container With Ports and Volume Verified

Capture a screenshot of `docker ps` showing the container's status, the `8080->80` port mapping, and the mounted volume path, ideally alongside the `curl` output confirming the container actually responds.

![Screenshot of docker ps showing correct port mapping and volume, plus a successful curl response](images/task4-container-verified.png)

## Task 5: Docker Snapshot and Recovery

Start from the running container created in Task 4, or start a fresh one, and create a file inside it to represent data that must survive the backup and restore process.

```bash
docker exec -it web-server sh -c "echo lab-data > /usr/share/nginx/html/proof.txt"
docker exec -it web-server cat /usr/share/nginx/html/proof.txt
```

Commit the running container's current state to a new image.

```bash
docker commit web-server web-server-backup:latest
docker images
```

Remove the original container entirely.

```bash
docker stop web-server
docker rm web-server
docker ps -a
```

Recreate a new container from the backup image and confirm it is running.

```bash
docker run -d --name web-server-restored -p 8080:80 web-server-backup:latest
docker ps
```

Confirm the original data survived by reading the same file back from the restored container.

```bash
docker exec -it web-server-restored cat /usr/share/nginx/html/proof.txt
```

### Screenshot: Restored Container With Data Confirmed Intact

Capture a screenshot showing the original container removed, the restored container running under a new name in `docker ps`, and the `cat` output proving `proof.txt` survived the commit-and-recreate process unchanged.

![Screenshot of the restored container running with the original proof.txt file confirmed intact](images/task5-recovery-confirmed.png)