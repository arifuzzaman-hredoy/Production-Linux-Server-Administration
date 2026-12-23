# Production Linux Server Administration

**Project 02 — DevOps Engineer Job Preparation Roadmap (2026–2027)**

A hands-on Linux administration portfolio project focused on building practical, production-relevant skills for Junior DevOps Engineer roles. This repository currently documents **Module 01 — Linux Fundamentals**, including theory notes, a verified practical lab in WSL2 Ubuntu, troubleshooting, and interview preparation.

> **Project status:** In progress. Module 01 documentation is being finalized, and GitHub publishing has not yet been verified. Nothing in this repository represents production server experience unless explicitly stated.

## Current Module: Module 01 — Linux Fundamentals

Module 01 covers eight foundational topics:

1. What is Linux?
2. Linux Architecture
3. Linux Kernel
4. Shell and Terminal
5. Linux Distributions
6. CLI vs GUI
7. Linux Boot Process
8. WSL2 vs Linux Server

### Module Documentation

| Document | Contents |
|---|---|
| [Module 01 Overview](modules/01-linux-fundamentals/README.md) | Module scope, verified environment, learning outcomes, and progress status |
| [Study Notes](modules/01-linux-fundamentals/notes.md) | Definition, operation, DevOps relevance, examples, and commands for all eight topics |
| [Practical Lab](modules/01-linux-fundamentals/practical-lab.md) | Verified environment, command reference, example outputs, and troubleshooting lab |
| [Interview Questions](modules/01-linux-fundamentals/interview-questions.md) | 14 Junior DevOps interview questions with short answers and key technical points |

### Progress Status

| Checkpoint | Status |
|---|---|
| Theory | Completed |
| Practical Lab | Verified |
| Troubleshooting | Completed |
| Interview Assessment | Passed — 94.3% |
| Documentation | In Progress |
| GitHub Publishing | Pending |

Module 01 is not marked fully complete until documentation review and GitHub publishing are verified.

## Verified Lab Environment

The Module 01 lab was performed on **Windows 11** using **WSL2 Ubuntu**, not on a production VPS or cloud server. The verified distribution, kernel, shell, and systemd values are recorded in the [Module 01 Overview](modules/01-linux-fundamentals/README.md) and [Practical Lab](modules/01-linux-fundamentals/practical-lab.md).

## Repository Structure

```text
Production-Linux-Server-Administration/
├── README.md
├── LICENSE
├── docs/
│   ├── 01-linux-architecture.md
│   └── 02-linux-filesystem-management.md
└── modules/
    └── 01-linux-fundamentals/
        ├── README.md
        ├── notes.md
        ├── practical-lab.md
        └── interview-questions.md
```

## Documentation Conventions

- **Verified values** come only from the Module 01 lab environment recorded in the module documentation.
- **Actual output** is shown verbatim only where it was captured; the `systemctl --failed` transcript is the verbatim command output for Module 01.
- **Illustrative examples** are clearly labeled and use placeholders for fields that were not recorded. They are not presented as captured lab results.
- WSL2 observations are described as local learning results, not production server results.

## Existing Learning Documentation

`docs/` contains existing learning documentation preserved as part of the repository. It is separate from the Module 01 documentation set, and each guide records its own scope, environment, and status.

| Document | Role |
|---|---|
| [Linux Architecture](docs/01-linux-architecture.md) | Supplementary advanced architecture material for Module 01: kernel, user space vs kernel space, system calls, `/proc`, memory monitoring, load average, `strace`, kernel logs, and production troubleshooting |
| [Linux Filesystem Management](docs/02-linux-filesystem-management.md) | Module 02 learning documentation: filesystem hierarchy, paths, file operations, search, inodes, links, disk usage, backups, and rollback |

## Pending

- [ ] Complete final review of Module 01 documentation.
- [ ] Publish Module 01 documentation to GitHub and verify the published result.
- [ ] Do not mark Module 01 fully complete until documentation review and GitHub publishing are verified.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
