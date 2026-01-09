# Linux Break & Recovery — Real Incident Report

## Context
This repository documents a **real mistake** I made while studying Linux, and how I recovered the system **without panic, without GUI, and without losing data**.

I was actively studying **Linux storage concepts** (partitions, `mkfs`, mount/umount) when I broke my system configuration. Instead of hiding it, I decided to **document the entire recovery process** as a learning artifact.

This is not a tutorial written after the fact — it’s a **real recovery under pressure**.

---

## What Went Wrong
While studying:
- disk partitions
- filesystems
- `mkfs`
- mount / umount

I caused a system state that made the OS **unstable/unusable**.

No fancy error messages.
No GUI recovery tools.
Just a broken Linux environment.

---

## Constraints
- No graphical environment available
- System accessed **only via TTY**
- No prior “backup tool” setup
- Had to reason everything manually

This forced me to confront **how Linux really works under the hood**.

---

## What I Did (Step by Step)

### 1. Switched to TTY
When the graphical session was no longer reliable, I worked **entirely from TTY**.

This removed all abstractions and forced full control over:
- disks
- mount points
- permissions

---

### 2. Identified the External Disk
Used standard tools (`lsblk`) to **identify the correct external disk**, without assumptions.

Mistake here = data loss. So every step was verified.

---

### 3. Manual Mount
Created mount points and mounted the external disk manually.

This reinforced the mental model:
> A disk is useless until it is mounted into the filesystem tree.

---

### 4. Backup via rsync (from TTY)
I learned — under pressure — how to perform a **real backup** using `rsync`, preserving:
- permissions
- ownership
- system-critical directories

Backed up:
- `/home`
- `/etc/libvirt`
- `/var/lib/libvirt`

No GUI. No progress bars. Just trust in the command and verification afterward.

---

### 5. Safe Umount
Verified that the disk was no longer mounted before disconnecting it.

This step is often skipped — and often the cause of silent corruption.

---

### 6. OS Reinstallation
After confirming the backup integrity:
- downloaded the official **TUXEDO OS ISO**
- reinstalled the operating system cleanly

No attempt to "patch" a broken system blindly.

---

### 7. Restore & Verification
After reinstall:
- restored data
- verified VM configurations
- fixed firmware-level issues (Fn/media keys via BIOS)

System returned to a **clean and functional state**.

---

## Key Lessons Learned

### 1. Backup Is a Skill, Not a Button
GUI backup tools hide complexity.
TTY backups **force understanding**.

Now I know exactly:
- what is backed up
- why
- and how to restore it

---

### 2. Linux Punishes Guessing, Rewards Method
Every command has consequences.
Blind trial-and-error fails.
Structured reasoning works.

---

### 3. Recovery > Fear of Breaking
Once you know how to:
- mount disks
- back up data
- reinstall cleanly

You are **no longer afraid of breaking Linux**.

---

## Why This Repo Exists
This repository is not about perfection.
It’s about:
- learning by breaking
- documenting recovery
- turning mistakes into operational knowledge

> Learning Linux = breaking Linux (on purpose), then fixing it correctly.

---

## Status
- System fully restored
- Backup procedure standardized
- Mental model of Linux storage **permanently upgraded**

---

## Author
Daniele Stedile

Cybersecurity student | Linux learner | Building real competence from the ground up

