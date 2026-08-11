# Proxmox

https://192.168.68.91:8006

Proxmox is an open‑source virtualization platform that lets you run virtual machines and Linux containers on a single server with an easy web interface.

Create a USB flash drive: https://pve.proxmox.com/wiki/Prepare_Installation_Media and boot your machine from the USB.

Post install, use the PVE Post Install scripts.

_This script provides options for managing Proxmox VE repositories, including disabling the Enterprise Repo, adding or correcting PVE sources, enabling the No-Subscription Repo, adding the test Repo, disabling the subscription nag, updating Proxmox VE, and rebooting the system._

https://community-scripts.org/scripts/post-pve-install?id=post-pve-install


# Tailscale

1. Create LXC
2. Go to Resource > Add Device Passthrough and add `/dev/net/tun`

To prevent performance bottlenecks and ensure advanced networking features work properly, specific system configurations must be adjusted prior to completing the Tailscale setup.

## 1. Kernel Optimization & Prerequisites

### Enable IP Forwarding
By default, Linux disables packet forwarding between interfaces. This must be enabled for subnet routing and exit nodes to function properly.

Run the following commands to create a persistent sysctl configuration file and apply the changes immediately:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

#### Optimize UDP GRO Forwarding
To improve UDP packet throughput capability, configure Generic Receive Offload (GRO) on your primary network interface (e.g., `eth0`). 

First, install the network utility tool:

```bash
sudo apt install ethtool -y
```

Next, create a persistent systemd one-shot service to maintain this configuration across system reboots:

```bash
sudo nano /etc/systemd/system/tailscale-udp-gro.service
```

Paste the following service configuration file:

```ini
[Unit]
Description=Fix UDP GRO forwarding for Tailscale
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ethtool -K eth0 rx-udp-gro-forwarding on rx-gro-list off

[Install]
WantedBy=multi-user.target
```

Reload systemd daemon components, register the configuration, and start the service instance:

```bash
sudo systemctl daemon-reload
sudo systemctl enable tailscale-udp-gro.service
sudo systemctl start tailscale-udp-gro.service
```

Verify that the systemd service successfully completed its task:

```bash
sudo systemctl status tailscale-udp-gro.service
```

## 2. Installation

Deploy the Tailscale daemon utilizing the official automated installation pipeline script:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## 3. Initialization & Subnet Routing

Initialize the service instance by authenticating the node, advertising it as an network exit node, and exposing the specified local subnet boundaries:

```bash
sudo tailscale up --advertise-exit-node --advertise-routes=192.168.68.0/22
```

*Note: Verify that your primary network adapter interface identifier corresponds exactly with `eth0` in the systemd section, and modify the target network notation parameter `192.168.68.0/22` to match your environment's layout.*

# AdGuard

http://192.168.68.100:3000 < Initial setup wizard port

http://192.168.68.100

AdGuard Home is an DNS-based open-source, self-hosted network-wide ad blocker.

_Use Alpine Linux since it has a faster creation time and minimal system resource usage._

https://community-scripts.org/scripts/adguard

# Proxy

http://192.168.68.101:9000 < Portainer

http://192.168.68.101:81 < Nginx Proxy Manager

http://192.168.68.101:3080 < Fail2Ban-UI

http://192.168.68.101:80 < Nginx Proxy Manager (http)

http://192.168.68.101:443 < Nginx Proxy Manager (https)

Build a Docker VM (Debian 13)

_Docker is a platform that runs applications inside lightweight, isolated containers so they work_

https://community-scripts.org/scripts/docker-vm

Change the root password

```
passwd
```

Create a non root user with sudo privileges

1. Create the user

```
adduser newusername
```

2. Grant sudo access

```
usermod -aG sudo newusername
```

3. Add your user to the Docker group:

```
sudo usermod -aG docker newusername
```

4. Active the group changes

```
newgrp docker
```

## Create network shares

_To share files between a Debian 13 system and Windows, you will use Samba._

1. Install Samba on Debian

```
sudo apt update && sudo apt install samba -y
```

2. Create the Shared Directory

```
sudo mkdir -p /opt/docker
```

3. Create a Samba User

```
sudo smbpasswd -a newusername
```

4. Set Proper Permissions

```
sudo chown -R newusername:newusername /opt/docker
```

5. Create a backup of the default configuration

```
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.$(date +%Y%m%d-%H%M%S)
```

6. Configure the Samba Configuration File

```
sudo nano /etc/samba/smb.conf
```

```
[global]
   server string = Proxy
   workgroup = WORKGROUP
   security = user
   map to guest = Bad User
   name resolve order = bcast host
   hosts allow = 192.168.0.0/16 10.0.0.0/8 172.16.0.0/12
   hosts deny = 0.0.0.0/0

[docker]
   path = /opt/docker
   force user = newusername
   force group = newusername
   create mask = 0774
   force create mode = 0774
   directory mask = 0775
   force directory mode = 0775
   browseable = yes
   writable = yes
   read only = no
   guest ok = no
```

```
sudo systemctl restart samba
```

7. Validate that your configuration is error-free by running

```
testparm
```

8. Enable Network Discovery on Windows

```
sudo apt update && sudo apt install wsdd2 -y
```

9. Start and Enable the Service

```
sudo systemctl enable --now wsdd2
```

# Fail2ban

npm-fallback

filter
```
[Definition]

failregex = \[Client <HOST>\]
```
jail
```
[npm-fallback]

enabled  = true
port     = http,https
logpath  = /var/log/npm/fallback_http_access.log

maxretry = 1
findtime = 30m
bantime  = -1

ignoreip = 192.168.68.0/22 202.128.113.232
```

npm-jellyfin

filter
```
[Definition]

# Matches specified 4xx/5xx HTTP errors, and extracts the client IP
failregex = ^.*?- (?:400|401|403|404|405|499|502|503|504) (?:400|401|403|404|405|499|502|503|504) -.*?\[Client <HOST>\]
```
jail
```
[npm-jellyfin]

enabled  = true
port     = http,https
logpath  = /var/log/npm/proxy-host-6_access.log

maxretry = 5
findtime = 30m
bantime  = -1

ignoreip = 192.168.68.0/22 202.128.113.232
```

# Media

http://192.168.68.102:9001 < portainer agent

http://192.168.68.102:8096 < jellyfin

http://192.168.68.102:8080 < qbittorrent

http://192.168.68.102:9696 < prowlarr

http://192.168.68.102:3001 < gluetun-webui

http://192.168.68.102:8989 < sonarr

http://192.168.68.102:7878 < radarr

http://192.168.68.102:5055 < seerr

http://192.168.68.102:8097 < jellystat

Build a Docker VM (Debian 13)

https://community-scripts.org/scripts/docker-vm

Change the root password

```
passwd
```

Create a non root user with sudo privileges

1. Create the user

```
adduser newusername
```

2. Grant sudo access

```
usermod -aG sudo newusername
```

3. Add your user to the Docker group:

```
sudo usermod -aG docker newusername
```

4. Active the group changes

```
newgrp docker
```

## Add the Disk to your VM

Now that Proxmox owns the storage pool, you can allocate space to the VM.

1. Click on your VM in the left sidebar.
2. Go to the Hardware tab in the center column.
3. Click Add -> Hard Disk.
4. Set the Storage dropdown to the new pool you just created (e.g., local-data).
5. Set the Disk size to whatever capacity you want to give this VM.
6. Leave the rest as default and click Add.

## Format and Mount the Disk

Log into your VM via SSH or the Proxmox Console. The VM will see the new disk, but it needs a filesystem before you can use it.

1. Find the disk name (it will usually be sdb or vdb if it's a secondary drive)

```
lsblk
```

2. Format the disk with the standard Linux ext4 filesystem (replace sdb with your actual drive name from the previous step)

```
sudo mkfs.ext4 /dev/sdb
```

3. Create a target folder where you want this storage to appear (e.g., /mnt/data)

```
sudo mkdir -p /mnt/data
```

4. Get the disk's unique ID (UUID) to ensure it mounts safely on every boot

```
sudo blkid /dev/sdb
```

5. Configure permanent mounting by opening the filesystem table

```
sudo nano /etc/fstab
```

```
UUID=848febb2-4963-4358-a4f5-d9f33e05dd9b /mnt/data ext4 defaults 0 2
```

`UUID=`Tells the system exactly which storage partition to look for.

`/mnt/data` The folder destination where the drive contents will appear.

`ext4`:The filesystem type you used when formatting the drive.

`defaults` Applies standard read/write permissions and boot settings.

`0` Disables the old Dump backup utility.

`2` Tells the system to check this drive for errors after the root drive during boot.


6. Test the mount to ensure there are no syntax errors in your file

```
sudo mount -a
```

## Create network shares

_To share files between a Debian 13 system and Windows, you will use Samba._

1. Install Samba on Debian

```
sudo apt update && sudo apt install samba -y
```

2. Create the Shared Directory

```
sudo mkdir -p /opt/docker
```

3. Create a Samba User

```
sudo smbpasswd -a newusername
```

4. Set Proper Permissions

```
sudo chown -R newusername:newusername /opt/docker
sudo chown -R newusername:newusername /mnt/data
```

5. Create a backup of the default configuration

```
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.$(date +%Y%m%d-%H%M%S)
```

6. Configure the Samba Configuration File

```
sudo nano /etc/samba/smb.conf
```

```
[global]
   server string = Media
   workgroup = WORKGROUP
   security = user
   map to guest = Bad User
   name resolve order = bcast host
   hosts allow = 192.168.0.0/16 10.0.0.0/8 172.16.0.0/12
   hosts deny = 0.0.0.0/0

[data]
   path = /mnt/data
   force user = newusername
   force group = newusername
   create mask = 0774
   force create mode = 0774
   directory mask = 0775
   force directory mode = 0775
   browseable = yes
   writable = yes
   read only = no
   guest ok = no

[docker]
   path = /opt/docker
   force user = newusername
   force group = newusername
   create mask = 0774
   force create mode = 0774
   directory mask = 0775
   force directory mode = 0775
   browseable = yes
   writable = yes
   read only = no
   guest ok = no
```

```
sudo systemctl restart samba
```

7. Validate that your configuration is error-free by running

```
testparm
```

8. Enable Network Discovery on Windows

```
sudo apt update && sudo apt install wsdd2 -y
```

9. Start and Enable the Service

```
sudo systemctl enable --now wsdd2
```

# Shared Storage Setup (LVM-Thin & NFS)

This guide covers creating a thin-provisioned storage volume on the Proxmox VE host, exporting it via NFS, and mounting it persistently on a client virtual machine or container.

## 1. Host Configuration (Proxmox VE)

Run these steps on the PVE host machine to provision the block storage and initialize the NFS kernel server export daemon.

### Provision LVM-Thin Volume
Create a 1TB thin-provisioned logical volume, format it with the Ext4 file system, and configure a persistent local mount point:

```bash
# Create the 1000GB thin volume inside the existing hdd-thin pool
lvcreate -V 1000G --thinpool hdd-thin -n media hdd-thin

# Format the newly created logical block volume
mkfs.ext4 /dev/hdd-thin/media

# Build target mount directory and attach the storage boundary
mkdir -p /mnt/media
mount /dev/hdd-thin/media /mnt/media

# Append entry to fstab file to ensure persistent local mounting across reboots
echo "/dev/hdd-thin/media /mnt/media ext4 defaults 0 2" >> /etc/fstab
```

### Install and Configure NFS Share
Install the network file system kernel components and explicitly allow the designated client IP address access permissions:

```bash
# Refresh system repositories and pull down the nfs server application packages
apt update && apt install nfs-kernel-server -y

# Open the network share configuration file
nano /etc/exports
```

Append the export configuration rules line detailing the path map and client constraints:

```text
/mnt/media 192.168.68.102(rw,sync,no_subtree_check,no_root_squash)
```

Apply the modifications, launch the server instance process, and run a localized validation check:

```bash
# Reload the export definitions configuration layout structure tables
exportfs -rav

# Register and force-start the system daemon initialization processes
systemctl enable --now nfs-server

# Verify the network directory paths are correctly exported locally
showmount -e localhost
```

## 2. Client Configuration

Execute these target procedures inside the recipient workspace terminal framework configuration context (IP: `192.168.68.102`) to consume the remote network storage export.

### Prepare & Mount Storage Target
Install the baseline communication client structures, mapping coordinates, and establish initial network drive connections:

```bash
# Synchronize indices and pull down basic cluster utilities
apt update && apt install nfs-common -y

# Perform a quick manual runtime attachment validation test
mount -t nfs -o rw 192.168.68.91:/mnt/media /mnt/data
```

### Configure Persistent Automount
Update the system mount profiles configuration layout file mapping to handle robust connection losses or early boot sequencing gracefully:

```bash
nano /etc/fstab
```

Append the network storage attachment profile definition block entry rule syntax:

```text
192.168.68.91:/mnt/media /mnt/data nfs rw,nofail,x-systemd.automount,_netdev 0 0
```

Verify everything attaches correctly without raising storage execution error flags:

```bash
# Flush mount targets tracking records to verify the automated layout structures link cleanly
mount -a
```

# GPU Monitoring & NVIDIA Driver Deployment

This guide outlines how to monitor integrated Intel graphics, install proprietary NVIDIA drivers on a Debian Trixie environment, configure the NVIDIA Container Toolkit for container workloads, and install system monitoring tools.

## 1. Intel GPU Monitoring

If your system uses an integrated Intel processor graphics chip, utilize the following diagnostic utilities to observe engine utilization in real time.

```bash
# Install the core diagnostic utility package
apt install intel-gpu-tools -y

# Launch the real-time engine utilization top monitor
intel_gpu_top
```
## 2. NVIDIA Driver Installation (Debian Trixie)

Follow these procedures to map the correct repositories, pull the kernel headers match matching your running kernel version, and compile the native proprietary kernel modules.

### System Preparation & Repository Setup
Ensure your package manager targets the required non-free tracking branches:

```bash
# Dynamic installation of matching kernel development source headers
apt install linux-headers-$(uname -r) -y

# Modify the repository sources layout map file
nano /etc/apt/sources.list
```

Verify or append the following configurations to ensure `contrib`, `non-free`, and `non-free-firmware` tracking flags are explicitly active for Trixie:

```text
deb http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security/ trixie-security contrib non-free main non-free-firmware
deb http://deb.debian.org/debian/ trixie-updates non-free-firmware non-free contrib main
```

### Driver Verification & Assembly
Query the hardware profiles to download and track the matching driver stack modules via Dynamic Kernel Module Support (DKMS):

```bash
# Update repository package metadata files definitions
apt update

# Deploy the hardware diagnostic detector script helper tool
apt install nvidia-detect -y

# Execute hardware trace diagnostic check to confirm matching package paths
nvidia-detect

# Deploy the primary proprietary graphics driver structure framework
apt install nvidia-driver -y

# Verify that the kernel drivers successfully registered and built against DKMS
dkms status

# Complete system reboot to initialize target graphics devices
reboot
```

After rebooting, check that the operating system interfaces with the hardware accelerator components properly:

```bash
nvidia-smi
```

## 3. NVIDIA Container Toolkit Deployment

Configure your host engine to pass physical NVIDIA graphics pipeline resources down into active container layers using pinned runtime dependency variants.

### GPG Keyrings & Custom Package Source Profiles
Incorporate the official secure distribution signatures to build direct application mapping indices:

```bash
# Ensure basic fetching dependencies exist locally
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
   ca-certificates \
   curl \
   gnupg2

# Construct the verified binary repository configuration path profile
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Synchronize your package manager with the newly added repository sources
sudo apt-get update
```

### Targeted Toolkit Version Installation
Explicitly declare and lock down the runtime toolkit dependencies using the exact environment version definition argument (`1.19.1-1`):

```bash
# Define target system version parameter argument
export NVIDIA_CONTAINER_TOOLKIT_VERSION=1.19.1-1

# Deploy matching version-locked dependencies simultaneously
sudo apt-get install -y \
    nvidia-container-toolkit=\${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    nvidia-container-toolkit-base=\${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    libnvidia-container-tools=\${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    libnvidia-container1=\${NVIDIA_CONTAINER_TOOLKIT_VERSION}
```

## 4. General System Monitoring

Install an interactive process viewer to monitor CPU, memory, and running tasks alongside your GPU monitoring tools.

```bash
# Deploy the advanced interactive visual process status tracker tool
apt install htop -y

# Launch the system resource console viewer
htop
```
