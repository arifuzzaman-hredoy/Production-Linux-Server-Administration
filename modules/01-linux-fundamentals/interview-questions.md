# Module 01 — Interview Questions: Linux Fundamentals

[Back to Module 01 Overview](README.md) · [Study Notes](notes.md) · [Practical Lab](practical-lab.md) · [Project Home](../../README.md)

Junior DevOps interview preparation for Module 01. Each question includes a short, natural English answer and the key technical points to mention. The recorded Interview Assessment result for this module is **Passed — 94.3%**; see the module [progress status](README.md#progress-status) for context.

## Questions

1. [What is Linux?](#q1-what-is-linux)
2. [Linux vs Ubuntu](#q2-linux-vs-ubuntu)
3. [What is a Kernel?](#q3-what-is-a-kernel)
4. [Linux Architecture](#q4-linux-architecture)
5. [Shell vs Terminal](#q5-shell-vs-terminal)
6. [What is Bash?](#q6-what-is-bash)
7. [What is a Linux Distribution?](#q7-what-is-a-linux-distribution)
8. [Linux Boot Process](#q8-linux-boot-process)
9. [What is GRUB?](#q9-what-is-grub)
10. [What is systemd?](#q10-what-is-systemd)
11. [What is PID 1?](#q11-what-is-pid-1)
12. [Kernel vs Distribution Information](#q12-kernel-vs-distribution-information)
13. [Why Linux for Production Servers?](#q13-why-linux-for-production-servers)
14. [WSL2 vs VPS](#q14-wsl2-vs-vps)

---

### Q1. What is Linux?

**Interview question:** What is Linux?

**Short answer:** Linux is an open-source, Unix-like operating system kernel originally created by Linus Torvalds in 1991. The kernel manages hardware and system resources, while a Linux distribution combines it with user-space tools, libraries, an init system, and a package manager to form a complete operating system. Strictly speaking, Linux is the kernel, but in everyday usage the word often refers to the whole operating system.

**Key technical points:**

- Kernel vs distribution distinction: Linux is the kernel; Ubuntu, Debian, and Fedora are distributions built around it.
- Open source, Unix-like, multi-user, multitasking, and portable across architectures.
- User-space programs request kernel services through system calls.
- Verified lab example: Linux kernel `6.6.87.2-microsoft-standard-WSL2` running Ubuntu 26.04.1 LTS user space in WSL2.

---

### Q2. Linux vs Ubuntu

**Interview question:** What is the difference between Linux and Ubuntu?

**Short answer:** Linux is the kernel, while Ubuntu is a Linux distribution—a complete operating system that combines the Linux kernel with user-space utilities, libraries, the APT/dpkg package manager, systemd, default configuration, and a support lifecycle. Every Ubuntu system is a Linux system, but not every Linux system is Ubuntu.

**Key technical points:**

- Linux = kernel; Ubuntu = distribution packaging the kernel with user space and management tooling.
- Distributions differ in package manager, defaults, release cadence, and support model.
- `uname -r` shows the kernel; `cat /etc/os-release` shows the distribution.
- In the verified lab, `/etc/os-release` identifies Ubuntu 26.04.1 LTS (Resolute Raccoon), while the kernel carries the `microsoft-standard-WSL2` suffix—showing that the distribution and kernel are separate layers.

---

### Q3. What is a Kernel?

**Interview question:** What is the Linux kernel?

**Short answer:** The kernel is the core of the operating system that runs with privileged access to hardware. It manages processes, memory, devices, filesystems, networking, and security/access control, and it exposes services to user-space programs through system calls. Applications cannot directly control hardware; they request kernel services instead.

**Key technical points:**

- Runs in privileged kernel space; applications run in restricted user space.
- System calls are the interface between user space and the kernel.
- Core responsibilities: process management, memory management, device management, filesystem management, networking, and security/access control.
- `uname -r` reports the kernel release; containers share the host kernel.
- The verified WSL2 environment uses a Microsoft-built WSL2 kernel, not Ubuntu's standard server kernel.

---

### Q4. Linux Architecture

**Interview question:** Explain Linux architecture.

**Short answer:** A simplified Linux architecture places applications in user space, supported by libraries, shells, and utilities. When those programs need operating system services—such as file access, memory, process creation, or networking—they make system calls through the system call interface to the Linux kernel, which controls the hardware. This is a conceptual model of layers and privilege boundaries, not a rigid one-way execution sequence.

**Key technical points:**

- Conceptual stack: Hardware → Linux Kernel → System Call Interface → User-Space Libraries, Shell and Utilities → Applications.
- The kernel runs in privileged kernel space; libraries, shells, utilities, and applications run in restricted user space.
- System call examples: `openat()` and `read()` for files, `socket()` for networking, `fork()` and `execve()` for processes.
- Describe it as a simplified conceptual model, not a rigid execution hierarchy.
- System calls are the controlled crossing point; the kernel drives the hardware.

---

### Q5. Shell vs Terminal

**Interview question:** What is the difference between a shell and a terminal?

**Short answer:** A terminal is the program or window that accepts keyboard input and displays text. A shell is the command interpreter that runs inside it—such as Bash—and parses commands, expands variables, launches programs, and returns output and exit status. In short, the terminal is the interface window; the shell interprets and executes what you type.

**Key technical points:**

- Terminal emulator examples: Windows Terminal, GNOME Terminal; shell examples: Bash, Zsh, POSIX `sh`.
- The terminal communicates with the shell through a text session (pseudo-terminal); the shell runs built-ins or launches external commands.
- A shell can run without a graphical terminal, for example from a script, CI job, or SSH session.
- Verified lab: `echo $SHELL` returned `/bin/bash`, while `ps -p $$ -o comm=` returned `bash`.

---

### Q6. What is Bash?

**Interview question:** What is Bash?

**Short answer:** Bash (Bourne Again SHell) is a widely used Unix shell and command language. It supports variables, quoting, pipelines, redirection, job control, functions, and scripting, and it is the default login shell in the verified lab environment at `/bin/bash`. Bash is a user-space program, not part of the kernel.

**Key technical points:**

- Interactive command interpreter and scripting language; scripts can start with `#!/bin/bash`.
- Not the same as a terminal; Bash runs inside a terminal or other text session.
- Bash supports features beyond POSIX `sh`; on Ubuntu/Debian `/bin/sh` is often `dash`, so Bash-specific scripts should use a Bash shebang.
- Verified lab values: `echo $SHELL` → `/bin/bash`; `ps -p $$ -o comm=` → `bash`.

---

### Q7. What is a Linux Distribution?

**Interview question:** What is a Linux distribution?

**Short answer:** A Linux distribution is a complete operating system built around the Linux kernel, bundling user-space libraries and utilities, an init system, a package manager and repositories, installers, default configuration, and a release and support lifecycle. Ubuntu, Debian, Fedora, and RHEL are examples. The distribution verified in this module is Ubuntu 26.04.1 LTS, codename Resolute Raccoon.

**Key technical points:**

- Distribution = Linux kernel + user space + package manager + defaults + support policy.
- Package managers differ: APT/dpkg for Ubuntu/Debian, DNF/RPM for Fedora/RHEL-family systems.
- Release models differ; Ubuntu LTS provides long-term support releases for stable deployments.
- `cat /etc/os-release` identifies the distribution; `uname -r` identifies the kernel.
- Container images include distribution user space but share the host kernel.

---

### Q8. Linux Boot Process

**Interview question:** Explain the Linux boot process.

**Short answer:** In a typical Linux boot, firmware (BIOS or UEFI) initializes hardware and selects a boot device; the bootloader (GRUB) loads the kernel and initramfs; the kernel initializes system resources and uses the initramfs to mount the real root filesystem. The kernel then starts PID 1—systemd on modern Ubuntu—which activates the default target and services until the system reaches a login or operational state.

**Key technical points:**

- Typical order: BIOS/UEFI → GRUB → Linux kernel → initramfs → root filesystem → init system (systemd) → targets and services → login/operational state.
- initramfs is a temporary in-memory filesystem with storage/filesystem support needed to mount the real root.
- Targets group units; `graphical.target` includes a graphical login, while headless servers commonly use `multi-user.target`.
- Details vary by distribution, cloud image, and environment.
- WSL2 is started by Windows in a lightweight VM and does not normally follow a bare-metal BIOS/UEFI → GRUB path, but systemd can still be PID 1 (verified).

---

### Q9. What is GRUB?

**Interview question:** What is GRUB?

**Short answer:** GRUB (GRand Unified Bootloader) is a common Linux bootloader. It runs after firmware, can present boot entries, loads the Linux kernel and initramfs into memory, and passes kernel parameters. It is not the kernel itself; its job is to start the kernel.

**Key technical points:**

- Bootloader role: loads kernel and initramfs; provides boot menu/kernel command-line options.
- Runs after BIOS/UEFI firmware and before the kernel.
- Configuration approaches differ between distributions; GRUB configuration is typically managed/generated by distribution tools.
- WSL2 does not use GRUB in its normal startup path.
- Bootloader problems can prevent the kernel from loading and require recovery options; this was not part of the Module 01 lab.

---

### Q10. What is systemd?

**Interview question:** What is systemd?

**Short answer:** systemd is the init system and service manager used by most modern Linux distributions, including Ubuntu. As PID 1 it starts and manages units such as services, sockets, mounts, timers, and targets, resolves dependencies, and provides tools such as `systemctl` and `journalctl`. In the verified lab, systemd is PID 1, version `259.5-0ubuntu3.4`, state `Running`, default target `graphical.target`, with `0` failed units.

**Key technical points:**

- Init system + service manager + unit/dependency management.
- Units include services, sockets, mounts, timers, and targets.
- `systemctl get-default`, `systemctl status`, `systemctl --failed`, and `systemctl status <unit>`.
- `journalctl -u <unit> -b --no-pager` checks a unit's logs for the current boot.
- Not universal: some distributions use other init systems, and containers often run an application directly as PID 1.

---

### Q11. What is PID 1?

**Interview question:** What is PID 1?

**Short answer:** PID 1 is the first user-space process started by the Linux kernel. It acts as the init process: it starts the rest of user space and adopts and reaps orphaned processes. On Ubuntu and in the verified WSL2 lab, PID 1 is systemd, confirmed by `ps -p 1 -o comm=` returning `systemd`.

**Key technical points:**

- First user-space process; init role; adopts and reaps orphaned processes; takes part in system shutdown and reboot orchestration.
- Verified lab: `ps -p 1 -o comm=` → `systemd`; `ps -p $$ -o comm=` shows the current shell process instead.
- In containers, PID 1 is usually the application or entrypoint process, not systemd.
- Checking PID 1 helps confirm whether systemd is managing the system.

---

### Q12. Kernel vs Distribution Information

**Interview question:** What is the difference between `uname -a` and `/etc/os-release`?

**Short answer:** `uname -a` prints kernel and system information—such as kernel name, hostname, kernel release, build metadata, architecture, and OS family—but it does not reliably identify the Linux distribution or its version. `cat /etc/os-release` reads the distribution identification file and reports the distribution name, version, and codename. In the verified lab, the kernel release was `6.6.87.2-microsoft-standard-WSL2`, while `/etc/os-release` identifies Ubuntu 26.04.1 LTS (Resolute Raccoon).

**Key technical points:**

- `uname -a` = kernel/system summary; `cat /etc/os-release` = distribution identity.
- `GNU/Linux` in `uname -a` is the OS family, not the distribution name or version.
- Automation should read `/etc/os-release` fields such as `ID` and `VERSION_ID` for distribution detection, and use `uname -r`/`uname -m` for kernel and architecture.
- WSL2 clearly shows the difference: Microsoft-built WSL2 kernel with Ubuntu user space.

---

### Q13. Why Linux for Production Servers?

**Interview question:** Why is Linux commonly used in production servers?

**Short answer:** Linux is widely used on production servers because it is open source, stable, portable, and supported across hardware, virtual machines, and cloud platforms. It offers mature networking, security controls, package management, automation-friendly CLI tooling, and long-term support distributions, and it underpins most container and Kubernetes workloads. It still requires patching, hardening, monitoring, and backups to be production-ready.

**Key technical points:**

- Open source and broad hardware/cloud support; no per-system license cost for most distributions.
- Mature CLI, SSH, scripting, package repositories, and long-term support releases.
- Strong networking, process isolation, and container foundation via kernel features such as namespaces and cgroups.
- Large ecosystem and vendor/community support.
- Not secure by default; operational discipline (patching, least privilege, monitoring, backups) is required.

---

### Q14. WSL2 vs VPS

**Interview question:** What is the difference between WSL2 and a VPS?

**Short answer:** WSL2 runs a Linux distribution inside a lightweight virtual machine on Windows with a Microsoft-built WSL2 kernel, designed for local development and integration with Windows. A VPS is a remote Linux server with its own network presence, allocated resources, and production operational responsibilities. WSL2 is excellent for learning and local testing, but it is not equivalent to a production VPS or EC2 instance because the kernel, boot path, networking, resource management, and security controls differ.

**Key technical points:**

- Kernel: verified WSL2 kernel `6.6.87.2-microsoft-standard-WSL2` vs the distribution's server kernel.
- Boot: WSL2 is started by Windows without the normal BIOS/UEFI → GRUB sequence; systemd can run as PID 1 (verified) when enabled.
- Networking: WSL2 uses NAT/localhost forwarding by default; a VPS has VPC/VNet networking, security groups/firewalls, and public/private addressing.
- Resources: WSL2 shares the Windows workstation; a VPS has allocated instance resources.
- Security/operations: WSL2 is a local development environment; a VPS requires IAM/SSH key control, hardening, patching, monitoring, backups, and incident response.
- Use WSL2 for learning and local development, and validate production behavior on a real VM, VPS, or cloud instance.

---

[Back to Module 01 Overview](README.md) · [Study Notes](notes.md) · [Practical Lab](practical-lab.md) · [Project Home](../../README.md)
