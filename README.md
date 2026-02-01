# Linux Cleanup & Teardown Lab

**Cleanup + Tear Down (Audit → Remove → AWS + Terraform Destroy)**

In this lab, I practiced **cleanly reversing everything** I created during previous Linux labs — auditing the system, removing users/groups, safely unmounting storage, cleaning `/etc/fstab`, detaching + deleting AWS EBS volumes, and finally running **`terraform destroy`** to tear down cloud resources safely.

This lab focuses on **operational hygiene**: leaving **zero residual state**, minimising blast radius, and proving teardown can be done **predictably** and **safely**.

---

## 📋 Lab Overview

**Goal:**

* Become root safely
* Audit the system for leftover lab artifacts (e.g., files like `f3`)
* Delete lab users and groups in an **idempotent** way
* Unmount `/data`, remove the mount point, and clean `/etc/fstab` non-interactively
* Detach + delete EBS volume
* Destroy the remaining AWS infrastructure using Terraform

**Learning Outcomes:**

* Understand Linux streams (`stdin`, `stdout`, `stderr`) and why `2>/dev/null` matters
* Use `find` safely at filesystem root without noisy permission errors
* Apply idempotent cleanup patterns (`|| true`) for automation safety
* Remove `/etc/fstab` entries safely using `sed` + versioned backups
* Safely delete mount points using `rmdir` (only removes empty directories)
* Understand AWS “unmounted in Linux” ≠ “detached in AWS”
* Perform full teardown: EBS → Terraform destroy

---

## 🛠 Step-by-Step Journey

### Step 1: Become Root Safely

**Command:**

```bash
sudo -i
```

* Starts an interactive root shell
* Ensures full permissions for system cleanup tasks

---

### Step 2: Audit the System — Find Any `f3` Files (Clean Output)

**Command:**

```bash
find / -name f3 2>/dev/null
```

**Explanation (important concepts):**

* `find /` → searches from the root directory and walks the entire filesystem tree
* `-name f3` → matches files named exactly `f3` (case-sensitive)
* `2>/dev/null` → redirects **stderr** to the “black hole” so permission errors don’t spam the terminal

✅ Linux streams reminder:

| Stream | Number | Meaning       |
| -----: | :----: | ------------- |
|  stdin |   `0`  | input         |
| stdout |   `1`  | normal output |
| stderr |   `2`  | errors        |

So:

* `2>/dev/null` redirects **errors**
* `1>/dev/null` redirects **normal output**
* If you omit the number, `>` defaults to **stdout (1)**

📌 Extra power tip: search only files (not directories)

```bash
find / -type f -name f3 2>/dev/null
```

**Example match found:**

* `/usr/lib/.build-id/.../f3`

---

### Step 3: Delete Lab Users (Idempotent Cleanup)

**Command pattern:**

```bash
userdel -r user1 || true
```

**Why this pattern matters:**

* `userdel` deletes a user
* `-r` removes home directory + mail spool
* `||` means: run the right side **only if** the left side fails
* `true` does nothing and always returns success

✅ Result:

> “Try to delete the user. If it doesn’t exist, don’t crash — continue.”

This is extremely useful in automation (especially when `set -e` is enabled).

Repeat for all lab users (example shown in transcript):

```bash
userdel -r user2 || true
userdel -r user3 || true
userdel -r user4 || true
userdel -r user5 || true
```

**Verification:**

```bash
id user1
```

Expected:

* `no such user`

---

### Step 4: Delete Lab Groups (Also Idempotent)

**Command pattern:**

```bash
groupdel app || true
```

Repeat for the groups created in your labs:

```bash
groupdel aws || true
groupdel database || true
groupdel devops || true
```

**Verification:**

```bash
getent group devops
```

Expected:

* No output (group removed)

---

### Step 5: Clean `/etc/fstab` Non-Interactively (Safe + Versioned Backup)

**Goal:** remove the `/data` persistent mount entry without opening `vi`

You chose `sed` and added a **versioned backup** (best practice).

**Command:**

```bash
sudo sed -i.pre-unmount '/\/data/d' /etc/fstab
```

**Breakdown:**

* `sudo` → required (boot-critical file)
* `sed` → stream editor (perfect for automation)
* `-i.pre-unmount` → edits in place **and** creates a backup file first:

  * `/etc/fstab.pre-unmount`
* `'/\/data/d'` → delete any line that matches `/data`

  * `/` is a delimiter in sed, so it’s escaped as `\/`
* `/etc/fstab` → file being edited

**Verification:**

```bash
cat /etc/fstab
```

Expected:

* the `/data` line is gone

📌 Rollback command if needed:

```bash
sudo cp /etc/fstab.pre-unmount /etc/fstab
```

---

### Step 6: Unmount `/data` and Remove the Mount Directory Safely

**Unmount:**

```bash
sudo umount /data
```

**Remove mount point directory (safe choice):**

```bash
sudo rmdir /data
```

Why `rmdir` is safer than `rm -rf`:

* it only deletes the directory if it’s **empty**
* prevents accidental deletion if something still exists there

---

### Step 7: Confirm `/data` Is Gone (Fast “Proof” Check)

**Command:**

```bash
df -h | grep /data || echo "/data unmounted"
```

**What this does:**

* if `grep /data` finds a match → `/data` is still mounted
* if it finds nothing (exit code != 0) → the `echo` runs

✅ Plain English:

> “Show `/data` if it exists. Otherwise, tell me it’s unmounted.”

---

### Step 8: Detach + Delete the EBS Volume (AWS Side)

**Key concept:**
Linux unmounting does **not** equal AWS detaching.

* Linux cares about mount state
* AWS cares whether the volume is still **attached** to the instance

In AWS Console:

* **EBS → Volumes**
* Select the volume
* **Actions → Detach volume** (not force detach unless necessary)

You encountered:

* Detach grayed out
* Force detach available

✅ Root cause:
AWS still considered the volume “in use” as an attachment, not based on Linux mount state.

What resolved it:

* a refresh / short wait, then normal detach became available

Then:

* Delete the volume after detaching

---

### Step 9: Final Tear Down — Terraform Destroy

**Command:**

```bash
terraform destroy
```

* Confirm with `yes`
* Ensures no orphaned cloud resources remain

✅ End state:

* users/groups removed
* `/data` unmounted + directory removed
* `/etc/fstab` cleaned safely
* EBS detached + deleted
* AWS infra destroyed via Terraform

---

## ✅ Key Commands Summary

| Task                               | Command                                           |  
| ---------------------------------- | ------------------------------------------------- | 
| Become root                        | `sudo -i`                                         |
| Find file safely from root         | `find / -name f3 2>/dev/null`                     |  
| Delete user + home safely          | `userdel -r user1 true`                           |   
| Delete group safely                | `groupdel devops true`                            |   
| Remove `/data` fstab line + backup | `sudo sed -i.pre-unmount '/\/data/d' /etc/fstab`  |  
| Unmount                            | `sudo umount /data`                               |  
| Remove mount dir safely            | `sudo rmdir /data`                                |  
| Confirm unmounted                  | `df -h \| grep /data \|\| echo "/data unmounted"` |   
| Tear down infra                    | `terraform destroy`                               |  

---

## 💡 Notes / Tips

* `2>/dev/null` is the difference between **useful output** and terminal spam when searching `/`
* `|| true` makes cleanup **idempotent** — safe to run repeatedly in automation
* Always back up `/etc/fstab` before modifying it (boot-critical)
* Prefer `rmdir` for mount-point removal — it fails safely if directory isn’t empty
* AWS detach state is independent from Linux mount state — AWS only cares about attachment

---

## 📌 Lab Summary

| Step                         | Status | Key Takeaway                                |   
| ---------------------------- | ------ | ------------------------------------------- | 
| Root access                  | ✅      | Cleanup requires elevated privileges        |  
| System audit                 | ✅      | `find / ... 2>/dev/null` removes noise      |   
| Remove users                 | ✅      | `userdel -r ... true` = safe teardown       |   
| Remove groups                | ✅      | Idempotent group deletion for automation    |  
| Clean fstab                  | ✅      | `sed -i.backup` = safe, reversible changes  | 
| Unmount + delete mount point | ✅      | `umount` + `rmdir` prevents unsafe deletion |   
| Detach + delete EBS          | ✅      | AWS attachment ≠ Linux mount                |  
| Terraform destroy            | ✅      | No orphaned cloud resources                 |  
