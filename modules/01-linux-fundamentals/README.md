# Module 01 — Linux Fundamentals

[Project Home](../../README.md) / **Module 01 — Linux Fundamentals**

**Project 02 — Production Linux Server Administration**

**Roadmap:** DevOps Engineer Job Preparation 2026–2027

## Overview

Module 01 builds the foundation for Linux server administration. It covers what Linux is, how the kernel and user space fit together, how a Linux system boots, how administrators interact with it through shells and the CLI, how distributions differ, and why a local WSL2 environment is useful for learning but not equivalent to a production server.

The module combines theory notes with a read-only practical lab performed in **WSL2 Ubuntu on Windows 11**. The verified lab confirmed system identity, shell and process identity, and systemd state, and checked for failed systemd units. It was **not** performed on a production VPS or cloud instance.

## Module Topics

| # | Topic | Focus | Detailed notes |
|---:|---|---|---|
| 1 | What is Linux? | Kernel vs operating system, core characteristics, and where Linux is used | [Notes](notes.md#1-what-is-linux) |
| 2 | Linux Architecture | Hardware, kernel, system call interface, user-space libraries/shell/utilities, and applications | [Notes](notes.md#2-linux-architecture) |
| 3 | Linux Kernel | Core responsibilities, kernel vs distribution, and kernel version evidence | [Notes](notes.md#3-linux-kernel) |
| 4 | Shell and Terminal | Definitions, Bash, default login shell vs current shell process | [Notes](notes.md#4-shell-and-terminal) |
| 5 | Linux Distributions | What a distribution bundles, package management, LTS releases, and distro identity | [Notes](notes.md#5-linux-distributions) |
| 6 | CLI vs GUI | Text-based vs graphical interfaces and their role in server operations | [Notes](notes.md#6-cli-vs-gui) |
| 7 | Linux Boot Process | Firmware, GRUB, kernel, initramfs, root filesystem, systemd, targets, and login | [Notes](notes.md#7-linux-boot-process) |
| 8 | WSL2 vs Linux Server | Comparison and why WSL2 is suitable for learning but not a production equivalent | [Notes](notes.md#8-wsl2-vs-linux-server) |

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

These values were verified locally in WSL2 Ubuntu on Windows 11. They were **not** obtained from a production VPS or cloud server, and they are recorded here without modification.

## Documentation Set

| File | Contents |
|---|---|
| [`README.md`](README.md) | Module overview, verified environment, documentation index, progress status, and learning outcomes (this page) |
| [`notes.md`](notes.md) | Theory notes for all eight topics: definition, how it works, DevOps relevance, examples, and commands |
| [`practical-lab.md`](practical-lab.md) | Command purposes, verified results, illustrative outputs, command distinctions, and the troubleshooting lab |
| [`interview-questions.md`](interview-questions.md) | 14 Junior DevOps interview questions with short answers and key technical points |

## Supplementary Materials

The repository also contains existing learning documentation under `docs/`. These documents are separate from the Module 01 documentation set and keep their own recorded scope, environment, and status.

| Document | Role |
|---|---|
| [Linux Architecture](../../docs/01-linux-architecture.md) | Supplementary advanced architecture material: `/proc`, memory monitoring, load average, `strace`, kernel logs, and production troubleshooting |
| [Linux Filesystem Management](../../docs/02-linux-filesystem-management.md) | Module 02 learning documentation covering Linux filesystem administration |

## Progress Status

| Checkpoint | Status |
|---|---|
| Theory | Completed |
| Practical Lab | Verified |
| Troubleshooting | Completed |
| Interview Assessment | Passed — 94.3% |
| Documentation | In Progress |
| GitHub Publishing | Pending |

Module 01 is **not** marked fully complete until documentation review and GitHub publishing are verified.

## Learning Outcomes

By completing the theory and verified practical work for Module 01, I can:

- Explain what Linux is and distinguish the Linux kernel from a Linux distribution.
- Describe the simplified Linux architecture and the roles of user space, kernel space, and system calls.
- Outline the main responsibilities of the Linux kernel.
- Distinguish a terminal from a shell and CLI from GUI, and identify the default login shell and current shell process.
- Describe the typical Linux boot process, including GRUB, initramfs, PID 1, systemd, targets, and services.
- Interpret verified system identity and systemd state information from the lab environment.
- Explain why WSL2 is suitable for local Linux learning but is not equivalent to a production VPS or EC2 instance.
- Identify failed systemd units and describe the first follow-up diagnostic commands when a failure appears.

## Scope and Limitations

- This is an introductory module. It does not claim advanced kernel tuning, production hardening, cloud administration, or incident remediation experience.
- The documented lab commands are read-only inspection commands; they do not change system configuration, services, targets, or shell settings.
- The troubleshooting check reported zero failed systemd units. No unit failure was deliberately created, and no failure was fixed.
- WSL2 results are local learning results and are not presented as production server results.

## Navigation

- [Study Notes](notes.md)
- [Practical Lab](practical-lab.md)
- [Interview Questions](interview-questions.md)
- [Project Home](../../README.md)
