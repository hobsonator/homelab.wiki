# Proxmox

https://192.168.68.99:8006

Proxmox is an open‑source virtualization platform that lets you run virtual machines and Linux containers on a single server with an easy web interface.

Create a USB flash drive: https://pve.proxmox.com/wiki/Prepare_Installation_Media and boot your machine from the USB.

Post install, use the PVE Post Install scripts.

_This script provides options for managing Proxmox VE repositories, including disabling the Enterprise Repo, adding or correcting PVE sources, enabling the No-Subscription Repo, adding the test Repo, disabling the subscription nag, updating Proxmox VE, and rebooting the system._

https://community-scripts.org/scripts/post-pve-install?id=post-pve-install

## Wipe and Prepare the Disk in Proxmox

Before Proxmox can give a virtual disk to your Debian VM, it needs to claim the raw drive.

1. Log into your Proxmox Web UI.
2. Click on your Proxmox Node name in the left-hand column.
3. Expand the Disks menu in the center column.
4. Select your new, empty disk from the list
5. Click Wipe Disk at the top (this ensures no leftover partition tables cause issues).
6. Go to Disks -> Directory.
Click Create: Directory (or Create: ZFS), name it (e.g., local-data), and select your wiped disk.

# Tailscale

1. Create LXC
2. Go to Resource > Add Device Passthrough and add `/dev/net/tun`
3. Install curl

```
apk update && apk add curl
```

4. Setup port forwarding for subnet routing (run this on LXC)

```
echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' >> /etc/sysctl.conf
sysctl -p /etc/sysctl.conf
rc-update add sysctl boot
```

5. Install Tailscale

```
curl -fsSL https://tailscale.com/install.sh | sh
```

6. Start Tailscale

```
tailscale up --advertise-exit-node --advertise-routes=192.168.68.0/22
```

7. Approve in Tailscale console.

# AdGuard

http://192.168.68.100:3000 < Initial setup wizard port

http://192.168.68.100

AdGuard Home is an DNS-based open-source, self-hosted network-wide ad blocker.

_Use Alpine Linux since it has a faster creation time and minimal system resource usage._

https://community-scripts.org/scripts/adguard

# Proxy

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

http://192.168.68.102:9000< portainer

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