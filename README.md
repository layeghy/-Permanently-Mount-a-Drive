# Permanently Mount a Drive on Ubuntu (Quick Tutorial)

This guide explains how to **safely and permanently mount an existing
data drive** on Ubuntu using UUIDs.\
It assumes you **do not want to erase or reformat the drive**.

------------------------------------------------------------------------

## 1. Identify the Disk

List all block devices:

``` bash
lsblk
```

Identify the partition you want to mount (e.g. `/dev/sdb1`).

------------------------------------------------------------------------

## 2. Identify the Filesystem and UUID

``` bash
lsblk -f /dev/sdb1
sudo blkid /dev/sdb1
```

Example output:

    /dev/sdb1: UUID="xxxx-xxxx" TYPE="ext4"

------------------------------------------------------------------------

## 3. Create a Mount Point

Choose a permanent location (commonly `/mnt`):

``` bash
sudo mkdir -p /mnt/media
```

------------------------------------------------------------------------

## 4. Test a Manual Mount (Important)

Before making it permanent, test mounting:

``` bash
sudo mount /dev/sdb1 /mnt/media
```

Verify:

``` bash
df -h | grep media
ls /mnt/media
```

You should see your files.

------------------------------------------------------------------------

## 5. Add Permanent Mount to `/etc/fstab`

Edit fstab:

``` bash
sudo nano /etc/fstab
```

Add **one line** at the bottom (example for ext4):

    UUID=xxxx-xxxx  /mnt/media  ext4  defaults,noatime  0  2

Save and exit.

------------------------------------------------------------------------

## 6. Validate fstab (Critical)

``` bash
sudo umount /mnt/media
sudo mount -a
```

If no errors appear, the configuration is valid.

Reload systemd if prompted:

``` bash
sudo systemctl daemon-reload
```

------------------------------------------------------------------------

## 7. Reboot Test

``` bash
sudo reboot
```

After reboot:

``` bash
df -h | grep media
```

If listed, the drive is permanently mounted.

------------------------------------------------------------------------

## Common Mistakes to Avoid

-   ❌ Using `/dev/sdb1` instead of UUID in fstab
-   ❌ Skipping `mount -a` validation
-   ❌ Editing fstab without a tested manual mount
-   ❌ Rebooting after an fstab error

------------------------------------------------------------------------

## Summary

✔ Identify disk\
✔ Create mount point\
✔ Test mount\
✔ Add UUID to fstab\
✔ Validate\
✔ Reboot test

Your drive is now safely and permanently mounted.
