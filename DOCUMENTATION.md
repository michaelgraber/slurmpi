# SlurmPI Documentation
## Introduction
The original Project was setup for the subject Computer Science (cds-205) HS24 of the Study [BSc Computational and Data Science](https://fhgr.ch/cds) of University of Applied Sciences of the Grisons (FHGR).

# Table of contents
1. [Introduction](#introduction)
2. [Raspberry Pi Preparation](#raspberry-pi-preparation)
   1. [Distribution](#distribution)
   2. [Hardware Limitations](#hardware-limitations)
   3. [Architecture](#architecture)
   4. [Inventory](#inventory)
   5. [cds-cs-control-plan](#cds-cs-control-plan)
   6. [cds-cs-storage-node](#cds-cs-storage-node)
   7. [cds-cs-worker-node](#cds-cs-worker-node)
3. [Benchmarking](#benchmarking)
   1. [Benchmark Resources](#benchmark-resources)
   2. [HPL](#hpl)
   3. [The Benchmark](#the-benchmark)

## Raspberry Pi Preparation
### Distribution
The used Distribution is Debian bookworm (Debian 12) OS Lite 64-bit.
Without Desktop Environment and only the Basic Package.

### Hardware Limitations
An Acer Predator Connect X5 was used as 5G Router.
This Router has several Limitations.
- It's impossible, to set a Static IP to the Raspberry.
- You can't see correct the Number of Clients in the Dashboard and you can't in the LAN Status Register. So, you have to Scan the Network for finding out the DHCP IP Address.

After every try to set a Static IP, the Host was Unreachable because there were no Desktop Environment.
So, the only way to get access was to overwrite the SD Card.
After overwriting the system, I have to remove the old fingerprint on my Client:
```shell
ssh-keygen -f '/home/gra/.ssh/known_hosts' -R 'cds-cs-control-plan'
```

Scan all Addresses in the Network:
```shell
sudo apt-get install nmap
gra@gra-lurface-pro-4-v2:~$ nmap -sn 192.168.76.0/24
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-11-17 17:00 CET
Nmap scan report for acerconnect.com (192.168.76.1)
Host is up (0.0073s latency).
Nmap scan report for cds-cs-storage-node.lan (192.168.76.51)
Host is up (0.0027s latency).
Nmap scan report for cds-cs-control-plan.lan (192.168.76.106)
Host is up (0.0036s latency).
Nmap scan report for gra-lurface-pro-4-v2.lan (192.168.76.130)
Host is up (0.00018s latency).
Nmap scan report for cds-cs-worker-node.lan (192.168.76.151)
Host is up (0.0016s latency).
Nmap done: 256 IP addresses (5 hosts up) scanned in 2.21 seconds

```
![devices.png](docs/images/devices.png)

### Architecture
The cluster contains a Storage Node, a Worker Node and a Control Plan which also can be used as Worker Node.
The Storage Node uses a 128GB USB Stick as Storage and shares its storage with NFS to the Cluster.
![architecture.png](docs/images/architecture.png)

The physical cluster was setup with a Router which allows to use a SIM Card or existing WLAN for Internet access and prepares the internal network, a Switch, a Power Supply and the three Raspberry Pi 4B Nodes.
![the_cluster.jpg](docs/images/the_cluster.jpg)

### Inventory
| type        | hostname            | ip                | owner          | username |
|-------------|---------------------|-------------------|----------------|----------|
| switch      |                     |                   | Michael Graber |          |
| server      | cds-cs-control-plan | 192.168.76.106/24 | Michael Graber | gra      |
| server      | cds-cs-storage-node | 192.168.76.51/24 | Michael Graber | gra      |
| router      |                     | 192.168.76.1/24   | Michael Graber |          |
| server      | cds-cs-worker-node  | 192.168.76.151/24 | FHGR           | gra      |

### cds-cs-control-plan
#### Imaging
Set the Hostname, Username and Password, Timezone and Keyboard Layout.
![cds-cs-control-plan_general.png](docs/images/cds-cs-control-plan_general.png)
Activate SSH Service:
![cds-cs-control-plan_services.png](docs/images/cds-cs-control-plan_services.png)
Unfortunately, there are no other Services available by the Imager.
![cds-cs-control-plan_options.png](docs/images/cds-cs-control-plan_options.png)
Use the Default.

#### Prerequisites
```shell
nano /etc/hosts

192.168.76.106 cds-cs-control-plan cds-cs-control-plan.lan
192.168.76.51 cds-cs-storage-node cds-cs-storage-node.lan
192.168.76.151 cds-cs-worker-node cds-cs-worker-node.lan
```

#### NFS-Client
```shell
# Create Directories
sudo mkdir -p /home /nfs

sudo bash -c "cat >> /etc/fstab << EOF
cds-cs-storage-node:/home /home nfs defaults 0 0
cds-cs-storage-node:/nfs /nfs nfs defaults 0 0
EOF"

mount -a
systemctl daemon-reload

root@cds-cs-control-plan:~# sudo mount -av
/proc                    : already mounted
/boot/firmware           : already mounted
/                        : ignored
/home                    : already mounted
/nfs                     : already mounted

```
#### Prepare for Slurm
```shell
sudo apt install libpmix-dev libpam-dev libmariadb-dev \
  libmunge-dev libdbus-1-dev munge
```

Making from source
```shell
sudo mkdir /opt/slurm && cd /opt/slurm
sudo wget https://github.com/SchedMD/slurm/archive/refs/tags/slurm-23-11-6-1.tar.gz
sudo tar -xf slurm-23-11-6-1.tar.gz
```

```shell
sudo mkdir /opt/slurm && cd /opt/slurm
sudo wget https://github.com/SchedMD/slurm/archive/refs/tags/slurm-24-05-4-1.tar.gz
sudo tar -xf slurm-24-05-4-1.tar.gz

cd slurm-slurm-24-05-4-1

sudo ./configure \
  --prefix=/opt/slurm/build \
  --sysconfdir=/etc/slurm \
  --enable-pam \
  --with-pam_dir=/lib/aarch64-linux-gnu/security/ \
  --without-shared-libslurm \
  --with-pmix
sudo make 
sudo make contrib
sudo make install
```
Build Debian Package
```shell
sudo apt install ruby-dev 
sudo gem install fpm

sudo fpm -s dir -t deb -v 1.0 -n slurm-23.11 --prefix=/usr -C /opt/slurm/build .
Created package {:path=>"slurm-23.11_1.0_arm64.deb"}

sudo fpm -s dir -t deb -v 1.0 -n slurm-24.05 --prefix=/usr -C /opt/slurm/build . Created package {:path=>"slurm-24_05_4_1_arm64.deb"}

sudo dpkg -i slurm-23.11_1.0_arm64.deb
Preparing to unpack slurm-23.11_1.0_arm64.deb ...
Unpacking slurm-23.11 (1.0) over (1.0) ...
Setting up slurm-23.11 (1.0) ...
Processing triggers for man-db (2.11.2-2) ...

find / -name slurm-24.05_4.1_arm64.deb

root@cds-cs-control-plan:/opt/slurm/slurm-slurm-24-05-4-1# sudo dpkg -i slurm24.05_1.0_arm64.deb 
Selecting previously unselected package slurm24.05.
(Reading database ... 73784 files and directories currently installed.)
Preparing to unpack slurm24.05_1.0_arm64.deb ...
Unpacking slurm24.05 (1.0) ...
Setting up slurm24.05 (1.0) ...
Processing triggers for man-db (2.11.2-2) ...

sudo adduser --system --group -uid 151 slurm

sudo mkdir -p /etc/slurm /var/spool/slurm/ctld /var/spool/slurm/d /var/log/slurm
sudo chown slurm: /var/spool/slurm/ctld /var/spool/slurm/d /var/log/slurm
```
### Install MariaDB and Config Slurm
```shell
# Install MariaDB
sudo apt install mariadb-server
sudo mysql -u root
```
Create Database and Grant Permissions
```sql
create database slurm_acct_db;
create user 'slurm'@'localhost';
set password for 'slurm'@'localhost' = password('<password>');
grant usage on *.* to 'slurm'@'localhost';
grant all privileges on slurm_acct_db.* to 'slurm'@'localhost';
flush privileges;
exit
```

```shell
sudo bash -c "cat > /etc/slurm/slurmdbd.conf << EOF
# Authentication info
AuthType=auth/munge

# slurmDBD info
DbdAddr=localhost
DbdHost=localhost
SlurmUser=slurm
DebugLevel=3
LogFile=/var/log/slurm/slurmdbd.log
PidFile=/run/slurmdbd.pid
PluginDir=/usr/lib/slurm

# Database info
StorageType=accounting_storage/mysql
StorageUser=slurm
StoragePass=<password>
StorageLoc=slurm_acct_db
EOF"

sudo chmod 600 /etc/slurm/slurmdbd.conf
sudo chown slurm: /etc/slurm/slurmdbd.conf

sudo bash -c "cat > /etc/systemd/system/slurmdbd.service << EOF
[Unit]
Description=Slurm DBD accounting daemon
After=network.target munge.service
ConditionPathExists=/etc/slurm/slurmdbd.conf

[Service]
Type=forking
EnvironmentFile=-/etc/sysconfig/slurmdbd
ExecStart=/usr/sbin/slurmdbd $SLURMDBD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/run/slurmdbd.pid

[Install]
WantedBy=multi-user.target
EOF"

sudo systemctl enable slurmdbd.service
sudo systemctl start slurmdbd.service

root@cds-cs-control-plan:/opt/slurm/slurm-slurm-24-05-4-1# sudo systemctl | grep slurmdbd
  slurmdbd.service                                                                                  loaded active running   Slurm DBD accounting daemon

```
#### Create Slurm controller daemon
Be aware on your Hostnames!
You can't Run the Control-Plan as Worker Node, if the 
```shell
sudo bash -c "cat > /etc/slurm/slurm.conf << EOF
ClusterName=raspi-hpc-cluster
ControlMachine=cds-cs-control-plan
SlurmUser=slurm
AuthType=auth/munge
StateSaveLocation=/var/spool/slurm/ctld
SlurmdSpoolDir=/var/spool/slurm/d
SwitchType=switch/none
MpiDefault=pmi2
SlurmctldPidFile=/run/slurmctld.pid
SlurmdPidFile=/run/slurmd.pid
ProctrackType=proctrack/cgroup
PluginDir=/usr/lib/slurm
ReturnToService=1
TaskPlugin=task/cgroup

# SCHEDULING
SchedulerType=sched/backfill
SelectTypeParameters=CR_Core_Memory,CR_CORE_DEFAULT_DIST_BLOCK,CR_ONE_TASK_PER_CORE

# LOGGING
SlurmctldDebug=3
SlurmctldLogFile=/var/log/slurm/slurmctld.log
SlurmdDebug=3
SlurmdLogFile=/var/log/slurm/slurmd.log
JobCompType=jobcomp/none

# ACCOUNTING
JobAcctGatherType=jobacct_gather/cgroup
AccountingStorageTRES=gres/gpu
DebugFlags=CPU_Bind,gres
AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageHost=localhost
AccountingStoragePass=/run/munge/munge.socket.2
AccountingStorageUser=slurm
AccountingStorageEnforce=limits

# COMPUTE NODES
NodeName=cds-cs-control-plan CPUs=4 Sockets=1 CoresPerSocket=4 ThreadsPerCore=1 RealMemory=1800 State=idle
NodeName=cds-cs-worker-node CPUs=4 Sockets=1 CoresPerSocket=4 ThreadsPerCore=1 RealMemory=1800 State=idle

# PARTITIONNS
PartitionName=batch Nodes=cds-cs-control-plan,cds-cs-worker-node Default=YES State=UP DefaultTime=1-00:00:00 DefMemPerCPU=200 MaxTime=30-00:00:00 DefCpuPerGPU=1
EOF"

sudo bash -c "cat > /etc/systemd/system/slurmctld.service << EOF
[Unit]
Description=Slurm controller daemon
After=network.target munge.service
ConditionPathExists=/etc/slurm/slurm.conf

[Service]
Type=forking
EnvironmentFile=-/etc/sysconfig/slurmctld
ExecStart=/usr/sbin/slurmctld $SLURMCTLD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/run/slurmctld.pid

[Install]
WantedBy=multi-user.target
EOF"

sudo systemctl enable slurmctld.service
sudo systemctl start slurmctld.service
sudo systemctl | grep slurmctld
```
#### Control Plan as Worker Node
Like Kubernetes, you can use the Control Plan as Worker Node.
So, you have a little bit more Resources on your Cluster.
```shell
sudo bash -c "cat > /etc/slurm/cgroup.conf << EOF
ConstrainCores=yes 
ConstrainDevices=yes
ConstrainRAMSpace=yes
EOF"
sudo bash -c "cat > /etc/slurm/cgroup_allowed_devices_file.conf << EOF
/dev/null
/dev/urandom
/dev/zero
/dev/sda*
/dev/cpu/*/*
/dev/pts/*
/dev/nvidia*
EOF"
sudo bash -c "cat > /etc/systemd/system/slurmd.service << EOF
[Unit]
Description=Slurm node daemon
After=network.target munge.service
ConditionPathExists=/etc/slurm/slurm.conf

[Service]
Type=forking
EnvironmentFile=-/etc/sysconfig/slurmd
ExecStart=/usr/sbin/slurmd -d /usr/sbin/slurmstepd $SLURMD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/run/slurmd.pid
KillMode=process
LimitNOFILE=51200
LimitMEMLOCK=infinity
LimitSTACK=infinity
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF"

sudo systemctl enable slurmd.service
sudo systemctl start slurmd.service
sudo systemctl | grep slurmd
```

### cds-cs-storage-node
#### Imaging
Imaging of the Storage Node is the same as for the Control Plan.
#### Prerequisites
```shell
nano /etc/hosts

192.168.76.106 cds-cs-control-plan cds-cs-control-plan.lan
192.168.76.51 cds-cs-storage-node cds-cs-storage-node.lan
192.168.76.151 cds-cs-worker-node cds-cs-worker-node.lan
```
```shell
nano /boot/firmware/cmdline.txt
# Add following to the End
cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1
# Update and Upgrade
sudo apt update && sudo apt upgrade
```

### NFS-Server
```shell
# Check media
root@cds-cs-storage-node:~# df -h /media/
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk0p2   15G  1.9G   12G  15% /

sudo apt install nfs-kernel-server

#sudo mkdir -p /media /media/nfs
sudo mkdir -p /media /media/nfs

#sudo bash -c "cat >> /etc/exports << EOF
#/home  *(rw,sync,no_root_squash,no_subtree_check)
#/media /media/nfs  *(rw,sync,no_root_squash,no_subtree_check)
#EOF"
sudo bash -c "cat >> /etc/exports << EOF
/home  *(rw,sync,no_root_squash,no_subtree_check)
/nfs  *(rw,sync,no_root_squash,no_subtree_check)
EOF"

sudo exportfs -ra

root@cds-cs-storage-node:~# sudo showmount -e
Export list for cds-cs-storage-node:
/nfs  *
/home *

```

The `/home` export was later disabled.
In the recovered configuration, only `/nfs` was exported.

### Accounting
```shell
sudo sacctmgr add cluster raspi-hpc-cluster
sudo sacctmgr add account compute description="Compute account" Organization=home
```
Check the Accounts
```shell
root@cds-cs-control-plan:~# sudo sacctmgr show account
   Account                Descr                  Org 
---------- -------------------- -------------------- 
   compute      compute account                 home 
      root default root account                 root 
```
```shell
sudo sacctmgr add user gra account=compute
sudo sacctmgr modify user gra set GrpTRES=cpu=4,mem=2gb
```
Check the association
```shell
root@cds-cs-control-plan:~# sudo sacctmgr show user
      User   Def Acct     Admin 
---------- ---------- --------- 
       gra    compute      None 
      root       root Administ+ 
```
```shell
root@cds-cs-control-plan:~# sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up 30-00:00:0      1  idle* cds-cs-worker-node
batch*       up 30-00:00:0      1   idle cds-cs-control-plan
root@cds-cs-control-plan:~# srun hostname
cds-cs-control-plan
```

### cds-cs-worker-node
#### Imaging
The imaging of the Worker Node is the same as for the Control Plan.

#### Prerequisites
```shell
nano /etc/hosts

192.168.76.106 cds-cs-control-plan cds-cs-control-plan.lan
192.168.76.51 cds-cs-storage-node cds-cs-storage-node.lan
192.168.76.151 cds-cs-worker-node cds-cs-worker-node.lan
```

#### NFS-Client
```shell
# Create Directories
sudo mkdir -p /home /nfs

sudo bash -c "cat >> /etc/fstab << EOF
cds-cs-storage-node:/home /home nfs defaults 0 0
cds-cs-storage-node:/nfs /nfs nfs defaults 0 0
EOF"

mount -a
systemctl daemon-reload

root@cds-cs-worker-node:~# sudo mount -av
/proc                    : already mounted
/boot/firmware           : already mounted
/                        : ignored
/home                    : already mounted
/nfs                     : already mounted
```

#### Prepare for Slurm
```shell
sudo apt install libpmix-dev libpam-dev libmariadb-dev \
  libmunge-dev libdbus-1-dev munge
```

#### Transfer Munge Key
```shell
scp /etc/munge/munge.key gra@cds-cs-worker-node:/etc/munge
```
Make sure, munge user is owner of the key:
```shell
root@cds-cs-worker-node:~# ls -l /etc/munge/
total 4
-rw------- 1 munge munge 128 Dec 26 15:09 munge.key
```

#### Transfer deb-Package and Install
```shell
scp /opt/slurm/slurm-slurm-24-05-4-1/slurm24.05_1.0_arm64.deb gra@cds-cs-worker-node:/tmp
mkdir /opt/slurm
mkdir /opt/slurm/slurm-slurm-24-05-4-1
cp /tmp/slurm24.05_1.0_arm64.deb /opt/slurm/slurm-slurm-24-05-4-1/
root@cds-cs-worker-node:~# sudo dpkg -i /opt/slurm/slurm-slurm-24-05-4-1/slurm24.05_1.0_arm64.deb
Selecting previously unselected package slurm24.05.
(Reading database ... 57564 files and directories currently installed.)
Preparing to unpack .../slurm24.05_1.0_arm64.deb ...
Unpacking slurm24.05 (1.0) ...
Setting up slurm24.05 (1.0) ...
Processing triggers for man-db (2.11.2-2) ...
```
#### Create Directories and CHOWN
```shell
sudo adduser --system --group -uid 151 slurm

sudo mkdir -p /etc/slurm /var/spool/slurm/ctld /var/spool/slurm/d /var/log/slurm
sudo chown slurm: /var/spool/slurm/ctld /var/spool/slurm/d /var/log/slurm
```

#### Transfer Slurm Config Files
Copy Slurm Config Files and make sure, slurm is owner of slurm.conf
```shell
cd /etc/slurm/
scp slurm.conf cgroup.conf cgroup_allowed_devices_file.conf gra@cds-cs-worker-node:/etc/slurm
chown slurm:slurm /etc/slurm/slurm.conf
root@cds-cs-worker-node:/tmp/slurmconf# ls -l /etc/slurm/
total 12
-rw-r--r-- 1 root  root    80 Dec 26 15:31 cgroup_allowed_devices_file.conf
-rw-r--r-- 1 root  root    63 Dec 26 15:31 cgroup.conf
-rw-r--r-- 1 slurm slurm 1363 Dec 26 15:31 slurm.conf
```

Coping the /etc/slurm Config Files does not work:
```shell
root@cds-cs-worker-node:/tmp/slurmconf# sudo systemctl enable slurmd.service
Failed to enable unit: Unit file slurmd.service does not exist.
```
The solution was, to execute the slurmd-Commands from the Control Plane:
```shell
sudo bash -c "cat > /etc/slurm/cgroup.conf << EOF
ConstrainCores=yes 
ConstrainDevices=yes
ConstrainRAMSpace=yes
EOF"
sudo bash -c "cat > /etc/slurm/cgroup_allowed_devices_file.conf << EOF
/dev/null
/dev/urandom
/dev/zero
/dev/sda*
/dev/cpu/*/*
/dev/pts/*
/dev/nvidia*
EOF"
sudo bash -c "cat > /etc/systemd/system/slurmd.service << EOF
[Unit]
Description=Slurm node daemon
After=network.target munge.service
ConditionPathExists=/etc/slurm/slurm.conf

[Service]
Type=forking
EnvironmentFile=-/etc/sysconfig/slurmd
ExecStart=/usr/sbin/slurmd -d /usr/sbin/slurmstepd $SLURMD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/run/slurmd.pid
KillMode=process
LimitNOFILE=51200
LimitMEMLOCK=infinity
LimitSTACK=infinity
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF"

sudo systemctl enable slurmd.service
sudo systemctl start slurmd.service
sudo systemctl | grep slurmd
```

#### Testing Worker Node:
First Test throws the following Error:
```shell
root@cds-cs-worker-node:/etc/slurm# sinfo
slurm_load_partitions: Zero Bytes were transmitted or received
```
The slurm Log returned the root cause:
```shell
root@cds-cs-worker-node:~# cat /var/log/slurm/slurmd.log 
[2024-12-26T15:36:18.554] error: Controller cpuset is not enabled!
[2024-12-26T15:36:18.555] error: Controller cpu is not enabled!
[2024-12-26T15:36:18.633] slurmd version 24.05.4 started
[2024-12-26T15:36:18.635] error: cpu cgroup controller is not available.
[2024-12-26T15:36:18.635] error: There's an issue initializing memory or cpu controller
[2024-12-26T15:36:18.635] error: Couldn't load specified plugin name for jobacct_gather/cgroup: Plugin init() callback failed
[2024-12-26T15:36:18.636] error: cannot create jobacct_gather context for jobacct_gather/cgroup
[2024-12-26T15:36:18.636] fatal: Unable to initialize jobacct_gather
[2024-12-26T15:36:25.159] slurmd version 24.05.4 started
[2024-12-26T15:36:25.215] slurmd started on Thu, 26 Dec 2024 15:36:25 +0100
[2024-12-26T15:36:25.216] CPUs=4 Boards=1 Sockets=1 Cores=4 Threads=1 Memory=3791 TmpDisk=57915 Uptime=3841 CPUSpecList=(null) FeaturesAvail=(null) FeaturesActive=(null)
[2024-12-26T15:36:25.231] error: Unable to register: Zero Bytes were transmitted or received
[2024-12-26T15:36:26.245] error: Unable to register: Zero Bytes were transmitted or received
[2024-12-26T15:36:28.258] error: Unable to register: Zero Bytes were transmitted or received
[2024-12-26T15:36:32.271] error: Unable to register: Zero Bytes were transmitted or received
[2024-12-26T15:36:34.995] error: Munge decode failed: Invalid credential
[2024-12-26T15:36:34.995] auth/munge: _print_cred: ENCODED: Thu Jan 01 01:00:00 1970
[2024-12-26T15:36:34.996] auth/munge: _print_cred: DECODED: Thu Jan 01 01:00:00 1970
[2024-12-26T15:36:34.996] error: slurm_receive_msg_and_forward: [[cds-cs-control-plan]:18090] auth_g_verify: REQUEST_NODE_REGISTRATION_STATUS has authentication error: Invalid authentication credential
[2024-12-26T15:36:34.996] error: slurm_receive_msg_and_forward: [[cds-cs-control-plan]:18090] failed: Protocol authentication error
```
Before start slurmd, restart the Munge Service:
First Test throws the following Error:
```shell
sudo systemctl restart  munge.service
```
The slurm Log throwns no Error anymore:
```shell
root@cds-cs-worker-node:~# tail -f /var/log/slurm/slurmd.log 
[2024-12-26T15:57:24.344] slurmd started on Thu, 26 Dec 2024 15:57:24 +0100
[2024-12-26T15:57:24.345] CPUs=4 Boards=1 Sockets=1 Cores=4 Threads=1 Memory=3791 TmpDisk=57915 Uptime=5100 CPUSpecList=(null) FeaturesAvail=(null) FeaturesActive=(null)
[2024-12-26T15:57:35.601] Slurmd shutdown completing
[2024-12-26T15:57:35.724] slurmd version 24.05.4 started
[2024-12-26T15:57:35.734] slurmd started on Thu, 26 Dec 2024 15:57:35 +0100
[2024-12-26T15:57:35.736] CPUs=4 Boards=1 Sockets=1 Cores=4 Threads=1 Memory=3791 TmpDisk=57915 Uptime=5112 CPUSpecList=(null) FeaturesAvail=(null) FeaturesActive=(null)
[2024-12-26T15:57:53.365] Slurmd shutdown completing
[2024-12-26T15:57:53.495] slurmd version 24.05.4 started
[2024-12-26T15:57:53.506] slurmd started on Thu, 26 Dec 2024 15:57:53 +0100
[2024-12-26T15:57:53.507] CPUs=4 Boards=1 Sockets=1 Cores=4 Threads=1 Memory=3791 TmpDisk=57915 Uptime=5129 CPUSpecList=(null) FeaturesAvail=(null) FeaturesActive=(null)
```
Back to Testing:
```shell
root@cds-cs-worker-node:/etc/slurm# scontrol update nodename=cds-cs-worker-node state=idle
root@cds-cs-worker-node:/etc/slurm# sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up 30-00:00:0      1   idle cds-cs-worker-node
batch*       up 30-00:00:0      1   down cds-cs-control-plan
```
On the Control Plane
```shell
root@cds-cs-control-plan:/etc/slurm# sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up 30-00:00:0      1   idle cds-cs-worker-node
batch*       up 30-00:00:0      1   down cds-cs-control-plan
```
`cds-cs-control-plan` is Down, resume:
```shell
root@cds-cs-control-plan:~# scontrol update NodeName=cds-cs-control-plan State=RESUME
root@cds-cs-control-plan:~# sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up 30-00:00:0      2   idle cds-cs-control-plan,cds-cs-worker-node
```
`cds-cs-control-plan` is Ready for Work now.
Execute Hostname Jobs:
```shell
root@cds-cs-control-plan:~# srun -w cds-cs-worker-node hostname
srun -w cds-cs-control-plan hostname
cds-cs-worker-node
cds-cs-control-plan
```

<a name="benchmarking"></a>
## Benchmarking
The Cluster with a Full Worker Node and a Shared Worker Node on the Control Plane is Ready for Run.

### Benchmark Resources
First, get the available Resources from Slurm:
```shell
root@cds-cs-control-plan:~# sinfo -o "%50N  %10c  %20m  %30G "
NODELIST                                            CPUS        MEMORY                GRES                           
cds-cs-control-plan,cds-cs-worker-node              4           1800                  (null)   
```
More Details:
```shell
root@cds-cs-control-plan:~# sinfo -Node --Format nodelist:12,statecompact:7,memory:7,allocmem:10,freemem:10,cpusstate:15,cpusload:10,gresused:100 |(sed -u 1q; sort -u)
NODELIST    STATE  MEMORY ALLOCMEM  FREE_MEM  CPUS(A/I/O/T)  CPU_LOAD  GRES_USED                                                                                           
cds-cs-contridle   1800   0         3414      0/4/0/4        0.03      (null)                                                                                              
cds-cs-workeidle   1800   0         3558      0/4/0/4        0.05      (null)   
```
Our Cluster has only 4 CPU Cores per Node, no GPU and 1800MB Memory.

<a name="hpl"></a>
### HPL
#### NFS Directory / Download
Create the directories on the nfs:
```shell
root@cds-cs-control-plan:/nfs# mkdir apps
root@cds-cs-control-plan:/nfs# mkdir apps/source
root@cds-cs-control-plan:/nfs# chmod 777 apps
root@cds-cs-control-plan:/nfs# chmod 777 apps/source/
```
Get HPL:
```shell
root@cds-cs-control-plan:/nfs/apps/source# wget http://www.netlib.org/benchmark/hpl/hpl-2.2.tar.gz
--2024-12-30 12:18:40--  http://www.netlib.org/benchmark/hpl/hpl-2.2.tar.gz
Resolving www.netlib.org (www.netlib.org)... 160.36.239.231
Connecting to www.netlib.org (www.netlib.org)|160.36.239.231|:80... connected.
HTTP request sent, awaiting response... 301 Moved Permanently
Location: https://www.netlib.org/benchmark/hpl/hpl-2.2.tar.gz [following]
--2024-12-30 12:18:40--  https://www.netlib.org/benchmark/hpl/hpl-2.2.tar.gz
Connecting to www.netlib.org (www.netlib.org)|160.36.239.231|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 539979 (527K) [application/x-gzip]
Saving to: ‘hpl-2.2.tar.gz’

hpl-2.2.tar.gz                  100%[=======================================================>] 527.32K   116KB/s    in 11s     

2024-12-30 12:18:54 (48.1 KB/s) - ‘hpl-2.2.tar.gz’ saved [539979/539979]
```
Unpack
```shell
root@cds-cs-control-plan:/nfs/apps/source# tar -xf hpl-2.2.tar.gz 
root@cds-cs-control-plan:/nfs/apps/source# ls
hpl-2.2  hpl-2.2.tar.gz
root@cds-cs-control-plan:/nfs/apps/source# cd hpl-2.2/
root@cds-cs-control-plan:/nfs/apps/source/hpl-2.2# ls
BUGS  COPYRIGHT  HISTORY  hpl  include	INSTALL  Makefile  makes  Make.top  man  README  setup	src  testing  TODO  TUNING  www
```
Install BLAS on Debian:
```shell
apt install libblas-dev
apt install libatlas3-base
```
Install OpenMPI:
```shell
root@cds-cs-control-plan:/nfs/apps/source# wget https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.6.tar.gz
--2024-12-30 12:41:43--  https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.6.tar.gz
Resolving download.open-mpi.org (download.open-mpi.org)... 18.165.183.83, 18.165.183.122, 18.165.183.9, ...
Connecting to download.open-mpi.org (download.open-mpi.org)|18.165.183.83|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 43299852 (41M) [binary/octet-stream]
Saving to: ‘openmpi-5.0.6.tar.gz’

openmpi-5.0.6.tar.gz            100%[=======================================================>]  41.29M   109KB/s    in 6m 39s  

```
Get the BLAS Packages for Make.ARM File:
```shell
root@cds-cs-control-plan:/# find . -name "libblas.so.3"
./usr/lib/aarch64-linux-gnu/libblas.so.3
./usr/lib/aarch64-linux-gnu/blas/libblas.so.3
./usr/lib/aarch64-linux-gnu/atlas/libblas.so.3
root@cds-cs-control-plan:/# find . -name "libcblas.so.3"
./usr/lib/aarch64-linux-gnu/libcblas.so.3
```

There is a Problem.
```shell
./configure --prefix=/nfs/apps/openmpi
...
checking for pmix pkg-config static ldflags... -L/usr/lib/aarch64-linux-gnu/pmix2/lib -Wl,-rpath -Wl,/usr/lib/aarch64-linux-gnu/pmix2/lib -Wl,--enable-new-dtags 
checking for pmix pkg-config libs... -lpmix 
checking for pmix pkg-config static libs... -lpmix 
checking for pmix.h... yes
checking for PMIx_Init... yes
checking version at or above v4.2.4... no
configure: WARNING: PRRTE requires PMIx v0x00040204 or above.
configure: error: Please select a supported version and configure again
configure: ===== done with 3rd-party/prrte configure =====
configure: error: PRRTE configuration failed.  Cannot continue.
```
The only Stable Version in Debian 12 is 4.2.2.
There is an unstable and testing Version 5.0.5-1:
https://packages.debian.org/source/unstable/pmix

Attention!
In a normal Productive Environment, never do that!
Unfortunately, it's necessary for this Benchmark.
First, enable Testing Repositories:
```shell
echo "deb http://deb.debian.org/debian testing main contrib non-free non-free-firmware" | sudo tee /etc/apt/sources.list.d/testing.list
```
Then Update:
```shell
sudo apt update
```

Now, install the Package from the Test Repository
```shell
sudo apt install -t testing libpmix-dev
```

Install openmpi from Source:
```shell
tar -xf openmpi-5.0.6.tar.gz
cd openmpi-5.0.6/
./configure --prefix=/nfs/apps/openmpi
make all install
```
Attention!
The configuration and installation takes Time.
At least 45min.

prepare the Make.ARM File.
Following Parameter have to be Set for this Environment:
```shell
ARCH         = ARM
HOME         = /nfs/apps/source
ARCH         = ARM
TOPdir       = $(HOME)/hpl-2.2
MPdir        = /nfs/apps/openmpi
MPinc        = -I $(MPdir)/include
MPlib        = $(MPdir)/lib/libmpi.so
LAdir        = /usr/lib
LAinc        = -I /usr/include
LAlib        = /usr/lib/aarch64-linux-gnu/blas/libblas.so.3 /usr/lib/aarch64-linux-gnu/libcblas.so.3
HPL_OPTS     = -DHPL_CALL_CBLAS
```
Make sure, the Paths are correct.

Install HPL:
```shell
make arch=ARM |& tee make.log
```
If throws following error:
```shell
make[2]: Entering directory '/nfs/apps/source/hpl-2.2/src/auxil/ARM'
mpicc -o HPL_dlacpy.o -c -DAdd_ -DF77_INTEGER=int -DStringSunStyle -DHPL_CALL_CBLAS -I/nfs/apps/source/hpl-2.2/include -I/nfs/apps/source/hpl-2.2/include/ARM -I /usr/include -I /nfs/apps/openmpi/include  ../HPL_dlacpy.c
make[2]: mpicc: No such file or directory
make[2]: *** [Makefile:79: HPL_dlacpy.o] Error 127
make[2]: Leaving directory '/nfs/apps/source/hpl-2.2/src/auxil/ARM'
make[1]: *** [Make.top:54: build_src] Error 2
make[1]: Leaving directory '/nfs/apps/source/hpl-2.2'
make: *** [Makefile:72: build] Error 2
```
Install gcc:
```shell
sudo apt-get -y update
sudo apt-get install gcc
sudo apt-get install g++
apt-get install -y libatlas-base-dev
apt-get install libopenmpi-dev
sudo apt install libmpich-dev
```
Problem was following:
```shell
ARCHIVER     = ARM
```
Has to be:
```shell
ARCHIVER     = ar
```

Next Problem:
```shell
mpicc -o HPL_packL.o -c -DAdd_ -DF77_INTEGER=int -DStringSunStyle -DHPL_CALL_CBLAS -I/nfs/apps/source/hpl-2.2/include -I/nfs/apps/source/hpl-2.2/include/ARM -I /usr/include -I /nfs/apps/openmpi/include  ../HPL_packL.c
../HPL_packL.c: In function ‘HPL_packL’:
../HPL_packL.c:172:22: error: implicit declaration of function ‘MPI_Address’; did you mean ‘MPI_Get_address’? [-Wimplicit-function-declaration]
  172 |             ierr =   MPI_Address( bufs[nbufs], &disp[nbufs] );
      |                      ^~~~~~~~~~~
      |                      MPI_Get_address
../HPL_packL.c:211:19: error: implicit declaration of function ‘MPI_Type_struct’; did you mean ‘MPI_Type_size_x’? [-Wimplicit-function-declaration]
  211 |          ierr =   MPI_Type_struct( nbufs, blen, disp, type,
      |                   ^~~~~~~~~~~~~~~
      |                   MPI_Type_size_x
make[2]: *** [Makefile:90: HPL_packL.o] Error 1
make[2]: Leaving directory '/nfs/apps/source/hpl-2.2/src/comm/ARM'
make[1]: *** [Make.top:56: build_src] Error 2
make[1]: Leaving directory '/nfs/apps/source/hpl-2.2'
make: *** [Makefile:72: build] Error 2

```
Install gcc:
```shell
sudo apt install libmpich-dev
```

At last, you have to correct the Source Code in `HPL_packL.c`:
```cpp
/*
First:
*/
//            ierr =   MPI_Address( bufs[nbufs], &disp[nbufs] );
            ierr = MPI_Get_address(bufs[nbufs], &disp[nbufs]);
/*
Second:
*/
//         ierr =   MPI_Type_struct( nbufs, blen, disp, type,
         ierr = MPI_Type_create_struct(nbufs, blen, disp, type,
                                   &PANEL->dtypes[IBUF] );
```
The Problem was, `MPI_Address` and `MPI_Type_struct` are old, debrecated Standards.

Make Again:
```shell
make arch=ARM |& tee make.log
```
With this additional Packages and the renewed Source Code, the File is Makable.

Check the `HPL.dat`:
```shell
cat /nfs/apps/source/hpl-2.2/bin/ARM/HPL.dat
HPLinpack benchmark input file
Innovative Computing Laboratory, University of Tennessee
HPL.out      output file name (if any)
6            device out (6=stdout,7=stderr,file)
4            # of problems sizes (N)
29 30 34 35  Ns
4            # of NBs
1 2 3 4      NBs
0            PMAP process mapping (0=Row-,1=Column-major)
3            # of process grids (P x Q)
2 1 4        Ps
2 4 1        Qs
16.0         threshold
3            # of panel fact
0 1 2        PFACTs (0=left, 1=Crout, 2=Right)
2            # of recursive stopping criterium
2 4          NBMINs (>= 1)
1            # of panels in recursion
2            NDIVs
3            # of recursive panel fact.
0 1 2        RFACTs (0=left, 1=Crout, 2=Right)
1            # of broadcast
0            BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
1            # of lookahead depth
0            DEPTHs (>=0)
2            SWAP (0=bin-exch,1=long,2=mix)
64           swapping threshold
0            L1 in (0=transposed,1=no-transposed) form
0            U  in (0=transposed,1=no-transposed) form
1            Equilibration (0=no,1=yes)
8            memory alignment in double (> 0)
```
Overwrite the Following way:
```shell
HPLinpack benchmark input file
Innovative Computing Laboratory, University of Tennessee
HPL.out      output file name (if any)
6            device out (6=stdout,7=stderr,file)
1            # of problems sizes (N)
7000         Ns
1            # of NBs
128          NBs
0            PMAP process mapping (0=Row-,1=Column-major)
1            # of process grids (P x Q)
2            Ps
2            Qs
16.0         threshold
1            # of panel fact
2            PFACTs (0=left, 1=Crout, 2=Right)
1            # of recursive stopping criterium
4            NBMINs (>= 1)
1            # of panels in recursion
2            NDIVs
1            # of recursive panel fact.
1            RFACTs (0=left, 1=Crout, 2=Right)
1            # of broadcast
1            BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
1            # of lookahead depth
1            DEPTHs (>=0)
2            SWAP (0=bin-exch,1=long,2=mix)
64           swapping threshold
0            L1 in (0=transposed,1=no-transposed) form
0            U  in (0=transposed,1=no-transposed) form
1            Equilibration (0=no,1=yes)
8            memory alignment in double (> 0)
```

If you cannot use Module, install Package:
```shell
sudo apt install libscalapack-mpi-dev
sudo apt install environment-modules
sudo apt-get install tcl-dev tk-dev mesa-common-dev libjpeg-dev libtogl-dev
cd /nfs/apps/source/
curl -LJO https://github.com/cea-hpc/modules/releases/download/v5.5.0/modules-5.5.0.tar.gz
tar xfz modules-5.5.0.tar.gz
cd modules-5.5.0/
./configure
make
make install
source /etc/profile.d/modules.sh
export PATH=/nfs/apps/openmpi/bin/:$PATH
export LD_LIBRARY_PATH=/nfs/apps/openmpi/lib/:$LD_LIBRARY_PATH
```

Now create a Module Package:
```shell
mkdir -p ~/modulefiles/openmpi
cd ~/modulefiles/openmpi
nano /home/gra/modulefiles/openmpi/506
#%Module1_0
## ORCA modulefile
##
proc ModulesHelp { } {

puts stderr "\tAdds OPENMPI to your environment"
}

module-whatis   "Adds OPNMPI to your environment"

module try-add compiler/gcc/10.2.0

set openmpiversion  5.0.6
set MPI_HOME    /nfs/apps/openmpi

prepend-path    LD_LIBRARY_PATH /nfs/apps/openmpi/lib
prepend-path    PATH /nfs/apps/openmpi/bin

nano ~/.bashrc
# Add following:
export MODULEPATH=$MODULEPATH:/home/gra/modulefiles

source ~/.bashrc
module load openmpi/506
```

Now Add openmpi and run the HPL Benchmark for the Node:
```shell
module add openmpi
gra@cds-cs-control-plan:/nfs/apps/source/hpl-2.2/bin/ARM $ mpirun -n 4 ./xhpl
================================================================================
HPLinpack 2.2  --  High-Performance Linpack benchmark  --   February 24, 2016
Written by A. Petitet and R. Clint Whaley,  Innovative Computing Laboratory, UTK
Modified by Piotr Luszczek, Innovative Computing Laboratory, UTK
Modified by Julien Langou, University of Colorado Denver
================================================================================

An explanation of the input/output parameters follows:
T/V    : Wall time / encoded variant.
N      : The order of the coefficient matrix A.
NB     : The partitioning blocking factor.
P      : The number of process rows.
Q      : The number of process columns.
Time   : Time in seconds to solve the linear system.
Gflops : Rate of execution for solving the linear system.

The following parameter values will be used:

N      :    7000 
NB     :     128 
PMAP   : Row-major process mapping
P      :       2 
Q      :       2 
PFACT  :   Right 
NBMIN  :       4 
NDIV   :       2 
RFACT  :   Crout 
BCAST  :  1ringM 
DEPTH  :       1 
SWAP   : Mix (threshold = 64)
L1     : transposed form
U      : transposed form
EQUIL  : yes
ALIGN  : 8 double precision words

--------------------------------------------------------------------------------

- The matrix A is randomly generated for each test.
- The following scaled residual check will be computed:
      ||Ax-b||_oo / ( eps * ( || x ||_oo * || A ||_oo + || b ||_oo ) * N )
- The relative machine precision (eps) is taken to be               1.110223e-16
- Computational tests pass if scaled residuals are less than                16.0

================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR11C2R4        7000   128     2     2              25.30              9.042e+00
HPL_pdgesv() start time Mon Dec 30 22:13:25 2024

HPL_pdgesv() end time   Mon Dec 30 22:13:51 2024

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=        0.0017134 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```

<a name="the-benchmark"></a>
### The Benchmark
```shell
gra@cds-cs-control-plan:/nfs/apps/source/hpl-2.2/bin/ARM $ bash /nfs/dev/hpl_bench.sh
Running HPL on nodes:
Run started atTue 31 Dec 16:33:34 CET 2024
================================================================================
HPLinpack 2.2  --  High-Performance Linpack benchmark  --   February 24, 2016
Written by A. Petitet and R. Clint Whaley,  Innovative Computing Laboratory, UTK
Modified by Piotr Luszczek, Innovative Computing Laboratory, UTK
Modified by Julien Langou, University of Colorado Denver
================================================================================

An explanation of the input/output parameters follows:
T/V    : Wall time / encoded variant.
N      : The order of the coefficient matrix A.
NB     : The partitioning blocking factor.
P      : The number of process rows.
Q      : The number of process columns.
Time   : Time in seconds to solve the linear system.
Gflops : Rate of execution for solving the linear system.

The following parameter values will be used:

N      :    9000 
NB     :     128 
PMAP   : Row-major process mapping
P      :       2 
Q      :       2 
PFACT  :   Right 
NBMIN  :       4 
NDIV   :       2 
RFACT  :   Crout 
BCAST  :  1ringM 
DEPTH  :       1 
SWAP   : Mix (threshold = 64)
L1     : transposed form
U      : transposed form
EQUIL  : yes
ALIGN  : 8 double precision words

--------------------------------------------------------------------------------

- The matrix A is randomly generated for each test.
- The following scaled residual check will be computed:
      ||Ax-b||_oo / ( eps * ( || x ||_oo * || A ||_oo + || b ||_oo ) * N )
- The relative machine precision (eps) is taken to be               1.110223e-16
- Computational tests pass if scaled residuals are less than                16.0

================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR11C2R4        9000   128     2     2             122.23              3.977e+00
HPL_pdgesv() start time Tue Dec 31 16:33:54 2024

HPL_pdgesv() end time   Tue Dec 31 16:35:56 2024

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=        0.0018476 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
Run finished atTue 31 Dec 16:36:17 CET 2024
```

The Final Benchmark:
```shell
cat /nfs/dev/hpl-2033.out 
================================================================================
HPLinpack 2.2  --  High-Performance Linpack benchmark  --   February 24, 2016
Written by A. Petitet and R. Clint Whaley,  Innovative Computing Laboratory, UTK
Modified by Piotr Luszczek, Innovative Computing Laboratory, UTK
Modified by Julien Langou, University of Colorado Denver
================================================================================

An explanation of the input/output parameters follows:
T/V    : Wall time / encoded variant.
N      : The order of the coefficient matrix A.
NB     : The partitioning blocking factor.
P      : The number of process rows.
Q      : The number of process columns.
Time   : Time in seconds to solve the linear system.
Gflops : Rate of execution for solving the linear system.

The following parameter values will be used:

N      :    3600 
NB     :     128 
PMAP   : Row-major process mapping
P      :       1 
Q      :       2 
PFACT  :   Right 
NBMIN  :       4 
NDIV   :       2 
RFACT  :   Crout 
BCAST  :  1ringM 
DEPTH  :       1 
SWAP   : Mix (threshold = 64)
L1     : transposed form
U      : transposed form
EQUIL  : yes
ALIGN  : 8 double precision words

--------------------------------------------------------------------------------

- The matrix A is randomly generated for each test.
- The following scaled residual check will be computed:
      ||Ax-b||_oo / ( eps * ( || x ||_oo * || A ||_oo + || b ||_oo ) * N )
- The relative machine precision (eps) is taken to be               1.110223e-16
- Computational tests pass if scaled residuals are less than                16.0

================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR11C2R4        3600   128     1     2               7.48              4.158e+00
HPL_pdgesv() start time Fri Jan  3 20:42:39 2025

HPL_pdgesv() end time   Fri Jan  3 20:42:47 2025

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=        0.0032594 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
Check, the Job was Running on the whole Cluster
```shell
scontrol show job 2033
JobId=2033 JobName=hpl-benchmark
   UserId=gra(1000) GroupId=gra(1000) MCS_label=N/A
   Priority=1 Nice=0 Account=compute QOS=normal
   JobState=RUNNING Reason=None Dependency=(null)
   Requeue=1 Restarts=0 BatchFlag=1 Reboot=0 ExitCode=0:0
   RunTime=00:00:09 TimeLimit=01:00:00 TimeMin=N/A
   SubmitTime=2025-01-03T20:42:36 EligibleTime=2025-01-03T20:42:36
   AccrueTime=2025-01-03T20:42:36
   StartTime=2025-01-03T20:42:36 EndTime=2025-01-03T21:42:36 Deadline=N/A
   SuspendTime=None SecsPreSuspend=0 LastSchedEval=2025-01-03T20:42:36 Scheduler=Main
   Partition=batch AllocNode:Sid=cds-cs-control-plan:1144
   ReqNodeList=(null) ExcNodeList=(null)
   NodeList=cds-cs-control-plan,cds-cs-worker-node
   BatchHost=cds-cs-control-plan
   NumNodes=2 NumCPUs=2 NumTasks=2 CPUs/Task=1 ReqB:S:C:T=0:0:*:*
   ReqTRES=cpu=2,mem=2G,node=2,billing=2
   AllocTRES=cpu=2,mem=2G,node=2,billing=2
   Socks/Node=* NtasksPerN:B:S:C=1:0:*:1 CoreSpec=*
   MinCPUsNode=1 MinMemoryNode=1G MinTmpDiskNode=0
   Features=(null) DelayBoot=00:00:00
   OverSubscribe=OK Contiguous=0 Licenses=(null) Network=(null)
   Command=/nfs/dev/hpl_slurm.sh
   WorkDir=/nfs/apps/source/hpl-2.2/bin/ARM
   StdErr=/nfs/dev/hpl-2033.err
   StdIn=/dev/null
   StdOut=/nfs/dev/hpl-2033.out
```
The Important Line:
```shell
NodeList=cds-cs-control-plan,cds-cs-worker-node
```
