# SYS-350 Lab 01: Enterprise Virtualization 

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


## KVM VM Snapshots and Recovery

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


## Create and Run a Docker Container

Install Docker and pull an image.

```bash
sudo apt install docker.io docker-compose-v2
docker pull nginx:latest
```

<img width="874" height="289" alt="{B06BA56E-0FF8-4B20-A682-3206BF1D58EB}" src="https://github.com/user-attachments/assets/a61ab135-57ff-4635-8ad3-7b747479cb22" />

<img width="489" height="165" alt="{E250D42A-ED6C-4BC4-9DD9-0EC1D885165D}" src="https://github.com/user-attachments/assets/5fa89cdd-c5e0-4af3-8db5-4ad383912f42" />


Run the container with an explicit port mapping and a bind-mounted volume so both options are demonstrated.

```bash
docker run -d --name web-server -p 8080:80 -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest
```

<img width="873" height="69" alt="{396C7977-2BB5-4062-86C2-DC430D196D31}" src="https://github.com/user-attachments/assets/5508e8c2-69ed-4c31-8a57-3b249c9b4601" />

Verify the container is running with the correct port and volume configuration.

```bash
docker ps
```

<img width="960" height="67" alt="{9CAD00BB-688B-4B48-9300-0473EBF2E6F6}" src="https://github.com/user-attachments/assets/c8a4bf9a-5434-41c4-9f8e-7189a9d5636d" />


Confirm the container is actually serving content and stop it cleanly when finished.

```bash
curl http://localhost:8080
docker stop web-server
docker ps -a
```

<img width="944" height="319" alt="{3F6957F2-F812-4A66-ACDF-AA4EABEB8509}" src="https://github.com/user-attachments/assets/a469ee1a-7db8-4eca-b836-1150af2557fa" />

## Docker Snapshot and Recovery


```bash
docker exec -it web-server sh -c "echo lab-data > /usr/share/nginx/html/proof.txt"
docker exec -it web-server cat /usr/share/nginx/html/proof.txt
```

<img width="936" height="67" alt="{B453520B-A381-4C99-B138-13F87189882D}" src="https://github.com/user-attachments/assets/44a7aa3b-f0ca-4def-ab3c-ad98c358d8fe" />


Commit the running container's current state to a new image.

```bash
docker commit web-server web-server-backup:latest
docker images
```

<img width="763" height="172" alt="{183A8026-FC57-4CB4-BC8E-A9B7507F3462}" src="https://github.com/user-attachments/assets/0cf0774d-853c-4014-9524-6b36ad60e71c" />

Remove the original container entirely.

```bash
docker stop web-server
docker rm web-server
docker ps -a
```

<img width="846" height="138" alt="{4BBF1B9E-13AA-44C0-9E24-DC6F1FC4F727}" src="https://github.com/user-attachments/assets/e957ce98-5063-4a56-aa93-97673aa672f7" />

Recreate a new container from the backup image and confirm it is running.

```bash
docker run -d --name web-server-restored -p 8080:80 web-server-backup:latest
docker ps
```

<img width="943" height="123" alt="{A818D080-1981-42DD-A2B0-1DEDF186FE42}" src="https://github.com/user-attachments/assets/962c5361-0651-458e-84e2-3bcf502da188" />


Confirm the original data survived by reading the same file back from the restored container.

```bash
docker exec -it web-server-restored cat /usr/share/nginx/html/proof.txt
```

<img width="841" height="50" alt="{F335394B-EACD-4731-8922-C15AAD0763CD}" src="https://github.com/user-attachments/assets/85789cc3-1968-4b8c-a4ed-7283588d8994" />



1. What did you like the most about this exercise?
I enjoyed troubleshooting the cockpit page when it wasn't working and getting that up and running, as well as the focus on making sure we're aware of the environment we're working in. Seeing the actual server that machines run on in Freeman was very cool, as well as starting to make our own.

2. What did you like the least about this exercise?
I found some of it repetitive to things I've learned about previously but nothing majorly awful about the assignment