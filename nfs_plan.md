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

# Step 5: Move /srv/nfs onto its own 50G partition

Goal: `/srv/nfs` currently lives inside Ubuntu's partition (p7). Put it on a new partition made from the
50G freed from Windows. The path stays `/srv/nfs`, so symlinks, `.bashrc` and `/etc/exports` don't change.

Words used below:
- **partition** = a reserved slice of the disk
- **filesystem** (ext4) = the structure inside a partition that lets it hold files + folders
- **mount** = attach a filesystem to a folder, so opening that folder shows what's on that partition

Before starting:
- push/back up important work, close editors + terminals using the repos, unmount the share on the Mac
- THIS file is inside /srv/nfs too, so read from a copy: `cp /srv/nfs/workspace/DEV_GRIND/notes/nfs_plan.md ~/nfs_plan_copy.md`
- do one step at a time, stop if a ✅ check doesn't match

## 5.1 Create the partition

1. `cd ~`
[NO sudo] go to your home folder, so this terminal isn't sitting inside /srv/nfs while we move it.

2. `sudo parted /dev/nvme0n1 unit s print free`
[sudo needed] only LOOKS at the disk, changes nothing.
- `parted` = partition editor, `/dev/nvme0n1` = the whole SSD
- `unit s` = show positions in sectors (1 sector = 512 bytes) so they're exact
- `print free` = list partitions AND the empty gaps

✅ Free Space from about 149635080s to 254494719s

3. `sudo parted -a optimal /dev/nvme0n1 mkpart nfsdata ext4 149637120s 254494719s`
[sudo needed] creates the partition in that gap. CHANGES THE DISK LAYOUT.
- `-a optimal` = line it up with the SSD's internal blocks (better performance)
- `mkpart` = make partition, `nfsdata` = the name we give it
- `ext4` = only a label for the intended type, it does NOT format it (that's 5.2)
- last 2 numbers = start + end sector (start is rounded up slightly for alignment)

4. `lsblk -o NAME,SIZE,FSTYPE,PARTLABEL,MOUNTPOINTS /dev/nvme0n1`
[NO sudo] lists the partitions so we can check the result. `-o` picks which columns to show.

✅ A new 50G partition named nfsdata, probably nvme0n1p8. If parted warns or suggests different numbers, answer No/Cancel.

## 5.2 Format it (ERASES the target)

1. `ls -l /dev/disk/by-partlabel/nfsdata`
[NO sudo] shows which partition the name "nfsdata" points to.
- using the name instead of typing nvme0n1pX avoids formatting the wrong partition by typo

✅ Must point to the new partition from 5.1

2. `sudo mkfs.ext4 -L nfsdata /dev/disk/by-partlabel/nfsdata`
[sudo needed] `mkfs` = make filesystem. Sets up an empty ext4 so the partition can hold files.
- `-L nfsdata` = label for the filesystem
- if it says a filesystem already exists there, answer N and stop

## 5.3 Stop NFS and copy the files

1. `sudo systemctl stop nfs-server`
[sudo needed] stops sharing, so no other device can change files mid-copy.

2. `sudo mkdir -p /mnt/nfsdata`
[sudo needed] makes an empty folder to temporarily attach the new partition to. `-p` = no error if it exists.

3. `sudo mount /dev/disk/by-partlabel/nfsdata /mnt/nfsdata`
[sudo needed] attaches it: anything put in /mnt/nfsdata is now stored on the new partition.

4. `sudo cp -a /srv/nfs/. /mnt/nfsdata/`
[sudo needed] copies everything over. The originals are not touched.
- `-a` (archive) = include subfolders, keep owners, permissions, timestamps + symlinks
- `/.` at the end = copy the folder's CONTENTS (incl. hidden files), not the folder itself

5. `sudo diff -r --no-dereference /srv/nfs /mnt/nfsdata`
[sudo needed] compares both copies and prints only the differences.
- `-r` = go through subfolders
- `--no-dereference` = compare symlinks themselves, not what they point to

✅ Prints only `Only in /mnt/nfsdata: lost+found` (a folder ext4 creates for recovered files, normal)

## 5.4 Switch to the new partition

1. `sudo umount /mnt/nfsdata`
[sudo needed] detaches it from the temporary folder. The files stay on the partition.

2. `sudo mv /srv/nfs /srv/nfs.old`
[sudo needed] renames the original folder. This is our backup.

3. `sudo mkdir /srv/nfs`
[sudo needed] makes a new empty folder to attach the partition to.

4. `sudo cp /etc/fstab /etc/fstab.bak` => copy as backup
[sudo needed] backs up fstab (the list of filesystems to mount at boot) before editing it.

5. `echo "UUID=$(sudo blkid -s UUID -o value /dev/disk/by-partlabel/nfsdata) /srv/nfs ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab` => fs ID is used to find the partition; linux attaches the fs inside it to the dir
=> basically attach the fs created for this partition `/dev/disk/by-partlabel/nfsdata`, to the directory `/srv/nfs`, so that we can continue the prev set up
=> this config is added into `/etc/fstab` so that on boot, the fs is attached to the dir
[sudo needed] adds a line to fstab so the partition mounts at every boot. RUN ONLY ONCE, or the line is added twice.
- `$( ... )` = run the command inside first and paste its output here
- `blkid -s UUID -o value` = print the filesystem's unique ID; safer than nvme0n1p8, since numbers can change
- `tee -a` = append to the file (same trick as /etc/exports in Step 2)
- the line itself:
  - `/srv/nfs` = where to mount, `ext4` = filesystem type
  - `defaults` = normal options, `nofail` = still boot if this partition is missing
  - `0` = skip the old `dump` backup tool, `2` = check for errors at boot, after `/` (which is 1)

✅ The printed line has a real ID after UUID=

6. `sudo systemctl daemon-reload`
[sudo needed] makes systemd re-read its config, including the new fstab line. Doesn't restart anything.

7. `sudo mount /srv/nfs`
=> we already defined the partition to mount to this directory in fstab
=> the partition on `/dev/disk/by-partlabel/nfsdata` will be used
[sudo needed] mounts the partition. Only the folder is needed because fstab has the rest, so this also tests the line.

8. `df -h / /srv/nfs`
[NO sudo] shows size + free space for both. `-h` = human-readable (G, M).

✅ /srv/nfs is on the new partition, at about 49G

## 5.5 Restart NFS and test

1. `sudo systemctl start nfs-server`
[sudo needed] starts sharing again.

2. `sudo exportfs -v`
[sudo needed] lists what is being shared and with which options. `-v` = verbose.

✅ /srv/nfs is listed

3. `ls -la /srv/nfs/workspace`
[NO sudo] checks the files are there. `-l` = details, `-a` = include hidden files.

✅ Files are owned by joe

4. `git -C ~/Desktop/DEV_GRIND/notes status`
[NO sudo] checks that the symlink + repo still work. `-C <path>` = run git as if you were in that folder.

5. Remount on the Mac and create a test file.
6. Reboot this machine, then run `df -h /srv/nfs` again.

✅ Still shows the new partition, so auto-mount works

## 5.6 Delete the old copy (only once ALL of 5.5 works)

`sudo rm -rf /srv/nfs.old`
[sudo needed] permanently deletes the backup, freeing ~1.2G on Ubuntu's partition. NO UNDO.
- `-r` = include subfolders, `-f` = don't ask for confirmation
- check the path says `nfs.old`, NOT `nfs`, before pressing enter

## Undo 5.4-5.5 (only works before 5.6)

This brings back the old copy, so first save any files changed after switching.

1. `sudo systemctl stop nfs-server` - stop sharing
2. `sudo umount /srv/nfs` - detach the new partition
3. `sudo rmdir /srv/nfs` - remove the now-empty folder (`rmdir` refuses if it isn't empty, so it's safe)
4. `sudo mv /srv/nfs.old /srv/nfs` - put the original folder back
5. `sudo cp /etc/fstab.bak /etc/fstab` - restore the old fstab
6. `sudo systemctl daemon-reload` - make systemd re-read fstab
7. `sudo systemctl start nfs-server` - start sharing again

# Step 6: Access from outside home (VPN with Tailscale)

Goal: reach this server from anywhere, WITHOUT opening any port on the home router.

Port forwarding vs VPN:
- **port forwarding** = router sends internet traffic on a port straight to this laptop. ANYONE can knock on that port
- **VPN** = private encrypted network. Only devices I've added can reach the server at all
  * u can still reach port 2049 if ur on LAN; packts are only dropped by the router (for malicious devices trying to access ur port from the internet)
- never port-forward NFS (2049): our setup has no password, it trusts devices by IP address only
- self-hosted VPN (WireGuard) = usually needs 1 open port, but it ignores anyone without a valid key
- Tailscale = WireGuard underneath, but devices connect OUTWARD, so normally no open port is needed

## 6.1 Set up this laptop (server)

1. `curl -fsSL https://tailscale.com/install.sh | sh`
[asks for sudo itself] downloads Tailscale's official install script and runs it.
- `curl` = download, `-fsSL` = fail on errors, stay quiet, follow redirects
- `| sh` = run what was downloaded (only do this with sources you trust)

2. `sudo tailscale up`
[sudo needed] connects this laptop to your private network ("tailnet"). Open the link it prints and log in.

3. `tailscale ip -4`
[NO sudo] prints this laptop's Tailscale address (starts with 100.). Below it's called <SERVER_TS_IP>.

4. In the Tailscale admin page (https://login.tailscale.com/admin/machines): this laptop > "Disable key expiry"
- otherwise it needs a fresh login every so often, which is a problem if you're away from home

## 6.2 Set up the Mac (client)

1. Install the Tailscale app and log in with the SAME account.
2. On the Mac, find its own Tailscale address (in the app's menu). Below it's called <MAC_TS_IP>.
3. `ssh joe@<SERVER_TS_IP>`
[NO sudo] tests the VPN using SSH, before touching NFS.

✅ You can log in with the Mac on a phone hotspot (NOT home wifi), which proves it works from outside

## 6.3 Let the Mac use NFS through the VPN

Why: /etc/exports only allows 192.168.1.0/24 (home network). Through the VPN the Mac arrives as 100.x.x.x, so NFS refuses it.

1. `echo '/srv/nfs    <MAC_TS_IP>(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)' | sudo tee -a /etc/exports`
[sudo needed] adds a 2nd line for the Mac only. Replace <MAC_TS_IP> first! Keep the existing home network line.
- no space between the IP and the `(`, otherwise the options apply to everyone instead

2. `sudo exportfs -ra`
[sudo needed] reloads /etc/exports.

3. `sudo exportfs -v`
[sudo needed] ✅ /srv/nfs is listed for both 192.168.1.0/24 and the Mac's 100.x address

4. On the Mac (unmount the old one first if mounted: `sudo umount /Volumes/nfs`):
`sudo mkdir -p /Volumes/nfs`
`sudo mount -o resvport,vers=3 <SERVER_TS_IP>:/srv/nfs /Volumes/nfs`
- same as before, but with the Tailscale address. It works at home too, so you can always use this one

5. ONLY if UFW is on (Step 3): `sudo ufw allow in on tailscale0`
[sudo needed] allows traffic that arrives through the VPN. `tailscale0` = the VPN's network interface

Good to know:
- NFS away from home is slower, especially git + builds (many small files). SSH in and work on the server instead if it drags
- unmount on the Mac before disconnecting, otherwise Finder/terminal can hang waiting for the server
- the laptop must be on, awake and online to be reachable

## 6.4 Other clients + mounting automatically

Why use the Tailscale address everywhere: the server's home IP (192.168.1.231) and the home's public IP can both change.
Its Tailscale IP normally stays the same, and Tailscale tracks the real addresses behind it.

For EACH new client device: install Tailscale + log in (6.2), then add its own line to /etc/exports (6.3, steps 1-3).

Linux client:
1. `sudo apt install nfs-common`
[sudo needed] installs the tools for mounting NFS shares (Ubuntu/Debian).

2. `sudo mkdir -p /mnt/nfs`
[sudo needed] makes the folder to mount the share on.

3. Add this line to the CLIENT's /etc/fstab (`sudo nano /etc/fstab`), INSTEAD of the 192.168.1.231 line from "Connecting from another machine":
`<SERVER_TS_IP>:/srv/nfs  /mnt/nfs  nfs  noauto,x-systemd.automount,_netdev  0  0`
- `noauto` = don't mount at boot, since Tailscale may not be connected yet
- `x-systemd.automount` = mount it the first time the folder is opened
- `_netdev` = this mount needs the network
- `0 0` = no dump backup, no disk check (the server checks its own disk)

4. `sudo systemctl daemon-reload && sudo systemctl restart remote-fs.target`
[sudo needed] re-reads fstab, then turns on the automount without a reboot.

5. `ls /mnt/nfs`
[NO sudo] ✅ opening the folder triggers the mount, and `workspace` shows up

Mac: skip fstab. Mount by hand with the command in 6.3, or automatically with autofs (Step 7.2). If the server or Tailscale is offline, opening the folder can make Finder pause.

# Step 7: Access after a reboot / shutdown

What happens when the server goes off:
- files are NOT lost, they're on its disk. They're just unreachable until it's back on
- the Mac doesn't need a remount after a normal server reboot. With `soft,intr`, commands give an error while it's off, then work again once it's back
- risk: with `soft`, a save that is in progress when the server dies can fail, so check the last file you edited

## 7.1 Server: share comes back by itself on boot

1. `systemctl is-enabled nfs-server`
[NO sudo] ✅ `enabled` (if not: `sudo systemctl enable nfs-server`)

2. `findmnt /srv/nfs`
[NO sudo] ✅ shows the nfsdata partition, mounted by the fstab line from 5.4

3. `sudo nano /etc/exports`, add `mountpoint` to the options of each /srv/nfs line:
`/srv/nfs    192.168.1.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000,mountpoint)`
- `mountpoint` = only share /srv/nfs if the partition is really mounted there
- why: fstab has `nofail`, so if the partition fails to mount, the server still boots and would share the EMPTY folder underneath

4. `sudo exportfs -ra && sudo exportfs -v`
[sudo needed] reloads + lists the exports. ✅ /srv/nfs is still listed

5. In the router's settings, reserve 192.168.1.231 for this laptop (DHCP reservation), so its IP doesn't change after a reboot.

6. The server is a laptop, so closing the lid puts it to sleep = same as being off (no SSH, no NFS).
To keep it on, in low power, with the lid closed:

a. Ignore the lid
```bash
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl kill -s HUP systemd-logind
```
[sudo needed] writes a system-owned config file. `HUP` = logind re-reads its config, no reboot or logout needed

b. Don't sleep when idle on battery (done 2026-12-23)
`gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type 'nothing'`
[NO sudo] was: suspend after 15 min. On the charger it was already off

c. Low power (done 2026-12-23)
```bash
powerprofilesctl set power-saver                          # slower CPU, less power (was: balanced)
gsettings set org.gnome.desktop.session idle-delay 300    # screen off after 5 min (was: 0 = never)
```
[NO sudo] SSH + NFS keep working with the screen off or locked

d. Check
```bash
busctl get-property org.freedesktop.login1 /org/freedesktop/login1 org.freedesktop.login1.Manager HandleLidSwitch   # ✅ s "ignore"
powerprofilesctl get                                      # ✅ power-saver
```
Then close the lid, wait 1-2 min, and from the Mac: `ssh joe@100.90.200.53` + `ls ~/nfs`

- keep it plugged in: with sleep off, it runs until the battery is empty
- needs airflow: don't put it in a bag while it's on
- undo a: `sudo rm /etc/systemd/logind.conf.d/lid.conf`, then the `HUP` line again

## 7.2 Mac: mount automatically when the folder is opened (autofs)

A mount made by hand is gone after the Mac reboots. autofs mounts it the first time /Volumes/nfs is opened, so it doesn't matter if the server is off when the Mac starts.

1. `cd ~ && sudo umount /Volumes/nfs`
[sudo needed] unmount the manual one first.

2. `echo '/Volumes/nfs  -fstype=nfs,vers=3,resvport,soft,intr,timeo=10,retrans=3  192.168.1.231:/srv/nfs' | sudo tee /etc/auto_nfs`
[sudo needed] creates the map: which folder, which options, which server.

3. `sudo cp /etc/auto_master /etc/auto_master.bak`
[sudo needed] backup before editing.

4. `echo '/-  auto_nfs' | sudo tee -a /etc/auto_master`
[sudo needed] tells autofs to use that map. RUN ONLY ONCE. `/-` = the map contains full paths.

5. `sudo automount -vc`
[sudo needed] reloads autofs. `-c` = clear its cache, `-v` = verbose.

6. `ls /Volumes/nfs`
[NO sudo] ✅ `workspace` shows up. Then reboot the Mac and run it again.

- if the server is off, opening the folder can pause for a while before giving an error
- this uses the home IP, so it only works at home. For both, use <SERVER_TS_IP> from Step 6 in the map instead
- a macOS update can reset /etc/auto_master. If automount stops working, check that the `/-  auto_nfs` line is still there
- undo: `sudo cp /etc/auto_master.bak /etc/auto_master && sudo automount -vc`

## 7.3 Files I need even when the server is off

Automounting can't help if the server is off or its SSD dies. For that, keep a second copy:
- git repos: keep a normal clone on the Mac's own disk + push to GitHub (or another remote that isn't this server)
- everything else: back up regularly to another device

## 7.4 Mac, simpler option: one fstab line instead of auto_nfs

Use this OR 7.2, not both. macOS autofs can read /etc/fstab too, through the `/-  -static` line in /etc/auto_master.
So it still mounts when the folder is first opened, with one file instead of two.

1. `grep static /etc/auto_master`
[NO sudo] ✅ shows `/-  -static` without a `#` in front. If it's missing, use 7.2 instead.

2. ONLY if 7.2 was already done: `sudo cp /etc/auto_master.bak /etc/auto_master`
[sudo needed] removes the `/-  auto_nfs` line, so the share isn't defined twice.

3. `cd ~ && sudo umount /Volumes/nfs`
[sudo needed] unmounts the current one. "not currently mounted" is fine.

4. `echo '<SERVER_TS_IP>:/srv/nfs  /Volumes/nfs  nfs  vers=3,resvport,soft,intr,timeo=10,retrans=3  0  0' | sudo tee -a /etc/fstab`
[sudo needed] adds the share to the MAC's fstab (creates the file if needed). Replace <SERVER_TS_IP> first! RUN ONLY ONCE.
- the Mac's Tailscale IP must be in the server's /etc/exports (6.3)

5. `sudo automount -vc`
[sudo needed] makes autofs re-read its config.

6. `ls /Volumes/nfs`
[NO sudo] ✅ `workspace` shows up. Then reboot the Mac and run it again.

- undo: `sudo nano /etc/fstab`, delete the line, then `sudo automount -vc`

## 7.5 Ubuntu VM (VMware Fusion on the Mac)

The VM is its own device: own Tailscale IP, own /etc/exports line, own mount. It does NOT need the Mac to mount the share.
- working only inside the VM => mount only in the VM
- also opening files with Mac apps (Finder, VS Code on the Mac) => mount on the Mac too (7.2 or 7.4)

1. In the VM: `sudo apt update && sudo apt install -y curl nfs-common`
[sudo needed] `curl` = downloader, `nfs-common` = tools for mounting NFS shares.

2. In the VM: `curl -fsSL https://tailscale.com/install.sh | sh`
[asks for sudo itself] installs Tailscale (explained in 6.1).

3. In the VM: `sudo tailscale up`
[sudo needed] open the link + log in with the SAME account.

4. In the VM: `tailscale ip -4`
[NO sudo] prints the VM's own address. Below it's called <VM_TS_IP>.

5. On the SERVER: `echo '/srv/nfs    <VM_TS_IP>(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000,mountpoint)' | sudo tee -a /etc/exports`
[sudo needed] allows the VM to mount the share. Replace <VM_TS_IP> first! No space before the `(`.

6. On the SERVER: `sudo exportfs -ra && sudo exportfs -v`
[sudo needed] reloads + lists the exports. ✅ the VM's 100.x address is listed

7. In the VM: `sudo mkdir -p /mnt/nfs`
[sudo needed] makes the folder to mount on.

8. In the VM: `echo '<SERVER_TS_IP>:/srv/nfs  /mnt/nfs  nfs  noauto,x-systemd.automount,_netdev  0  0' | sudo tee -a /etc/fstab`
[sudo needed] mounts it when the folder is first opened (options explained in 6.4). Replace <SERVER_TS_IP> first! RUN ONLY ONCE.

9. In the VM: `sudo systemctl daemon-reload && sudo systemctl restart remote-fs.target`
[sudo needed] re-reads fstab + turns on the automount without a reboot.

10. In the VM: `ls /mnt/nfs`
[NO sudo] ✅ `workspace` shows up. Then reboot the VM and run it again.

Good to know:
- no need to save an "image": the VM's disk is a file on the Mac, so the setup survives shutdowns. It's lost only if the VM is deleted, rolled back to an older snapshot, or Ubuntu was never installed ("Try Ubuntu")
- once it works, take a VMware snapshot as a restore point. It does NOT include /mnt/nfs, those files are on the server
- compiled files differ per device, so use separate build folders (e.g. `build-mac`, `build-vm`)

# Troubleshooting: `ls` hangs, or "Stale NFS file handle"

Happened on 2026-12-23, on the Mac, after moving /srv/nfs to its own partition (Step 5).

**Symptom 1: `ls` hangs and Ctrl+C does nothing**
- the Mac couldn't reach the server (it had no wifi/LAN address)
- old mount used the defaults `hard,nointr` = retry forever + can't be interrupted
- fix: reconnect to the network. Mounting with `soft,intr` gives an error instead of hanging forever

**Symptom 2: `ls: .: Stale NFS file handle`**
- the server is reachable, but the Mac is holding an old ID for the folder
- **file handle** = ID the server gives out at mount time. After that, the Mac sends the handle, NOT the path
- a handle typically contains:
  - filesystem ID = which filesystem it's on
  - inode NUMBER (not address) = which file/folder within that filesystem
  - generation number = detects an inode number that was deleted + reused
- Step 5 put a new filesystem at /srv/nfs. Same IP, same path, but different filesystem ID + inode, so the old handle matches nothing
- like a dangling pointer in C++: the name is the same, but the object it pointed to is gone
- a normal reboot does NOT cause this, since the filesystem and its UUID stay the same

**Fix (on the Mac):** remount to get a new handle
```bash
cd ~                              # leave the mount first
sudo umount -f /Volumes/nfs       # -f = detach even if busy/dead; unsent writes are lost
sudo mkdir -p /Volumes/nfs        # only needed if macOS removed the folder
sudo mount -t nfs -o vers=3,resvport,soft,intr,timeo=10,retrans=3 192.168.1.231:/srv/nfs /Volumes/nfs
ls /Volumes/nfs
```

**Prevent:** unmount on every client BEFORE moving, reformatting or replacing /srv/nfs on the server.

**Diagnose without touching the mount (so it can't hang):**
```bash
nfsstat -m /Volumes/nfs           # "not responding" = server unreachable
ping -c 3 192.168.1.231           # is the server on?
nc -zv -G 4 192.168.1.231 2049    # is NFS running?
showmount -e 192.168.1.231        # is /srv/nfs shared?
```

# VM vs Docker container: who mounts the storage?

Question: why can the VM mount the NFS share without the Mac mounting it first, when containers need volumes?

**VM = a complete computer of its own.** It has its own kernel, network connection + NFS client, so it connects straight to the server:
```
Server (/srv/nfs)
   ├── network ──→ Mac   → /Volumes/nfs   (optional)
   └── network ──→ VM    → /mnt/nfs
```
- the VM's traffic still goes through the Mac's network hardware, but the Mac doesn't need to mount anything

**Container = an isolated process** that borrows the kernel of the Linux system it runs on.
By default it isn't allowed to mount things itself, so Docker attaches the storage from outside.

| | VM | Container |
|---|---|---|
| Kernel | its own | shared with its host |
| Its own disk | permanent virtual disk | temporary layer, deleted with the container |
| Mounting NFS | does it itself | Docker normally does it from outside |

## How Docker volumes are used

Files written inside a container survive stop/restart, but are lost when the container is REMOVED.
Containers are often removed + recreated (e.g. to update them), so data worth keeping goes outside:

1. **volume** = storage managed by Docker, good for things like databases
`docker run -v mydata:/var/lib/postgresql/data postgres`

2. **bind mount** = a specific folder from the host, good for code
`docker run -v /mnt/nfs/workspace:/app myimage`

- `-v <storage>:<path in container>` = left side is the storage, right side is where it appears inside the container
- example 2 = host mounts NFS first, then passes the folder to the container (e.g. running Docker inside the VM)
- keep databases off the NFS share, they can be slow or unreliable over it

## VMware Shared Folders

The VM version of a bind mount: passes a Mac folder into the VM. /Volumes/nfs could be shared this way,
but it's an extra layer that can be slower + cause permission problems. Mounting directly in the VM (7.5) is simpler.

# VM (guest OS) vs dual boot

Both let me use a 2nd OS on 1 machine. Difference: does the 2nd OS run ON TOP of the first, or INSTEAD of it?

**VM = guest OS running inside the host OS**, both at the same time:
```
Guest OS (Ubuntu)
  └── hypervisor (VMware Fusion)   ← gives the guest virtual CPU, RAM, disk, network card
        └── Host OS (macOS)
              └── hardware
```

**Dual boot = 2 OSes installed side by side**, only 1 runs at a time (chosen at boot):
```
Windows   OR   Linux
      └── hardware
```

| | VM | Dual boot |
|---|---|---|
| Run both at once? | yes | no, reboot to switch |
| Hardware access | mostly virtual, through the hypervisor | direct |
| Speed | some overhead (3D graphics suffer most) | full speed |
| RAM | shared with the host | the running OS gets all of it |
| Disk | a file on the host's disk | its own partition |
| Undo a mistake | roll back to a snapshot | no built-in equivalent, need backups |
| Setup risk | low, the host's partitions aren't touched | higher, repartitioning can lose data |
| Remove it | delete the VM | delete partitions + fix the bootloader |
| Kernel | its own | its own |
| Mounting NFS | does it itself | does it itself |
| My example | Ubuntu in VMware Fusion on the Mac | Windows + Linux PC (see `CS_fundamentals/OS/bootup.md`) |

- same for NFS: either way it's a full OS with its own kernel + NFS client, so the mount steps are the same (6.4). Only a container is different
- each OS needs its own setup: mounting in one doesn't mount it in the other
- a server should stay on 1 OS: on a dual boot machine, booting the other OS takes the NFS share offline

Rule of thumb: need both OSes at once, or just trying things out => VM. Need full speed or direct hardware (GPU, games) => dual boot.

# Docker storage: writable layer vs volume vs bind mount

A container = 2 things stacked:
```
Container
├── writable layer   ← everything the container changes goes here
└── image            ← read-only, shared by every container using it
```
- **writable layer** = belongs to that ONE container. On disk (not RAM), but deleted together with the container
- **volume** = storage managed by Docker, separate from the container
- **bind mount** = a real host folder that I choose, shown inside the container

A volume/bind mount replaces one folder in the container with storage from outside the writable layer:
```
/app/log.txt      → writable layer   → deleted with the container
/data/users.db    → volume           → kept
/code/main.cpp    → bind mount       → kept (it's the host folder)
```

| | Writable layer | Volume | Bind mount |
|---|---|---|---|
| Belongs to | that one container | Docker | me (a host folder) |
| Where it lives | Docker's internal storage | Docker's storage (Linux: usually `/var/lib/docker/volumes/`) | the path I choose |
| `-v` left side | (no `-v`) | a name: `mydata:/data` | a path: `/home/joe/project:/data` |
| After `docker stop` | kept | kept | kept |
| After `docker rm` | **DELETED** | kept | kept |
| After `docker compose down` | **DELETED** | kept | kept |
| After `docker compose down -v` | **DELETED** | **DELETED** | kept |
| New container can use it? | no | yes | yes |
| If the image already has files at that path | - | an empty volume gets a copy of them | my folder hides them |
| Best for | throwaway files | app data (databases) | files I edit (code) |

- `docker volume rm mydata` also deletes a volume
- bind mount = SAME files on both sides. If the container deletes a file there, my real file is gone
  - add `:ro` to make it read-only: `docker run -v /home/joe/project:/data:ro myimage`

Rule of thumb: only the container needs the data => volume. I need to work with the files too => bind mount.

## Try it

```bash
# writable layer: file is lost with the container
docker run --name test1 ubuntu bash -c "echo hi > /file.txt"
docker rm test1
docker run --rm ubuntu cat /file.txt                    # No such file

# volume: file is still there in a new container
docker run --rm -v mydata:/data ubuntu bash -c "echo hi > /data/file.txt"
docker run --rm -v mydata:/data ubuntu cat /data/file.txt     # hi

docker volume rm mydata                                 # clean up
```
- `--rm` = remove the container as soon as it finishes

tailscale on mac
* need to start the tailscale daemon process via: `sudo brew services start tailscale`
* then check status `tailscale status`

# Step 8: Mac automount over Tailscale with fstab (done 2026-12-23)

My setup:
- server (Vivobook) = `100.90.200.53`
- this Mac = `100.64.51.23`, other MacBook = `100.102.238.9`
- share mounted on the Mac at `~/nfs` (= `/Users/joe/nfs`)

Quick version (details in 8.1-8.3):
```bash
# --- on the SERVER ---
sudo nano /etc/exports       # add to the /srv/nfs line: 100.64.0.0/10(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
sudo exportfs -ra            # reload /etc/exports
sudo exportfs -v             # verify: /srv/nfs listed for 100.64.0.0/10

# --- on the MAC ---
showmount -e 100.90.200.53   # verify from the Mac: /srv/nfs  100.64.0.0/10 192.168.1.0/24
mkdir -p ~/nfs
echo '100.90.200.53:/srv/nfs /Users/joe/nfs nfs rw,resvport,tcp,vers=3,soft,intr 0 0' | sudo tee -a /etc/fstab   # ONCE
sudo automount -cv           # re-read the maps => trigger put on ~/nfs
ls ~/nfs                     # 1st access mounts it: lost+found  workspace
mount | grep nfs             # verify: 100.90.200.53:/srv/nfs on /Users/joe/nfs (nfs, ...)
```

## 8.1 Tailscale on the Mac (Homebrew formula, not the app)

1. `brew install tailscale`
[NO sudo] installs the CLI + the `tailscaled` daemon.

2. `sudo brew services start tailscale`
[sudo needed] ONLY ONCE, NOT every boot.
- creates `/Library/LaunchDaemons/sh.brew.tailscale.plist`
- `RunAtLoad` = launchd starts `tailscaled` at every boot, b4 login
- `KeepAlive` = launchd restarts it if it crashes

3. Log in once (`tailscale up`, open the printed link), then `tailscale status`
[NO sudo] ✅ lists all 3 devices with their 100.x IPs

## 8.2 Server: allow the whole tailnet in /etc/exports

1. `id -u; id -g` (on the server)
[NO sudo] ✅ `1000` `1000`. If different, change `anonuid`/`anongid` below.

2. `sudo nano /etc/exports`, add the range to the END of the existing /srv/nfs line:
`/srv/nfs  192.168.1.0/24(...)  100.64.0.0/10(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)`
- keep the `192.168.1.0/24(...)` part as it is
- no space between the range and the `(`
- `100.64.0.0/10` = Tailscale's whole range (100.64.0.0 - 100.127.255.255) => any device in my tailnet
- the server is NOT a client, so its own IP doesn't need an entry
- `all_squash,anonuid=1000` = Mac's UID is 501, Linux's is 1000 => files written from the Mac are owned by joe

3. `sudo exportfs -ra && sudo exportfs -v`
[sudo needed] ✅ /srv/nfs is listed for both 192.168.1.0/24 and 100.64.0.0/10

4. From the Mac: `showmount -e 100.90.200.53`
[NO sudo] ✅ `/srv/nfs   100.64.0.0/10 192.168.1.0/24`

Why a 100.x IP can't be faked:
- Tailscale on the server adds a firewall rule: drop packets from `100.64.0.0/10` that did NOT come in on `tailscale0`
- check it: `sudo iptables -S ts-input` => `-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP`
- `tailscale0` = virtual network interface (TUN device) on the SERVER, not a VLAN
- a packet only gets into the server's `tailscale0` if the server's `tailscaled` can decrypt it (WireGuard)
- it can only decrypt packets from peers whose keys it got from MY tailnet's coordination server
- other tailnets can reuse the same 100.x IPs, but their devices aren't my server's peers
  => their packets arrive on `wlan0`/`eth0` and get dropped
- like 2 buildings both with a "Room 101": same number, but my key only opens my building
- the real limit = who is in my tailnet. Sharing the server or inviting users changes that
- caveats:
  - if `tailscaled` is stopped on the server, the drop rule is gone
  - LAN devices can always use the 192.168.1.0/24 entry anyway

## 8.3 Mac: one fstab line (autofs mounts on first access)

How it works: `/etc/auto_master` has `/-  -static`
- `/-` = direct map => each entry gives its own full path (vs `/home auto_home` = entries inside 1 parent folder)
- `-static` = built-in map that reads `/etc/fstab`
- => automountd puts a trigger on each fstab path at boot; the 1st access mounts the share, and it unmounts after 1 hour unused (default `-t 3600`)

1. `mkdir -p ~/nfs`
[NO sudo] makes the mount point.

2. `echo '100.90.200.53:/srv/nfs /Users/joe/nfs nfs rw,resvport,tcp,vers=3,soft,intr 0 0' | sudo tee -a /etc/fstab`
[sudo needed] creates /etc/fstab (didn't exist b4). RUN ONLY ONCE.
- use the 100.x IP, NOT the MagicDNS name: automountd can fail to resolve MagicDNS names
- `resvport` = connect from a port below 1024; the server requires it (`secure` is the default)
- `vers=3,tcp` = NFSv3 over TCP
- `soft,intr` = if the server is off, you get an error instead of Finder freezing

3. `sudo automount -cv`
[sudo needed] re-reads /etc/auto_master + its maps (incl. /etc/fstab through `-static`), then updates the triggers.
- does NOT remount anything. It only adds triggers for new entries + removes triggers for entries that are gone
- the actual NFS mount only happens on the next access to ~/nfs
- `-c` = tell automountd to flush its cache, so it doesn't use the old map contents
- `-v` = verbose, print what it did
- (`-u` = unmount all idle automounted shares; the triggers stay)
- run it after every edit to /etc/fstab or /etc/auto_master

My output:
```
automount: /System/Volumes/Data/home updated (/home -> /System/Volumes/Data/home)
automount: /System/Volumes/Data/Users/joe/nfs mounted (/Users -> /System/Volumes/Data/Users)
automount: no unmounts
```
- line 1 = macOS's built-in `/home` map was refreshed. Unrelated to NFS
- line 2 = the TRIGGER was put on ~/nfs. NFS isn't mounted yet
- `/Users -> /System/Volumes/Data/Users` = since Catalina the disk is split into a read-only system volume + a writable Data volume
  => /Users is a shortcut to its real place on the Data volume
- `no unmounts` = no old entries to remove

4. `ls ~/nfs`
[NO sudo] ✅ `lost+found  workspace`. The 1st `ls` sets off the trigger, so it can take a second.
- `lost+found` = /srv/nfs is the top folder of its own ext4 partition (Step 5). Normal

5. `mount | grep nfs`
[NO sudo] ✅ 2 lines:
```
map -static on /Users/joe/nfs (autofs, automounted, nobrowse)                          <- trigger
100.90.200.53:/srv/nfs on /Users/joe/nfs (nfs, nodev, nosuid, automounted, nobrowse)  <- real NFS mount
```
- `nobrowse` = hidden from Finder's sidebar. In Finder: Cmd+Shift+G => `~/nfs`, then drag the folder into the sidebar

After a reboot, nothing to run:
- `tailscaled` starts at boot (8.1)
- automountd reads /etc/fstab + puts the trigger on ~/nfs
- the 1st `ls ~/nfs` (or opening it in Finder) mounts it
  => doesn't matter if the tailnet isn't up yet at boot; the mount is just tried again on next access

If it fails:
- `Permission denied` => the request didn't come from a port below 1024; add `insecure` to the `100.64.0.0/10(...)` options on the server + `sudo exportfs -ra`
- files hang or show lock errors => add `locallocks` to the fstab options + `sudo automount -cv`
- `ls ~/nfs` is empty with no NFS line in `mount` => `cat /etc/fstab` to check the line, then `sudo automount -cv`
- undo: `sudo nano /etc/fstab`, delete the line, then `sudo automount -cv`

# Troubleshooting: git breaks when run FROM THE MAC on a repo in ~/nfs

Happened on 2026-12-23, running git on the Mac in `~/nfs/workspace/DEV_GRIND/notes` (Step 8 mount).
2 separate problems, with 2 different causes.

## Problem 1: `fatal: detected dubious ownership in repository`

```
fatal: detected dubious ownership in repository at '/Users/joe/nfs/workspace/DEV_GRIND/notes'
```
- `ls -l ~/nfs` shows every file as owned by `1000 1000`, not `joe`
- my UIDs: server = 1000, Ubuntu VM = 1000, Mac = **501** => only the Mac doesn't match

Why `all_squash` doesn't fix it:
- squashing happens on the SERVER: every request from the Mac is treated as UID 1000 => read/write works, new files are owned by joe ✅
- on the Mac, my processes (shell, git) still run as 501. Squashing doesn't change my local UID
- the server reports each file's real owner (1000) => the Mac shows `1000` (it has no user with that UID)
- git's ownership check runs ON THE MAC: repo owner 1000 ≠ my UID 501 => refuses
  - it protects against running another user's git hooks + config

| Check | Done by | Sees me as | Result |
|---|---|---|---|
| can I read/write the file? | server | 1000 (squashed) | allowed ✅ |
| who owns the file (`ls -l`)? | server reports, Mac shows | owner = 1000 | shows `1000` |
| is this repo mine? (git) | Mac | me = 501 vs owner = 1000 | dubious ownership ❌ |

Why my company's NFS mount doesn't have this:
- a central user directory (LDAP / Active Directory) => same UID on every machine
- file owner = my UID everywhere, no `all_squash` needed, usually Linux clients (=> no `._` files either)

Fix (on the Mac; safe since I'm the only user):
`git config --global --add safe.directory '/Users/joe/nfs/*'`
- `/*` = trust every repo under ~/nfs (needs a recent git; older git = one line per repo)
- 1-time bypass without changing config: `git -c safe.directory='*' status`
- check it: `git config --global --get-all safe.directory` => `/Users/joe/nfs/*`

What `safe.directory` means = "I trust these repos, even though their owner isn't me":
- only MY trust: it's in my `~/.gitconfig`, so it only affects git run by me (UID 501) on this Mac. Other users on the Mac are still blocked
- only skips git's "is the owner me?" check. It does NOT change who can read/write the files: the server still decides that (`/etc/exports` + `all_squash`)
- what the check protects against: a repo's `.git/config` + `.git/hooks/` can make git run programs
  => if someone else owns the repo, they could plant a hook that runs AS ME on my next `git status`
- safe here: the owner (UID 1000) is my own Linux user + nobody else writes to the share
- would be UNSAFE if other people could write to the share

Not worth it:
- making the UIDs match (Linux joe => 501 or Mac => 1000): every file has to be re-owned, and Ubuntu's login screen hides users with UID < 1000
- NFSv4 ID mapping (match by user NAME instead of number, like a company does): settings on both sides, and macOS NFSv4 is flaky

## Problem 2: `._` files inside `.git` => `non-monotonic index`, "would be overwritten"

```
error: non-monotonic index .git/objects/pack/._pack-f1c30c6ea42926c593d89d453f267d0b0afef3d8.idx
error: Your local changes to the following files would be overwritten by checkout:
	nfs_plan.md
error: could not detach HEAD
```
- the 2nd error came even though `nfs_plan.md` was byte-for-byte the same as the commit

Cause:
- macOS gives files extended attributes (xattrs), e.g. `com.apple.provenance` (see them: `ls -l@ <file>`)
- NFSv3 can't store xattrs => macOS writes them into a separate **AppleDouble** file `._<name>` next to the file
  - starts with the bytes `00051607` (check: `xxd -l 4 -p <file>`)
- git on the Mac writes lots of files into `.git` => a `._` copy appears next to each of them:
  - `objects/pack/._pack-*.idx` => git reads it as a real pack index => `non-monotonic index`
  - `refs/heads/._master` => git sees a branch named `._master`
  - `._index` => git's index (list of tracked files) gets confused => false "would be overwritten"
- has nothing to do with UIDs, so Problem 1's fix doesn't help here
- also slow: my commit started git's automatic repack (`git maintenance`) of a 130MB pack over NFS => took minutes

Clean up (only deletes AppleDouble files, checked by their first 4 bytes):
```bash
cd ~/nfs/workspace/DEV_GRIND/notes/.git
find . -name '._*' -type f | while read -r f; do
  [ "$(xxd -l 4 -p "$f")" = "00051607" ] && rm -f "$f" && echo "removed $f"
done
```
- they come back every time git on the Mac writes into `.git`, so cleaning up isn't a fix

Fix: DON'T run git from the Mac on repos in ~/nfs. Run it on the server instead (its own disk => no `._` files, fast):
- VS Code Remote-SSH to `joe@100.90.200.53` => edit, build + run git directly on the server
- or `ssh joe@100.90.200.53`, then git in `~/Desktop/DEV_GRIND/...`
- ~/nfs on the Mac = fine for opening/editing files in Finder or Mac apps, just no git
- `._<file>` next to normal files (e.g. `._nfs_plan.md`) is harmless; add `._*` to `.gitignore` so they're never committed

---

# Troubleshooting: server's ethernet says "connected" but has no internet (2026-12-23)

Symptoms (USB ethernet adapter `enx00e04c4d71c8` plugged in while wifi `wlo1` is also on):
- `nmcli device status` => both "connected"
- turn wifi off => internet is gone
- over ethernet, the router (192.168.1.254) answers pings, but 1.1.1.1 doesn't
- `ip route show default` => only has a `dev wlo1` line, nothing for ethernet

Cause:
- no default route on ethernet = the laptop doesn't know how to get past the router through it, so all internet traffic was using wifi
- why the route was missing (likely, the logs don't say it directly): a false IP conflict with itself
  - wifi + ethernet are on the same network (192.168.1.0/24)
  - ethernet gets 192.168.1.51 => NetworkManager asks the network "is anyone using this IP?" (ARP)
  - Linux lets ANY network card answer for ANY IP the machine has (`arp_ignore=0`) => the wifi card answers "yes, me"
  - log: `conflict detected for IP address 192.168.1.51 with host 80:91:33:A1:DC:CF` <= that's `wlo1`'s own MAC address
- the cable, adapter + router port were fine

Fix (worked): reconnect ethernet
```bash
nmcli device disconnect enx00e04c4d71c8; nmcli device connect enx00e04c4d71c8   # [NO sudo]
ip route show default    # ✅ has a `dev enx00e04c4d71c8 ... metric 100` line (lower metric wins, wifi = 600)
ip route get 1.1.1.1     # ✅ says `dev enx00e04c4d71c8`
```
- can come back after replugging the adapter, toggling wifi or a reboot

Prevent it (NOT applied or tested yet): make each card answer only for its own IP
```bash
printf 'net.ipv4.conf.all.arp_ignore=1\nnet.ipv4.conf.all.arp_announce=2\n' | sudo tee /etc/sysctl.d/90-arp.conf
sudo sysctl --system
```
- then reconnect ethernet once
- undo: `sudo rm /etc/sysctl.d/90-arp.conf`, then reboot
- or just keep wifi off while ethernet is plugged in

What it means for NFS:
- the server has a different home IP per card: wifi = 192.168.1.231, ethernet = 192.168.1.51
  => with wifi off, anything that uses 192.168.1.231 (mounts, ssh) stops working
- use the Tailscale address 100.90.200.53 instead, it stays the same on both
- for a fixed home IP on ethernet, add a 2nd DHCP reservation in the router for the adapter's MAC `00:e0:4c:4d:71:c8` (7.1 only reserves the wifi one)

Speed, measured on the server (50MB download, 3 runs each):

| | Ethernet | Wifi (5 GHz) |
|---|---|---|
| Download | 465-796 Mbps | 273-374 Mbps |
| Ping to router | 1.0 ms | 5.3 ms |
| Ping to 1.1.1.1 | 3.1 ms | 12.9 ms |
