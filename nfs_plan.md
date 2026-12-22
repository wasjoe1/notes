# Step 1: Enable SSH

1. `sudo systemctl enable ssh`
[sudo needed] "enable" writes a symlink into /etc/systemd/ (system-owned dir) so SSH
auto-starts on every boot. Without this, SSH dies after a reboot.

2. `sudo systemctl start ssh`
[sudo needed] actually starts the SSH daemon process right now.
"enable" schedules it for boot; "start" runs it immediately.

3. `systemctl status ssh`
[NO sudo] just reads and displays the service's current state. Safe to run as anyone.

while working on this step:
```bash
# check status + setup of ssh
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:~$ systemctl status ssh
○ ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; disabled; preset: enabled) # disabled: SSH daemon wont auto-start on boot
     Active: inactive (dead) # inactive means daemon isnt running right now
TriggeredBy: ● ssh.socket # this means ssh process is triggered by a connection to the ssh port, AND the ssh.socket is active; ubuntu 24.04 uses socket activation for SSH
       Docs: man:sshd(8)
             man:sshd_config(5)
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:~$ ^C

# check status of socket
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:~$ systemctl status ssh.socket
● ssh.socket - OpenBSD Secure Shell server socket
     Loaded: loaded (/usr/lib/systemd/system/ssh.socket; enabled; preset: enabled)
     Active: active (listening) since Mon 2026-12-21 23:34:12 +08; 42min ago
   Triggers: ● ssh.service
     Listen: 0.0.0.0:22 (Stream)
             [::]:22 (Stream)
      Tasks: 0 (limit: 12270)
     Memory: 12.0K (peak: 512.0K)
        CPU: 832us
     CGroup: /system.slice/ssh.socket

Dec 21 23:34:12 joe-VivoBook-ASUSLaptop-X412FJ-X412FJ systemd[1]: Listening on ssh.socket - OpenBSD Secure Shell server socket.
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:~$
```

# Step 2: Install & Configure NFS

`sudo apt update && sudo apt install -y nfs-kernel-server`
`sudo mkdir -p /srv/nfs`
`sudo chown joe:joe /srv/nfs`

- after creating a system path like `/src/...` (requires sudo) linux assigns ownership to root:root 
- chown sets `joe` to be the owner + 2nd `joe` (after the colon) transfers group ownership to joe too 

```bash
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:/srv/nfs$ getfacl .
# file: .
# owner: root
# group: root
user::rwx
group::r-x
other::r-x

joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:/srv/nfs$ sudo chown joe:joe ./
joe@joe-VivoBook-ASUSLaptop-X412FJ-X412FJ:/srv/nfs$ getfacl .
# file: .
# owner: joe
# group: joe
user::rwx
group::r-x
other::r-x
```

`echo '/srv/nfs    192.168.1.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)' | sudo tee -a /etc/exports`
- `tee` - command that splits output into 2 directions at once; sends text to both terminal & file
  - `-a` - append
  - `sudo echo "..." >> /etc/exports` - FAILS; becoz normal shell opens /etc/exports first for >> b4 sudo runs
  - installation of `nfs-kernel-server` creates /etc/exports

# if /etc/exports already has the old line (without all_squash), replace it:
`sudo sed -i 's|/srv/nfs.*|/srv/nfs    192.168.1.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)|' /etc/exports`

The export line itself:
  /srv/nfs          — the directory to share
  192.168.1.0/24    — allow any device on your local network (the /24 means .1–.254)
  rw                — clients can read AND write
  sync              — wait for data to be written to disk before confirming (safer) => `sync` only confirms write when OS flushes the kernel's page cache(RAMm) on the server; `async` tells client 'written!' but data is not yet in disk, only in RAM
  no_subtree_check  — don't verify file is in the shared subtree on each request (faster, recommended) => i.e. if im editing a file, someone renames it, NO ERROR is thrown, my changes get written to the renamed file
                      check is triggered on every single request to the file u are working on (read, write, open etc.)
  all_squash        — treat every connecting client as anonymous, regardless of their UID on their own machine
  anonuid=1000      — map that anonymous user to UID 1000 (joe) on the server; so all writes from any device appear as owned by joe
  anongid=1000      — same but for group
                      => without this, files written from another device would be owned by whatever UID that device uses, which may not exist on this server

`sudo exportfs -ra`
- tells the running NFS server to reload /etc/exports and apply changes.
  - "-r" = re-export all directories
  - "-a" = all entries. Run this whenever you edit /etc/exports.

`sudo systemctl enable nfs-server`
- same as SSH — schedules NFS to auto-start on boot.

sudo systemctl start nfs-server
- starts the NFS server right now.

# Step 3: Firewall (UFW) (Optional but recommended)
# purpose: without this, any device that can reach this machine can try to mount the NFS share
# UFW = Uncomplicated Firewall, Ubuntu's default firewall tool

1. `sudo ufw allow ssh`
[sudo needed] adds a firewall rule to allow incoming SSH (port 22)
- MUST do this before enabling UFW, otherwise you lock yourself out of SSH

2. `sudo ufw allow from 192.168.1.0/24 to any port nfs`
[sudo needed] allows NFS traffic (port 2049) only from devices on your local network
- "from 192.168.1.0/24" = only devices on your home network, not the open internet
- "to any port nfs" = port 2049 (the NFS port)

3. `sudo ufw enable`
[sudo needed] turns the firewall on — rules added above take effect
- UFW is inactive by default on Ubuntu, this activates it

4. `sudo ufw status`
[sudo needed] shows all active firewall rules so you can confirm everything looks right

---

# Connecting from another machine

SSH:
`ssh joe@192.168.1.231`
[NO sudo] SSH client runs as your regular user. Connects to this machine as user "joe".

NFS mount:

macOS client:
`sudo mkdir -p /Volumes/nfs`
`sudo mount -o resvport,vers=3 192.168.1.231:/srv/nfs /Volumes/nfs`
- macOS locks down /mnt (read-only since Catalina), use /Volumes instead
- resvport = use a reserved port below 1024, which NFS servers expect
- vers=3 = explicitly use NFSv3 (macOS sometimes struggles to auto-negotiate)

Linux client:
`sudo apt install nfs-common`  # install NFS client tools if not present
`sudo mkdir -p /mnt/nfs`
`sudo mount -t nfs 192.168.1.231:/srv/nfs /mnt/nfs`

auto-mount on boot (add to /etc/fstab on client):
`192.168.1.231:/srv/nfs  /mnt/nfs  nfs  defaults  0  0`
- /etc/fstab = list of filesystems to mount at boot
- edit with sudo since it's root-owned

---

# Step 4: Git consolidation across 3 devices

Goal: single source of truth for all git projects, accessible from all devices.
Approach: bare repo on NFS share (acts like a local GitHub) — each device pushes/pulls to it.

A bare repo = a git repo with no working tree, just the git objects. It's meant to be a central hub,
not a place you edit files directly. Same concept as GitHub's servers.

## Setup (on the server, inside /srv/nfs)

```bash
# create a bare repo for each project
cd /srv/nfs
git init --bare <project-name>.git
```

## Consolidation plan (3 devices with divergent changes)

Since all 3 devices have local changes, we need to pick one as the starting point:

1. Pick the device with the most up-to-date version of each project
2. Push that to the bare repo on the NFS share:
   ```bash
   cd <your-project>
   git remote add nfs /Volumes/nfs/<project-name>.git  # macOS
   # or
   git remote add nfs /mnt/nfs/<project-name>.git      # Linux
   git push nfs --all
   ```
3. On each other device, add the same remote and merge in their unique changes:
   ```bash
   git remote add nfs <mount-path>/<project-name>.git
   git fetch nfs
   git merge nfs/main  # resolve any conflicts
   git push nfs
   ```
4. Once all devices are synced to the bare repo, all future work goes through it:
   ```bash
   git pull nfs main   # get latest
   git push nfs main   # push changes
   ```
