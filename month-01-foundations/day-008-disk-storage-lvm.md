# Day 008: Disks, Storage & LVM | দিন ০৮: ডিস্ক, স্টোরেজ ও LVM

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 007](day-007-packages-systemd.md) | [🏠 Home](../README.md) | [Day 009 ➡️](day-009-linux-troubleshooting.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand disks, partitions and filesystems | ডিস্ক, পার্টিশন ও ফাইলসিস্টেম বোঝা
- Mount disks permanently with `/etc/fstab` | `/etc/fstab` দিয়ে স্থায়ীভাবে মাউন্ট
- Use LVM to resize storage without downtime | LVM দিয়ে ডাউনটাইম ছাড়া স্টোরেজ বাড়ানো
- Troubleshoot "disk full" problems | "ডিস্ক ফুল" সমস্যা সমাধান

---

## 📖 1. The Storage Stack | স্টোরেজ স্ট্যাক

**English:** In the cloud you will attach new disks to servers (for example AWS EBS volumes) and must format and mount them yourself. Understanding the layers is essential.
**বাংলা:** ক্লাউডে আপনি সার্ভারে নতুন ডিস্ক যুক্ত করবেন (যেমন AWS EBS) এবং নিজেকেই ফরম্যাট ও মাউন্ট করতে হবে। তাই স্তরগুলো বোঝা জরুরি।

```mermaid
flowchart TB
    A["💽 Physical disk<br/>/dev/sdb, /dev/nvme1n1"] --> B["🧩 Partition<br/>/dev/sdb1"]
    B --> C["🗂️ Filesystem<br/>ext4 / xfs"]
    C --> D["📁 Mount point<br/>/data"]
    D --> E["👤 Applications read/write files"]
```

| Term | English | বাংলা |
|------|---------|-------|
| Block device | Raw disk seen by the kernel | কার্নেল যে কাঁচা ডিস্ক দেখে |
| Partition | A slice of a disk | ডিস্কের একটি অংশ |
| Filesystem | How files are organized (ext4, xfs) | ফাইল কীভাবে সাজানো থাকবে |
| Mount | Attach a filesystem to a directory | ফাইলসিস্টেমকে ডিরেক্টরিতে যুক্ত করা |
| inode | Metadata record for each file | প্রতিটি ফাইলের মেটাডেটা রেকর্ড |

## 🔎 2. Inspecting Storage | স্টোরেজ পরিদর্শন

```bash
lsblk                    # Tree of disks & partitions | ডিস্ক ও পার্টিশনের ট্রি
lsblk -f                 # With filesystem & UUID | ফাইলসিস্টেম ও UUID সহ
df -hT                   # Mounted FS usage + type | ব্যবহার ও ধরন
df -i                    # inode usage | inode ব্যবহার
sudo blkid               # UUIDs | UUID দেখুন
mount | grep -E "^/dev"  # Current mounts | বর্তমান মাউন্ট
```

---

## 🛠️ Hands-on Lab 1: Practice Safely with a Loop Device | হাতে-কলমে ১: লুপ ডিভাইস দিয়ে নিরাপদ অনুশীলন

**English:** We don't want to break your real disk, so we'll create **fake disks from files** (loop devices). The commands are exactly the same as on real cloud disks.
**বাংলা:** আসল ডিস্ক নষ্ট না করতে আমরা **ফাইল থেকে নকল ডিস্ক** (loop device) বানাব। কমান্ডগুলো আসল ক্লাউড ডিস্কের মতোই।

```bash
# Create a 1GB fake disk | ১GB নকল ডিস্ক
sudo mkdir -p /lab && cd /lab
sudo fallocate -l 1G disk1.img
DEV=$(sudo losetup -fP --show disk1.img)   # e.g. /dev/loop5
echo $DEV

# Format with ext4 | ext4 দিয়ে ফরম্যাট
sudo mkfs.ext4 $DEV

# Mount it | মাউন্ট
sudo mkdir -p /data
sudo mount $DEV /data
df -h /data
echo "hello" | sudo tee /data/test.txt
```

### Permanent mount with /etc/fstab | স্থায়ী মাউন্ট

```bash
UUID=$(sudo blkid -s UUID -o value $DEV)
echo "UUID=$UUID  /data  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
sudo umount /data
sudo mount -a          # Test fstab, no errors = OK | কোনো এরর না = ঠিক আছে
df -h /data
```

```text
UUID=xxxx   /data   ext4   defaults,nofail   0   2
   │          │       │          │           │   └─ fsck order | চেক ক্রম
   │          │       │          │           └──── dump (backup) flag
   │          │       │          └──────────────── options (nofail = boot even if missing)
   │          │       └─────────────────────────── filesystem type
   │          └─────────────────────────────────── mount point
   └────────────────────────────────────────────── device (use UUID, not /dev/sdX!)
```

> ⚠️ **Always run `mount -a` after editing fstab.** A broken fstab can stop the server from booting. Use `nofail` for extra disks.
> fstab এডিট করার পর **সবসময় `mount -a` চালান।** ভুল fstab সার্ভারের বুট আটকে দিতে পারে।

## 🧱 3. LVM: Logical Volume Manager | LVM

**English:** Plain partitions are hard to resize. **LVM** adds a flexible layer: you pool many disks into a **Volume Group** and carve **Logical Volumes** from it. You can grow them online, add disks later and take snapshots.

**বাংলা:** সাধারণ পার্টিশনের আকার বদলানো কঠিন। **LVM** একটি নমনীয় স্তর যোগ করে: অনেক ডিস্ককে একটি **Volume Group**-এ জমা করে সেখান থেকে **Logical Volume** তৈরি করা যায়। চলমান অবস্থায় আকার বাড়ানো, পরে ডিস্ক যোগ করা ও স্ন্যাপশট নেওয়া যায়।

```mermaid
flowchart TB
    subgraph PV["Physical Volumes (PV)"]
        d1["/dev/loopA"]
        d2["/dev/loopB"]
    end
    d1 --> VG["🗄️ Volume Group (VG)<br/>vg_data = pool of space"]
    d2 --> VG
    VG --> LV1["📦 LV: lv_app<br/>→ /app"]
    VG --> LV2["📦 LV: lv_logs<br/>→ /logs"]
```

## 🛠️ Hands-on Lab 2: LVM | হাতে-কলমে ২: LVM

```bash
sudo apt install -y lvm2
cd /lab
sudo fallocate -l 1G a.img && sudo fallocate -l 1G b.img
A=$(sudo losetup -fP --show a.img); B=$(sudo losetup -fP --show b.img)

sudo pvcreate $A $B                         # 1. Physical volumes
sudo vgcreate vg_data $A                    # 2. Volume group (only disk A first)
sudo lvcreate -n lv_app -L 500M vg_data     # 3. Logical volume 500MB
sudo mkfs.ext4 /dev/vg_data/lv_app
sudo mkdir -p /app && sudo mount /dev/vg_data/lv_app /app
df -h /app                                  # ~500M

# 🚀 Need more space? Add disk B and grow ONLINE | আরও জায়গা? ডিস্ক B যোগ করে চলমান অবস্থায় বাড়ান
sudo vgextend vg_data $B
sudo lvextend -r -L +1G /dev/vg_data/lv_app # -r = also resize filesystem
df -h /app                                  # ~1.5G — no unmount needed! 🎉

sudo pvs; sudo vgs; sudo lvs                # Summaries | সারাংশ
```

### Cleanup | পরিষ্কার

```bash
sudo umount /app /data
sudo lvremove -y vg_data/lv_app && sudo vgremove -y vg_data && sudo pvremove $A $B
sudo losetup -D
sudo sed -i '\#/data#d' /etc/fstab          # Remove our fstab line | fstab লাইন মুছুন
sudo rm -rf /lab
```

## 🚨 4. Troubleshooting "Disk Full" | "ডিস্ক ফুল" সমস্যা

```mermaid
flowchart TD
    A["App error: No space left on device"] --> B{"df -h shows 100%?"}
    B -- Yes --> C["du -xh / --max-depth=1 | sort -h<br/>find biggest dirs"]
    C --> D["Usual suspects: /var/log, docker images, old backups"]
    B -- No --> E{"df -i shows 100% inodes?"}
    E -- Yes --> F["Millions of tiny files<br/>find / -xdev -type f | cut -d/ -f2 | sort | uniq -c"]
    E -- No --> G["Deleted file still open by a process<br/>sudo lsof +L1 → restart that process"]
```

```bash
sudo du -xh / --max-depth=1 2>/dev/null | sort -h | tail
sudo find / -xdev -type f -size +500M 2>/dev/null       # Files > 500MB
sudo lsof +L1                                            # Deleted-but-open files
sudo journalctl --vacuum-size=200M                       # Shrink journal
docker system prune -a                                   # (later) clean Docker
```

**English:** A classic trap: you delete a huge log file but `df` still shows the disk full. A running process still holds the file open. Restart that process, or truncate the file instead of deleting it: `> /var/log/big.log`.

**বাংলা:** একটি ক্লাসিক ফাঁদ: বড় লগ ফাইল মুছলেন কিন্তু `df` এখনও ফুল দেখাচ্ছে — কারণ কোনো প্রসেস ফাইলটি খুলে রেখেছে। প্রসেসটি রিস্টার্ট করুন, অথবা ফাইল না মুছে খালি করুন: `> /var/log/big.log`।

---

## ✅ Exercises | অনুশীলন

1. Create a 2GB loop disk, format it with **xfs** and mount it at `/backup`. | ২GB লুপ ডিস্ক xfs দিয়ে ফরম্যাট করে `/backup`-এ মাউন্ট করুন।
2. Using LVM, create two LVs (`lv_web` 300M, `lv_db` 300M) from one VG. | একটি VG থেকে দুটি LV তৈরি করুন।
3. Write a script that alerts when any mounted filesystem is above 85%. | কোনো ফাইলসিস্টেম ৮৫%-এর বেশি হলে সতর্ক করার স্ক্রিপ্ট লিখুন।

<details>
<summary>✔️ Solution #3 | সমাধান #৩</summary>

```bash
#!/bin/bash
df -hP | awk 'NR>1 {gsub("%","",$5); if ($5 > 85) print "⚠️ " $6 " is at " $5 "%"}'
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why use UUIDs in `/etc/fstab` instead of `/dev/sdb1`? | fstab-এ কেন UUID ব্যবহার করবেন?
2. `df` says the disk is full but `du` shows much less. Why? | `df` ফুল দেখায় কিন্তু `du` কম দেখায় — কেন?
3. Explain PV, VG and LV. | PV, VG ও LV ব্যাখ্যা করুন।
4. How do you extend a filesystem on a cloud server after increasing the EBS volume size? | EBS আকার বাড়ানোর পর ফাইলসিস্টেম কীভাবে বাড়াবেন? *(`growpart` + `resize2fs`/`xfs_growfs`)*

## 📚 Resources | রিসোর্স

- [Red Hat: LVM guide](https://www.redhat.com/sysadmin/lvm-vs-partitioning)
- [AWS: Extend a Linux filesystem](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)

---

[⬅️ Day 007](day-007-packages-systemd.md) | [🏠 Home](../README.md) | [Day 009 ➡️](day-009-linux-troubleshooting.md)
