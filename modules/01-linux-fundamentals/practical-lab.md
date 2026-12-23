# Module 01 — Practical Lab: Linux Fundamentals

[Back to Module 01 Overview](README.md) · [Study Notes](notes.md) · [Interview Questions](interview-questions.md) · [Project Home](../../README.md)

## Contents

- [Scope of the Lab](#scope-of-the-lab)
- [Verified Lab Environment](#verified-lab-environment)
- [How to Read the Outputs](#how-to-read-the-outputs)
- [Command Results at a Glance](#command-results-at-a-glance)
- [Practical Commands](#practical-commands)
- [Important Command Distinctions](#important-command-distinctions)
- [Troubleshooting Lab: Failed systemd Units](#troubleshooting-lab-failed-systemd-units)
- [Lab Notes and Limitations](#lab-notes-and-limitations)

## Scope of the Lab

This lab documented the Linux environment and performed read-only system inspection in **WSL2 Ubuntu on Windows 11**. It covered:

- Identifying the distribution, kernel, and machine architecture.
- Identifying the default login shell, the current shell process, and PID 1.
- Checking the systemd default target, systemd manager state, and failed units.
- Inspecting the `/var/log` directory listing format.

The verified results are limited to the environment values recorded below and the captured `systemctl --failed` output. The lab was **not** performed on a production VPS or cloud server. No failed systemd unit was deliberately created or fixed. The documented commands are read-only and do not change system configuration.

## Verified Lab Environment

| Item | Verified Result |
|---|---|
| Host OS | Windows 11 |
| Linux Environment | WSL2 Ubuntu |
| Distribution | Ubuntu 26.04.1 LTS |
| Codename | Resolute Raccoon |
| Kernel | 6.6.87.2-microsoft-standard-WSL2 |
| Architecture | x86_64 |
| Default Shell | /bin/bash |
| Current Shell Process | bash |
| Init System | systemd |
| PID 1 | systemd |
| systemd Version | 259.5-0ubuntu3.4 |
| Default Target | graphical.target |
| systemd State | Running |
| Failed Units | 0 |

These values were verified locally in WSL2 Ubuntu on Windows 11. They were not obtained from a production VPS or cloud server.

## How to Read the Outputs

| Label | Meaning |
|---|---|
| **Verified result** | A value recorded from the Module 01 lab environment. |
| **Actual verified output** | Output captured verbatim from the lab. In this module, this applies to the `systemctl --failed` transcript. |
| **Illustrative output** | An example showing command format using verified values where available and `<placeholders>` for fields that were not recorded. It is not a captured transcript. |
| **Standard output** | Normal fixed behavior of a simple command, such as `uname` printing `Linux` on a Linux kernel. |

Raw outputs for all required commands were not preserved in the verified records. Where a full transcript is unavailable, the example is labeled illustrative rather than presented as measured output.

## Command Results at a Glance

| Check | Command | Verified Result |
|---|---|---|
| Distribution and codename | `cat /etc/os-release` | Ubuntu 26.04.1 LTS (Resolute Raccoon) |
| Kernel release | `uname -r` | `6.6.87.2-microsoft-standard-WSL2` |
| Kernel/system summary | `uname -a` | Kernel `6.6.87.2-microsoft-standard-WSL2` and architecture `x86_64`; full line not recorded |
| Kernel name | `uname` | `Linux` (standard output) |
| Machine architecture | `uname -m` | `x86_64` |
| Default login shell | `echo $SHELL` | `/bin/bash` |
| Current shell process | `ps -p $$ -o comm=` | `bash` |
| PID 1 command | `ps -p 1 -o comm=` | `systemd` |
| Default systemd target | `systemctl get-default` | `graphical.target` |
| systemd manager state | `systemctl status` | Running; `0` failed units |
| Failed systemd units | `systemctl --failed` | `0 loaded units listed` (actual verified output) |
| systemd version | Recorded environment value | `259.5-0ubuntu3.4` |
| `/var/log` directory listing | `ls -lah /var/log` | Raw listing not recorded; see illustrative template below |

## Practical Commands

### 1. `cat /etc/os-release`

**Purpose:** Displays the operating system identification file `/etc/os-release`, which describes the Linux distribution rather than the kernel.

**Example output (illustrative excerpt using verified values):**

```text
PRETTY_NAME="Ubuntu 26.04.1 LTS"
VERSION="26.04.1 LTS (Resolute Raccoon)"
```

> The exact raw file was not preserved. A real `/etc/os-release` contains additional fields and may format them differently. The verified values are the distribution **Ubuntu 26.04.1 LTS** and codename **Resolute Raccoon**.

**Information provided:** Distribution name, version, codename, and other identification fields such as distribution ID and related distributions.

**How a DevOps Engineer uses it:** Confirms the operating system, release, and codename before installing packages, adding repositories, planning upgrades, or checking whether a system is on a supported LTS release. It is also used in scripts and inventory tools that need reliable distribution detection.

**Important distinction:** This file identifies the **distribution**. It does not tell you the kernel version; use `uname -r` for that.

---

### 2. `uname -r`

**Purpose:** Prints the Linux kernel release string.

**Verified result:**

```text
6.6.87.2-microsoft-standard-WSL2
```

**Information provided:** The kernel version and build suffix. Here, the `-microsoft-standard-WSL2` suffix identifies the kernel built for WSL2 rather than a standard Ubuntu Server kernel.

**How a DevOps Engineer uses it:** Checks kernel compatibility for container runtimes, drivers, filesystems, and security updates; includes kernel versions in diagnostics and inventories; and recognizes when an environment is using a special kernel such as WSL2.

**Important distinction:** This reports the **kernel release** only—not the distribution, full build metadata, or architecture.

---

### 3. `uname -a`

**Purpose:** Prints all available kernel and system information on one line.

**Example output (illustrative template):**

```text
Linux <hostname> 6.6.87.2-microsoft-standard-WSL2 <kernel-build-metadata> x86_64 GNU/Linux
```

> Hostname and build metadata were not recorded. The exact fields and their count can vary by kernel and architecture; for example, some systems print additional processor or hardware-platform fields. The verified kernel release and architecture are shown above.

**Information provided:** Typically includes the kernel name (`Linux`), hostname, kernel release, kernel build metadata, machine architecture (`x86_64`), and operating system family (`GNU/Linux`).

**How a DevOps Engineer uses it:** Provides a quick host-context snapshot when collecting diagnostics or writing an issue report. It is useful for confirming the kernel release and architecture, but it is **not** a reliable way to determine the Linux distribution version.

**Important distinction:** `uname -a` provides kernel/system information. It does not reliably identify the distribution or its version; use `cat /etc/os-release` for distribution information.

---

### 4. `uname`

**Purpose:** Prints the kernel name.

**Example output (standard output):**

```text
Linux
```

**Information provided:** The kernel name only. On Linux, `uname` without options behaves like `uname -s` and prints `Linux`.

**How a DevOps Engineer uses it:** A quick check that a script or system is running on a Linux kernel. It is sometimes used in simple conditional checks, but it does not provide the kernel version, architecture, or distribution.

**Important distinction:** Compare the four forms used in this module:

| Command | Information returned |
|---|---|
| `uname` | Kernel name only (`Linux`) |
| `uname -r` | Kernel release |
| `uname -m` | Machine hardware architecture |
| `uname -a` | All available kernel/system information |

---

### 5. `uname -m`

**Purpose:** Prints the machine hardware architecture name reported by the kernel.

**Verified result:**

```text
x86_64
```

**Information provided:** The processor architecture for which the system is running. `x86_64` is the 64-bit x86 architecture, commonly labeled `amd64` in package repositories and container images.

**How a DevOps Engineer uses it:** Selects the correct release binary, package, or container image (for example, `x86_64`/`amd64` versus `aarch64`/`arm64`), and verifies architecture when building CI/CD pipelines or investigating why a downloaded binary will not run.

**Important distinction:** This reports **architecture**, not the kernel release or the distribution. `uname -a` also includes it, but among several other fields.

---

### 6. `echo $SHELL`

**Purpose:** Prints the value of the `SHELL` environment variable, which normally holds the path to the user's default login shell.

**Verified result:**

```text
/bin/bash
```

**Information provided:** The default login shell configured for the user. In the verified lab, the default shell is Bash at `/bin/bash`.

**How a DevOps Engineer uses it:** Checks the expected login shell for a user or automation account, verifies shebang compatibility for scripts, and diagnoses why commands or profiles might behave differently between users or environments.

**Important distinction:** `$SHELL` generally identifies the user's default login shell; it is not guaranteed to be the shell currently interpreting commands. If you start another shell inside the session or run a script, `$SHELL` may still show `/bin/bash`. Use `ps -p $$ -o comm=` to see the current shell process.

---

### 7. `ps -p $$ -o comm=`

**Purpose:** Displays the command name of the current shell process.

- `ps` reports process information.
- `-p $$` selects the process whose PID is the value of `$$`, which the shell expands to its own process ID.
- `-o comm=` prints only the command name and suppresses the column header.

**Verified result:**

```text
bash
```

**Information provided:** The command name of the shell process that is currently executing the command. In the verified lab, the current shell process is `bash`.

**How a DevOps Engineer uses it:** Confirms which shell is actually running when troubleshooting script syntax errors, different expansion behavior, or shell configuration. It is useful in SSH sessions, CI runners, containers, and when verifying that a user switched shells.

**Important distinction:** `echo $SHELL` reports the configured default login shell path; `ps -p $$ -o comm=` reports the command name of the currently running shell process. They can differ.

---

### 8. `ps -p 1 -o comm=`

**Purpose:** Displays the command name of PID 1, the first user-space process started by the kernel.

**Verified result:**

```text
systemd
```

**Information provided:** The command name of the init process. In the verified WSL2 Ubuntu environment, PID 1 is `systemd`, and the init system is systemd.

**How a DevOps Engineer uses it:** Confirms whether systemd is PID 1 before relying on `systemctl` and `journalctl` commands. This check is also important in containers, where PID 1 may be the application process itself rather than an init system.

**Important distinction:** `ps -p $$ -o comm=` checks the current shell process (a process inside the session), while `ps -p 1 -o comm=` checks the system's PID 1 process. `ps` shows process identity; it does not show service health or failed unit state.

---

### 9. `systemctl get-default`

**Purpose:** Shows the default systemd target, which defines the startup state systemd tries to reach.

**Verified result:**

```text
graphical.target
```

**Information provided:** The configured default target. `graphical.target` generally includes multi-user services plus a graphical login. Many headless servers use `multi-user.target` instead, which provides multi-user command-line operation without a graphical login.

**How a DevOps Engineer uses it:** Understands what state a system is expected to reach after boot and whether the default target matches the server's role. On the verified WSL2 Ubuntu environment the default target is `graphical.target`; this is a configuration value and does not by itself prove that a graphical desktop is active.

**Important distinction:** `systemctl get-default` reports the configured **default target**, not the current runtime state of all units. Use `systemctl status` for the manager overview and `systemctl --failed` for failed units.

---

### 10. `systemctl status`

**Purpose:** Without a unit argument, displays an overview of the systemd manager, including its state, loaded units, jobs, and failed units. It does **not** report the status of one specific service.

**Example output (illustrative excerpt of the relevant verified fields):**

```text
State: running
Failed: 0 units
```

> The full output includes additional details such as systemd version and unit/job counts, and its exact layout varies by systemd version. The verified facts are: systemd version `259.5-0ubuntu3.4`, state `Running`, and `0` failed units.

**Information provided:** A high-level view of the systemd manager state and counts of loaded, queued, and failed units.

**How a DevOps Engineer uses it:** Performs a quick overall systemd health check. If failed units are reported, the next step is `systemctl --failed`. To inspect one particular service instead, pass the unit name—for example, `systemctl status nginx`.

**Important distinction:**

| Command | What it checks |
|---|---|
| `systemctl status` | systemd manager overview and state |
| `systemctl status nginx` | A particular unit, here the Nginx service (example only; not run in this lab) |
| `systemctl --failed` | Only units currently in a failed state |

---

### 11. `systemctl --failed`

**Purpose:** Lists systemd units that are currently in a failed state. `--failed` filters the unit list to failed units only.

**Actual verified output:**

```text
UNIT LOAD ACTIVE SUB DESCRIPTION

0 loaded units listed.
```

**Information provided:** The unit name, load state, active state, sub-state, and description for any failed unit. Here, no failed units are listed.

**How a DevOps Engineer uses it:** A fast triage check after boot, after a configuration change, or during a health check. If units are listed, inspect each one with `systemctl status <unit>` and its logs with `journalctl -u <unit> -b --no-pager`.

**Important distinction:** `systemctl status` gives the broader manager overview, while `systemctl --failed` shows only failed units. A result of `0 loaded units listed` applies only to this filtered check; it does not mean the system has no loaded units at all.

---

### 12. `ls -lah /var/log`

**Purpose:** Lists the contents of the `/var/log` directory in long format, including hidden entries and human-readable file sizes.

- `-l` uses long listing format (permissions, links, owner, group, size, timestamp, name).
- `-a` includes entries beginning with `.` as well as `.` and `..`.
- `-h` prints sizes in human-readable units such as K, M, and G.

**Example output (illustrative template; raw listing not recorded):**

```text
total <total-block-count>
<permissions> <links> <owner> <group> <size> <month> <day> <time-or-year> <name>
...
```

> Actual log file names, owners, sizes, and timestamps depend on the distribution, installed packages, and running services, and were not captured in the verified records. No specific entries are claimed here.

**Information provided:**

| Column | Meaning |
|---|---|
| First character and permissions | File type (`-` regular file, `d` directory, `l` symbolic link) and access permissions |
| Links | Hard link count |
| Owner / Group | User and group that own the entry |
| Size | Size of the file or directory entry; human-readable with `-h` |
| Date/time | Last modification timestamp |
| Name | File or directory name |

**How a DevOps Engineer uses it:** Locates log files when investigating service problems, checks ownership and permissions before reading logs, and reviews log directory structure during disk-usage or rotation checks. It is also important to remember that systemd services often log to the journal, which is queried with `journalctl` rather than by reading a text file in `/var/log`. Avoid publishing log contents that may contain sensitive information.

**Important distinction:** Plain `ls` lists names only; `-l` adds metadata, `-a` includes hidden entries, and `-h` makes sizes readable. Listing `/var/log` shows directory entries, not file contents.

---

## Important Command Distinctions

| Comparison | Key Difference |
|---|---|
| `cat /etc/os-release` vs `uname -a` | Distribution identity and version vs kernel/system information. `uname -a` is not reliable for distribution version. |
| `uname` vs `uname -r` vs `uname -a` vs `uname -m` | Kernel name only vs kernel release vs all available kernel/system fields vs machine architecture. |
| `echo $SHELL` vs `ps -p $$ -o comm=` | User's default login shell path vs command name of the currently running shell process. |
| `ps -p $$ -o comm=` vs `ps -p 1 -o comm=` | Current shell process vs PID 1, the first user-space process (init). |
| `systemctl status` vs `systemctl status nginx` | systemd manager overview vs a particular unit (Nginx example). |
| `systemctl status` vs `systemctl --failed` | Manager overview including state and failure count vs only failed units. |
| `systemctl get-default` vs `systemctl status` | Configured default boot target vs current runtime manager overview. |
| `ps -p 1 -o comm=` vs `systemctl status` | Identity of PID 1 vs systemd manager state and unit counts. |

## Troubleshooting Lab: Failed systemd Units

**Scenario:** Check whether any systemd units have failed.

**Command:**

```bash
systemctl --failed
```

**Actual verified output:**

```text
UNIT LOAD ACTIVE SUB DESCRIPTION

0 loaded units listed.
```

**Interpretation:** No failed systemd units were reported in the tested WSL2 environment. The command filters the unit list to failed units, and zero units matched at the time of the check. This is a point-in-time result and does not by itself prove that every service is healthy or that no application-level problem exists.

### If a Failed Unit Appears

No failed unit appeared in this exercise, so the following follow-up commands were **not** run as part of the verified lab. They are the normal next diagnostic steps if `systemctl --failed` reports a unit:

1. **Inspect the unit:**

   ```bash
   systemctl status <unit>
   ```

   Shows the unit's load, active, and sub-state, recent log lines, main process information, and recent exit status. Replace `<unit>` with the unit name reported as failed.

2. **Read the unit's logs for the current boot:**

   ```bash
   journalctl -u <unit> -b --no-pager
   ```

   `-u <unit>` limits output to that unit's journal entries, `-b` limits output to the current boot, and `--no-pager` prints directly to the terminal instead of opening a pager.

These commands gather diagnostic evidence. No unit failure was deliberately created in the lab, and no failure was repaired.

## Lab Notes and Limitations

- The command set used here is read-only: `cat`, `uname`, `echo`, `ps`, `systemctl get-default`, `systemctl status`, `systemctl --failed`, and `ls` inspect information and do not change system configuration.
- The verified environment is WSL2 Ubuntu on Windows 11, not a production VPS, EC2 instance, or hardened server.
- Only the `systemctl --failed` output was captured verbatim. Other command examples are labeled as verified results, standard output, or illustrative templates.
- A clean `systemctl --failed` result is a snapshot of systemd unit state, not a full application health check.

---

[Back to Module 01 Overview](README.md) · [Study Notes](notes.md) · [Interview Questions](interview-questions.md) · [Project Home](../../README.md)
