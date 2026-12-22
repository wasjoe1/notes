# increase size
- issue: Ubunutu guest OS hosted on my mac OS was only allocated 20GB of storage
- solution: needed to increase the virtual hard drive + expand the gues OS's partition

## On VMware
click on the spanner icon > processors & memory > choose the storage allocated (virtual hard drive size) > apply

## inside the image
1. open terminal
2. `lsblk` - to see dusk & partition layout
```bash
joe@joe-ubuntu-vm:~$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0         7:0    0     4K  1 loop /snap/bare/5
...
sr0          11:0    1   3.7G  0 rom  /media/joe/Ubuntu 24.04.5 LTS arm64
nvme0n1     259:0    0    50G  0 disk 
├─nvme0n1p1 259:1    0   953M  0 part /boot/efi
└─nvme0n1p2 259:2    0  19.1G  0 part /
```
- `nvme0n1`: main disk/ virtual NVMe SSD
- `nvme0n1p1`: partition 1; EFI system partition holding bootloader files to start ubuntu
- `nvme0n1p2`: main root partition

* becoz p2 was created when the drive was 20Gb mark, partition boundary still stops at 20GB mark
* 30 GB is raw, unpartitioned space sitting after p2

3. 
`sudo growpart /dev/nvme0n1 2`: update disk parition table for partition to claim unallocated space
- `growpart` edits disk's parition table to extend a partition into contiguous unallocated space immediately following it
- `/dev/nvme0n1` target disk device to modify the partition table (needs to mod the partition table of the whole disk)
- `2` partition number on `/dev/nvme0n1` to expand

`sudo resize2fs /dev/nvme0n1p2`: initialize ext4 fs metadata structs (block groups, bitmaps, inode tables etc.) across newly added blocks
- `resize2fs` updates the ext4 fs structures (bitmaps, inode tables etc.) to match the new size of the underlying partition
- `/dev/nvme0n1p2` specific partition device containing the filesystem to expand

* 1 partition contains 1 fs; each fs uses its own internal DS & architecture to organize bytes on disk (ext4 etc.)
* a partition is just a contiguous range of logical block addresses(LBAs) defined in the disk's partition table;
    when a partition is being formatted, a specific fs metadata layout is written onto that range of blocks;
    so, a single HD can hold different fs in different partitions & the OS must have a matching fs driver (i.e. ext4, FAT32 APFS or NTFS) to read & write the blocks inside each partition

`lsblk -f` - can see exact fs type on each partition

4. `df -h <path>` - check actual storage usage

```bash
# growpart
joe@joe-ubuntu-vm:~$ sudo growpart /dev/nvme0n1 2
[sudo] password for joe: 
Sorry, try again.
[sudo] password for joe: 
CHANGED: partition=2 start=1953792 old: size=39987200 end=41940991 new: size=102903775 end=104857566

# resize
joe@joe-ubuntu-vm:~$ sudo resize2fs /dev/nvme0n1p2
resize2fs 1.47.0 (5-Feb-2023)
Filesystem at /dev/nvme0n1p2 is mounted on /; on-line resizing required
old_desc_blocks = 3, new_desc_blocks = 7
The filesystem on /dev/nvme0n1p2 is now 12862971 (4k) blocks long.

# check actual storage growth
joe@joe-ubuntu-vm:~$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2   49G   17G   30G  37% /
```

