# Module 01 — Linux Fundamentals: Study Notes

[Back to Module 01 Overview](README.md) · [Project Home](../../README.md)

These study notes cover the eight theory topics in Module 01 at a Junior DevOps foundation level. Each topic explains the definition, how it works, why it matters in DevOps, real-world examples, and the commands used to observe it in the lab. Command details, example outputs, and output conventions are in the [Practical Lab](practical-lab.md).

## Contents

1. [What Is Linux?](#1-what-is-linux)
2. [Linux Architecture](#2-linux-architecture)
3. [Linux Kernel](#3-linux-kernel)
4. [Shell and Terminal](#4-shell-and-terminal)
5. [Linux Distributions](#5-linux-distributions)
6. [CLI vs GUI](#6-cli-vs-gui)
7. [Linux Boot Process](#7-linux-boot-process)
8. [WSL2 vs Linux Server](#8-wsl2-vs-linux-server)

---

## 1. What Is Linux?

### Definition

Linux is an open-source, Unix-like operating system kernel originally created by Linus Torvalds in 1991. The kernel is the core program that controls hardware and provides services to user-space software.

In everyday usage, "Linux" often refers to a complete operating system built around that kernel, such as Ubuntu, Debian, or Fedora. Technically, those are **Linux distributions**: the kernel combined with user-space tools, libraries, an init system, a package manager, and default configuration. Strictly speaking, Linux is the kernel; practically, the word is used for both.

### How It Works

- The Linux kernel is loaded at boot and runs with privileged access to hardware.
- User-space programs—shells, command-line utilities, services, and applications—run with restricted privileges.
- When a user-space program needs a file, memory, a process, or a network connection, it requests the service through a **system call**.
- The kernel checks the request, performs the operation through its drivers and subsystems, and returns the result.
- Distributions package the kernel with the rest of the operating system and provide tools to install, update, and manage it.

Linux is multi-user, multitasking, portable across CPU architectures, and based on a unified filesystem hierarchy under `/`.

### Practical Relevance to DevOps

- Most cloud servers, container hosts, Kubernetes nodes, CI/CD runners, and production appliances run Linux.
- Daily administration is usually performed remotely through a shell over SSH, not through a desktop.
- Understanding the difference between kernel and distribution helps with choosing base images, planning kernel and package updates, checking compatibility, and reading system information correctly.
- Containers share the host Linux kernel, so kernel behavior is relevant even when working only with containers.

### Real-World Examples

- An Ubuntu cloud server runs Nginx and an application in user space while the kernel handles processes, files, sockets, and memory.
- A container image provides its own user-space files but uses the host's Linux kernel.
- In the verified lab, Ubuntu 26.04.1 LTS runs on the Microsoft-built WSL2 kernel `6.6.87.2-microsoft-standard-WSL2`. This shows that the distribution (Ubuntu) and the kernel (WSL2) are separate layers.

### Important Commands

| Command | What It Shows |
|---|---|
| `cat /etc/os-release` | Distribution identity, including name, version, and codename |
| `uname -r` | Kernel release string |
| `uname -a` | Kernel and system information; not reliable for distribution version |

See [Practical Lab](practical-lab.md) for purposes, outputs, and interpretation.

---

## 2. Linux Architecture

### Definition

Linux architecture describes how applications interact with hardware through the Linux kernel. It separates privileged kernel operations from restricted user-space execution and provides a controlled interface—the system call interface—between them.

The following diagram is a **simplified conceptual model**, not a rigid execution hierarchy:

```text
Hardware
   ↓
Linux Kernel
   ↓
System Call Interface
   ↓
User-Space Libraries, Shell and Utilities
   ↓
Applications
```

### How It Works

- **Hardware:** CPU, memory, storage, network interfaces, and other devices.
- **Linux Kernel:** controls the hardware and provides core operating system services. It runs in privileged kernel space.
- **System Call Interface:** the controlled boundary through which user-space code requests kernel services, such as opening a file or creating a network socket. Libraries such as glibc commonly wrap system calls for applications.
- **User-Space Libraries, Shell and Utilities:** shared libraries and programs such as Bash, `ls`, `ps`, and `systemctl` that run with restricted privileges.
- **Applications:** services and programs such as web servers, databases, and custom applications that run in user space.

The diagram should not be read as one long sequential pipeline. Applications call libraries or make system calls when needed; the shell launches utilities; the kernel services requests and drives hardware. A user-space request crosses into kernel space through a controlled interface, normally a system call.

Typical system calls include `openat()` and `read()` for files, `socket()` and `connect()` for networking, and `fork()` and `execve()` for starting processes.

### Practical Relevance to DevOps

- Troubleshooting often starts by identifying which layer is involved: application configuration, a library, a system call returning an error, kernel resource pressure, or hardware.
- Permission and file access failures, service crashes, and network errors are easier to diagnose when you understand the user-space/kernel-space boundary.
- Containers are isolated user-space processes that still rely on the host kernel's system calls, scheduling, memory management, and networking.
- Kernel messages and system calls help investigate problems that application logs alone do not explain.

### Real-World Examples

- When Nginx serves a static file, it runs in user space and uses system calls such as `openat()`, `read()`, and `write()` to request file operations from the kernel.
- A failing application might report "permission denied" because a system call returned an access error. Checking the file permissions, directory traversal permissions, and process identity helps locate the cause.
- A shell command such as `systemctl status` runs as a user-space utility and communicates with systemd; the kernel manages the underlying processes.

### Important Commands

| Command | What It Shows |
|---|---|
| `uname -a` | Kernel name, hostname, release, build metadata, architecture, and OS family |
| `ps -p 1 -o comm=` | Command name of PID 1, the first user-space process |
| `cat /etc/os-release` | Distribution layer running in user space (not the kernel) |

Supplementary advanced material: [Linux Architecture guide](../../docs/01-linux-architecture.md).

---

## 3. Linux Kernel

### Definition

The Linux kernel is the core of the operating system. It is the privileged software layer that manages hardware and system resources and provides services to all other software through system calls.

The kernel is not the same as a distribution. A distribution supplies the kernel package together with user-space software. In the verified lab, the kernel release is `6.6.87.2-microsoft-standard-WSL2`, which is the Microsoft-built kernel used by WSL2, while the user space is Ubuntu 26.04.1 LTS.

### How It Works

- The bootloader loads the kernel into memory, and the kernel initializes CPU, memory, and device support.
- The kernel runs in privileged kernel space, separate from restricted user-space processes.
- It exposes services through system calls and enforces access checks before performing privileged operations.
- It supports loadable kernel modules for drivers and features, and it reports information to user space through interfaces such as `/proc` and `/sys`.
- The kernel's release string is reported by `uname -r`; the distribution's version is reported by `/etc/os-release`.

### Kernel Responsibilities

| Responsibility | What the Kernel Does | DevOps Relevance |
|---|---|---|
| **Process management** | Creates, schedules, suspends, and terminates processes; allocates CPU time; handles signals and context switching. | Understanding service behavior, CPU contention, and container process isolation. |
| **Memory management** | Manages virtual address spaces, physical memory pages, caching, swapping, and memory protection. | Investigating high memory usage, swapping, and out-of-memory conditions. |
| **Device management** | Communicates with hardware through device drivers and handles device access. | Diagnosing disk, network interface, and hardware-related failures. |
| **Filesystem management** | Provides the virtual filesystem layer, filesystem operations, mounting, caching, and file access. | Understanding disk-full errors, mount problems, permissions, and container storage. |
| **Networking** | Implements sockets, the TCP/IP stack, routing, packet filtering, and network interface handling. | Troubleshooting service connectivity, firewall rules, and listening ports. |
| **Security and access control** | Enforces user and group permissions, capabilities, security modules, and isolation features such as namespaces and seccomp. | Understanding permission denied errors, least privilege, and container isolation. |

### Practical Relevance to DevOps

- Kernel version affects security updates, driver compatibility, container runtime features, and filesystem support.
- A production server runs the distribution's kernel, while WSL2 runs a Microsoft-built WSL2 kernel. Kernel-specific production behavior therefore cannot be fully validated in WSL2.
- Containers share the host kernel, so a kernel vulnerability or resource problem can affect multiple workloads.
- Kernel messages and resource statistics are important evidence when diagnosing crashes and performance problems.

### Real-World Examples

- A container running on an EC2 instance uses the EC2 instance's Linux kernel, not the kernel of the container image.
- Under severe memory pressure, the kernel's out-of-memory handling may terminate a process to protect the system. This is a typical production failure mode; it was not part of the Module 01 lab.
- The verified WSL2 environment shows a WSL2-suffixed kernel with Ubuntu user space, illustrating that replacing the distribution does not change the kernel supplied by WSL2.

### Important Commands

| Command | What It Shows |
|---|---|
| `uname -r` | Kernel release: `6.6.87.2-microsoft-standard-WSL2` in the verified lab |
| `uname -a` | Kernel and system information in one line |
| `uname -m` | Machine hardware architecture: `x86_64` in the verified lab |
| `cat /etc/os-release` | Distribution information—not kernel version information |

---

## 4. Shell and Terminal

### Definition

A **terminal** (more precisely, a terminal emulator) is the program or window that accepts keyboard input and displays text output. Examples include Windows Terminal, GNOME Terminal, and the integrated terminal in an editor.

A **shell** is the command interpreter that runs inside a terminal or another text session. It reads commands, expands variables and patterns, launches programs, and returns output and an exit status. Examples include Bash, Zsh, Fish, and POSIX `sh`.

**Bash** (Bourne Again SHell) is a widely used shell and scripting language with variables, pipelines, redirection, job control, and functions. It is the default shell in the verified lab (`/bin/bash`).

### How It Works

1. The terminal emulator starts or attaches to a shell through a pseudo-terminal session.
2. The shell displays a prompt and reads a command line.
3. The shell parses the line, performs expansions (variables, globs, quoting), and decides whether the command is a shell built-in or an external program.
4. For external programs, the shell starts the process and the program requests operating system services through system calls.
5. The terminal displays the program's output, and the shell records the exit status for the next command.

The environment variable `$SHELL` normally contains the path to the user's default login shell. It is not proof of the shell currently executing a command: if you start another shell inside the session or run a script, `$SHELL` can still show the login shell. To identify the current shell process, `$$` expands to the current shell's PID, and `ps -p $$ -o comm=` displays that process's command name.

### Practical Relevance to DevOps

- Almost all Linux server administration is performed through a shell, either interactively over SSH or non-interactively in scripts and CI/CD pipelines.
- Automation depends on shell behavior: quoting, variable expansion, redirection, pipelines, exit codes, and portability between Bash and `/bin/sh`.
- Knowing whether the current shell is Bash or POSIX `sh` helps explain syntax differences. On many Debian and Ubuntu systems, `/bin/sh` is provided by `dash`, which does not support all Bash features; scripts that use Bash features should use a Bash shebang such as `#!/bin/bash`.
- Understanding the difference between terminal and shell makes error messages and remote-session problems easier to diagnose.

### Real-World Examples

- An engineer opens Windows Terminal on Windows 11 and starts a WSL2 Ubuntu session; the terminal hosts `/bin/bash`, which runs commands such as `systemctl status`.
- A CI job runs a shell script with `#!/bin/bash` to build and test an application. No graphical terminal is involved; the shell reads the script file directly.
- An SSH session provides a remote shell in a terminal; the terminal itself is on the local machine, while the shell runs on the server.

### Important Commands

| Command | What It Shows | Verified Lab Result |
|---|---|---|
| `echo $SHELL` | Value of `SHELL`, normally the default login shell path | `/bin/bash` |
| `ps -p $$ -o comm=` | Command name of the currently running shell process | `bash` |
| `ps -p 1 -o comm=` | Command name of PID 1, the init process | `systemd` |

**Key distinction:** `echo $SHELL` reports the configured default login shell path, while `ps -p $$ -o comm=` reports the process name of the shell currently handling the command.

---

## 5. Linux Distributions

### Definition

A Linux distribution (distro) is a complete operating system built around the Linux kernel. It bundles the kernel with user-space libraries and utilities, an init system, a package manager and repositories, an installer, default configuration, documentation, and a release and support lifecycle.

Examples include Ubuntu, Debian, Fedora, RHEL, Arch Linux, openSUSE, and Alpine Linux. The verified lab uses **Ubuntu 26.04.1 LTS** with the codename **Resolute Raccoon**.

### How It Works

- The distribution selects and packages a kernel and a user-space stack. Ubuntu, for example, uses the Linux kernel, GNU utilities, glibc, systemd, and the APT/dpkg package management system.
- Package repositories provide software and security updates. Package managers resolve dependencies and track installed versions.
- Distributions choose release models. Ubuntu LTS releases are published every two years and receive long-term maintenance; point releases such as 26.04.1 provide refreshed installation media with accumulated updates.
- Different distributions make different choices: package manager (APT/dpkg, DNF/RPM, pacman, apk), init system, defaults, support duration, and target use cases (desktop, server, enterprise, containers).
- The distribution identity is stored in `/etc/os-release`. The kernel identity is separate and is shown by `uname -r`.

### Practical Relevance to DevOps

- Infrastructure decisions often start with a distribution: Ubuntu LTS on a cloud VM, Debian or Alpine in a container, RHEL-compatible images in an enterprise.
- Package manager commands, repository configuration, patch cadence, and support lifecycles differ between distributions.
- Automation should detect the distribution correctly. Parsing `/etc/os-release` is reliable for identifying the distribution; `uname -a` is not.
- Container images include distribution user space but share the host kernel, so the distribution inside the image does not determine the running kernel.

### Real-World Examples

- A team runs Ubuntu 26.04.1 LTS on cloud instances and installs software with APT, while using the distribution's security updates to patch packages.
- A container image built from Ubuntu runs on a host whose kernel is managed by the host operating system—the container does not bring its own kernel.
- In the verified lab, `/etc/os-release` identifies Ubuntu 26.04.1 LTS (Resolute Raccoon), while `uname -r` shows `6.6.87.2-microsoft-standard-WSL2`. WSL2 supplies the kernel, and the Ubuntu distribution supplies the user space.

### Important Commands

| Command | What It Shows |
|---|---|
| `cat /etc/os-release` | Distribution name, version, codename, and related identification fields |
| `uname -r` | Kernel release, used to distinguish kernel from distribution |
| `uname -a` | Kernel and system information; not a reliable distribution version check |

The practical lab includes an illustrative `/etc/os-release` excerpt using the verified distribution and codename values.

---

## 6. CLI vs GUI

### Definition

A **Command-Line Interface (CLI)** is a text-based interface where a user types commands and receives text output. On Linux, CLI sessions usually combine a terminal, a shell, and command-line utilities.

A **Graphical User Interface (GUI)** uses visual elements such as windows, icons, menus, and a pointer. On Linux, a GUI is provided by a display stack (such as Wayland or X11) and a desktop environment or application toolkit.

CLI and GUI are different ways to interact with the same operating system and kernel; they are not different kernels or separate operating systems.

### How It Works

- **CLI:** The terminal sends input to a shell or directly to a text-mode program. The program writes output to the terminal and returns an exit status. Commands can read from files, write to files, connect through pipes, and be executed by scripts without a human at the keyboard.
- **GUI:** A display server or compositor manages windows and input devices. Applications draw their interface and respond to mouse and keyboard events. Underneath, GUI applications still use operating system services and system calls.
- **Remote administration:** CLI sessions are efficient over SSH and require little bandwidth. GUI administration typically requires a remote desktop protocol or graphical session and more resources.
- **Automation:** CLI tools compose well in scripts, CI pipelines, and configuration management. GUI actions are designed primarily for interactive use and are harder to version, repeat, and audit, although many graphical tools call CLIs or APIs behind the scenes.

### Practical Relevance to DevOps

- Production Linux servers are commonly managed headlessly through SSH and CLI automation. A server may have no desktop environment at all.
- CLI commands are repeatable, scriptable, and suitable for CI/CD, infrastructure as code, and container images.
- GUI tools remain useful—for example, cloud consoles, monitoring dashboards, and editors—but manual clicks are difficult to reproduce and scale across many servers.
- Interviewers expect a Junior DevOps candidate to be comfortable navigating Linux, reading command output, and explaining what a command does through the CLI.

### Real-World Examples

- An engineer checks a web service by running `systemctl status nginx` in an SSH terminal instead of opening a desktop service manager on the server.
- Cloud consoles provide a GUI for viewing resources, while automation and repeatable operations use CLI tools or APIs.
- The Module 01 lab itself was performed through CLI commands in WSL2 Ubuntu, while Windows 11 provided the graphical desktop environment.

### Important Commands

CLI vs GUI is a concept rather than a single command. Every command in the [Practical Lab](practical-lab.md)—`cat`, `uname`, `echo`, `ps`, `systemctl`, and `ls`—is an example of CLI-based administration.

---

## 7. Linux Boot Process

### Definition

The Linux boot process is the sequence that takes a system from power-on or virtual-machine start to a running, usable operating system. It moves through firmware, a bootloader, the Linux kernel, an initial temporary filesystem, the real root filesystem, the init system, and service startup until a login or operational state is reached.

### How It Works

The boot process follows this typical sequence:

1. **BIOS/UEFI firmware:** Initializes essential hardware, performs power-on self-tests, and selects a boot device. UEFI loads an EFI boot entry; legacy BIOS loads boot code from a disk.
2. **Bootloader (GRUB):** Loads the Linux kernel and the initial RAM filesystem (initramfs) into memory and passes kernel parameters. It may present a boot menu for selecting kernels or recovery entries.
3. **Linux kernel:** Decompresses and initializes memory, CPU, drivers, and core subsystems, then mounts the initramfs as an early root filesystem.
4. **initramfs:** A temporary in-memory filesystem containing the kernel modules and tools needed to locate and mount the real root filesystem, including storage drivers, filesystem drivers, LVM, or encryption support as required.
5. **Root filesystem:** The real root filesystem is mounted, the system switches from the initramfs to it, and the temporary initramfs is released.
6. **Init system (systemd):** The kernel starts the first user-space process as PID 1. On modern Ubuntu systems this is systemd, which reads unit configuration and begins starting the system.
7. **Targets and services:** systemd activates the default target and its dependencies. Targets group units; common examples are `multi-user.target` and `graphical.target`. Services, sockets, mounts, and timers start according to dependencies and ordering rules.
8. **Login/operational state:** The system presents a login prompt or graphical display manager, and services are running. The host is now operational.

> **Note:** Boot details differ between distributions and environments. Firmware, bootloader configuration, initramfs contents, cloud images, containers, and WSL2 can all change how startup looks. The eight steps above describe a typical Linux boot, not a single universal implementation.

### PID 1 and systemd

- **PID 1** is the first user-space process created by the kernel. It becomes the init process, starts the rest of user space, adopts and reaps orphaned processes, and coordinates shutdown or reboot.
- **systemd** is the init system and service manager used by most modern Linux distributions, including Ubuntu. It manages units (services, sockets, mounts, targets, timers), resolves dependencies, tracks processes, and provides `systemctl` and `journalctl`.
- In the verified lab, `ps -p 1 -o comm=` returned `systemd`, confirming that systemd was PID 1. The systemd version was `259.5-0ubuntu3.4`, the default target was `graphical.target`, the manager state was `Running`, and there were `0` failed units.
- `graphical.target` includes multi-user services plus a graphical login target. It was the configured default in the verified WSL2 Ubuntu environment; this alone does not prove that a graphical desktop was displayed. Many headless production servers use `multi-user.target`.

### Boot in WSL2 and Containers

- WSL2 is started by Windows inside a lightweight virtual machine with a Microsoft-built Linux kernel. It does not normally go through a bare-metal BIOS/UEFI → GRUB sequence. When systemd is enabled, it can still run as PID 1 inside the distribution, as verified in this lab.
- Containers usually do not run a bootloader or a full init system. The container runtime starts the configured application process directly, and that process becomes PID 1 inside the container's PID namespace.

### Practical Relevance to DevOps

- After a reboot or a cloud instance start, a service may fail to come up because its unit is disabled, failed, or blocked by a dependency. Understanding targets and units narrows the investigation.
- Inspecting the default target, manager state, and failed units are quick first checks on a systemd host.
- Boot problems can originate in firmware, bootloader configuration, kernel parameters, initramfs, `/etc/fstab`, or systemd units; the layer where the boot stops guides the diagnosis.
- Cloud images and WSL2 behave differently from a standard bare-metal or virtual-machine install, so results should be interpreted in context.

### Real-World Examples

- A web server reboots but Nginx does not start; checking `systemctl status nginx` and `systemctl --failed` shows whether the unit failed and why.
- A cloud Ubuntu instance boots to `multi-user.target` and offers SSH access without a graphical desktop, while a desktop installation may default to `graphical.target`.
- In the verified lab, the check `systemctl --failed` listed no failed units. This is a clean result, not a repaired failure.

### Important Commands

| Command | Purpose |
|---|---|
| `ps -p 1 -o comm=` | Confirm which program is PID 1 (returned `systemd` in the lab) |
| `systemctl get-default` | Show the configured default target (`graphical.target` in the lab) |
| `systemctl status` | Show the systemd manager overview and state (`Running` in the lab) |
| `systemctl --failed` | List failed systemd units (none listed in the lab) |
| `systemctl status <unit>` | Inspect a specific unit if a failure appears (follow-up, not run in the lab) |
| `journalctl -u <unit> -b --no-pager` | View that unit's journal messages from the current boot without a pager (follow-up, not run in the lab) |

---

## 8. WSL2 vs Linux Server

### Definition

**WSL2 (Windows Subsystem for Linux version 2)** allows Windows 11 to run Linux distributions inside a lightweight virtual machine managed by Microsoft. It provides a real Linux kernel built by Microsoft, a Linux user space, integration with Windows files, and terminal access.

A **production Linux server** is a Linux system operated to provide services to users or other systems—typically a bare-metal server, a virtual machine, or a cloud instance such as a VPS or AWS EC2 instance. It has its own kernel, boot chain, network identity, resource allocation, security controls, and operational lifecycle.

The verified lab environment is **WSL2 Ubuntu 26.04.1 LTS on Windows 11**, not a production server.

### How It Works

- **WSL2:** Windows starts a lightweight virtual machine with a Microsoft-built Linux kernel. Inside it, the installed distribution runs its normal user-space programs, packages, and (when enabled) systemd. Windows provides terminal access, filesystem integration, networking, and lifecycle management for the WSL2 virtual machine.
- **Production Linux server:** The provider or administrator starts a full Linux system—on hardware, in a hypervisor, or as a cloud instance. The server has its own kernel, boot chain, network interfaces, storage, resource allocation, security configuration, and ongoing operational processes such as patching, monitoring, and backups.

### Practical Relevance to DevOps

- WSL2 lets an engineer practice Linux commands, scripts, package management, and systemd inspection locally without paying for cloud resources.
- Production conclusions—kernel behavior, boot behavior, firewall/network configuration, resource limits, and performance—must be validated on a real Linux VM, VPS, or cloud instance that matches the target environment.
- Recognizing the WSL2 kernel suffix and checking the environment prevents accidentally treating local WSL2 results as production evidence.

### Comparison

| Area | WSL2 (verified lab environment) | Production Linux Server (VPS / EC2 / VM) |
|---|---|---|
| **Kernel** | Microsoft-built WSL2 kernel; verified release `6.6.87.2-microsoft-standard-WSL2`. | The distribution's own kernel (for example, an Ubuntu kernel on Ubuntu Server), managed through the distribution's package updates. |
| **Virtualization** | Runs in a lightweight utility VM managed by WSL2 on top of Windows and its hypervisor. | Runs on bare metal, a hypervisor VM, or a cloud instance; the underlying platform is managed by the organization or cloud provider. |
| **Boot process** | Started by Windows; uses the WSL2 kernel without the normal BIOS/UEFI → GRUB sequence. systemd can run as PID 1 when enabled; verified PID 1 is systemd. | Typical firmware (BIOS/UEFI) → bootloader (GRUB) → kernel → initramfs → root filesystem → systemd → target/services → login sequence, with variations by image and provider. |
| **Networking** | WSL2 virtual network with NAT and localhost forwarding by default; IP addresses can change, and exposure to other machines depends on WSL networking configuration and Windows firewall. | Dedicated virtual network interface in a VPC/VNet or data-center network, with private/public IPs, DNS, routing, security groups or firewalls, and load balancers as designed. |
| **systemd** | Supported when enabled; verified systemd version `259.5-0ubuntu3.4`, PID 1 `systemd`, default target `graphical.target`, state `Running`, `0` failed units. Some WSL-specific differences remain. | PID 1 is systemd on standard Ubuntu Server installations; manages services, targets, timers, and sockets across real boot and reboot cycles. Headless servers commonly use `multi-user.target`. |
| **Resource management** | Shares the Windows host's CPU, RAM, and disk; WSL2 manages the VM and can be limited through `.wslconfig`; desktop workloads can affect available resources. | Allocated instance resources (vCPU, RAM, disk) are dedicated to the server and monitored, scaled, and capacity-planned using cloud and OS metrics. |
| **Production usage** | Suitable for local development, learning, and testing Linux commands and tools. Not intended as an internet-facing production server and not managed as one. | Hosts production workloads and requires patching, monitoring, backups, high availability, hardening, access control, and incident response. |
| **Security and isolation** | Isolated from Windows by the WSL2 virtual machine boundary, but remains a developer workstation environment with Windows-integrated access and fewer production controls. | Separate OS security boundary with SSH key/IAM management, firewall/security groups, auditing, patch management, hardening baselines, backups, and compliance controls. |

### Why WSL2 Is Suitable for Local Learning

- It provides a real Linux user space with Bash, GNU utilities, package management, and systemd in the verified environment, at no cloud cost.
- Commands, scripts, and systemd inspection skills transfer to Linux servers at the level covered in Module 01.
- It starts quickly and integrates with the Windows desktop and terminal, making repeated practice convenient.
- Mistakes are contained in a local learning environment rather than affecting a remote server.

### Why WSL2 Is Not Equivalent to a Production VPS or EC2 Instance

- **Different kernel:** WSL2 uses the `microsoft-standard-WSL2` kernel rather than the distribution's production kernel, so kernel modules, tuning, and some behaviors can differ.
- **Different boot path:** WSL2 does not reproduce the firmware, GRUB, initramfs, and root-filesystem boot sequence of a production server.
- **Different networking:** NAT and localhost forwarding do not behave like a cloud VPC with security groups and a public IP.
- **Shared resources:** CPU, memory, disk, and power state depend on the Windows workstation.
- **Limited operational controls:** WSL2 is not managed with cloud IAM, security groups, backups, monitoring, or production patch cycles by default.
- **systemd integration differs:** Although systemd runs as PID 1 in the verified environment, WSL2-specific integration and configuration are not the same as a standalone server.

WSL2 is therefore appropriate for learning fundamentals and local testing. Production conclusions should be validated on a real Linux virtual machine, VPS, or cloud instance.

### Real-World Examples

- A developer practices Bash, `systemctl`, and log inspection locally in WSL2 before connecting to an Ubuntu EC2 instance.
- A team tests an application in WSL2 but validates boot behavior, firewall rules, and performance on a staging VPS or cloud instance that matches production.
- In the verified lab, `uname -r` showed a `WSL2` kernel while `/etc/os-release` showed Ubuntu—an immediate reminder that the environment is WSL2, not a production Ubuntu server.

### Important Commands

| Command | Why It Matters for This Comparison |
|---|---|
| `uname -r` | Reveals the WSL2 kernel suffix (`6.6.87.2-microsoft-standard-WSL2`) |
| `uname -a` | Shows kernel, architecture, and hostname context |
| `cat /etc/os-release` | Identifies Ubuntu 26.04.1 LTS (Resolute Raccoon) user space |
| `ps -p 1 -o comm=` | Confirms PID 1 is `systemd` in the verified environment |
| `systemctl status` | Shows systemd manager state is `Running` |
| `systemctl --failed` | Shows `0 loaded units listed` in the verified check |

---

## Related Repository Guides

These existing guides are separate from the Module 01 documentation set and keep their own recorded scope, environment, and status:

- [Linux Architecture](../../docs/01-linux-architecture.md) — supplementary advanced architecture material covering `/proc`, memory monitoring, load average, `strace`, kernel logs, and production troubleshooting.
- [Linux Filesystem Management](../../docs/02-linux-filesystem-management.md) — Module 02 learning documentation covering Linux filesystem administration.

---

[Back to Module 01 Overview](README.md) · [Practical Lab](practical-lab.md) · [Interview Questions](interview-questions.md) · [Project Home](../../README.md)
