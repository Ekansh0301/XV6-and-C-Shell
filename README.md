# XV6 and C Shell Workspace

> A collection of operating systems and systems programming projects in C, featuring an enhanced xv6 kernel for RISC-V and a custom Unix-like shell with process management, I/O redirection, and command logging.

[![Language](https://img.shields.io/badge/Language-C99%2FC11-00599C?style=for-the-badge&logo=c&logoColor=white)](https://gcc.gnu.org/)
[![Kernel](https://img.shields.io/badge/Kernel-xv6%20(RISC--V)-6C63FF?style=for-the-badge)]()
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20QEMU-FCC624?style=for-the-badge&logo=linux&logoColor=black)]()
[![Build](https://img.shields.io/badge/Build-GNU%20Make-success?style=for-the-badge)]()
[![Shell](https://img.shields.io/badge/Shell-Custom%20Unix%20Shell-2B3137?style=for-the-badge)]()

---

## Table of Contents

- [Overview](#overview)
- [Project 1: Enhanced-XV6 Operating System](#project-1-enhanced-xv6-operating-system)
  - [System Architecture](#system-architecture)
  - [Key Enhancements](#key-enhancements)
  - [Build & Run](#build--run-xv6)
- [Project 2: C-Shell](#project-2-c-shell)
  - [Core Features](#core-features)
  - [Component Overview](#component-overview)
  - [Build & Run](#build--run-shell)
- [Repository Structure](#repository-structure)
- [Contact](#contact)

---

## Overview

This repository contains two independent systems programming projects:

1. **Enhanced xv6** — A modified version of the xv6 teaching operating system (RISC-V) with new system calls, alternative scheduling policies, and a lazy copy-on-write fork implementation.

2. **C-Shell** — A fully interactive command-line interpreter in C supporting built-in commands, aliases, pipes, I/O redirection, background process management, persistent command logging, and HTTP-based man page retrieval.

---

## Project 1: Enhanced-XV6 Operating System

An enhanced version of xv6, a re-implementation of Unix V6 adapted for modern RISC-V multiprocessor systems. Modifications focus on system call instrumentation, user-level signal-like alerting, pluggable CPU scheduling, and memory-efficient process creation.

### System Architecture

```mermaid
flowchart TB
    subgraph UserSpace["User Space"]
        U1[syscount]
        U2[alarmtest]
        U3[user programs]
    end

    subgraph KernelSpace["Kernel Space"]
        SC["System Call Layer
• getSysCount
• sigalarm / sigreturn
• settickets"]
        SCHED["Scheduler
• Round-Robin (default)
• Lottery (LBS)
• MLFQ"]
        MM["Memory Manager
• Lazy CoW Fork
• Read-Only Shared Pages
• Page Fault Handler"]
    end

    U1 --> SC
    U2 --> SC
    SC --> SCHED
    SC --> MM
```

### Key Enhancements

| Feature                               | Description                                                                                                                                                    |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **getSysCount**                       | New system call that tracks per-process system call invocations using a bit mask. Includes a `syscount` user program to display call statistics.               |
| **sigalarm / sigreturn**              | User-level periodic CPU tick alerting. `sigalarm(interval, handler)` triggers a handler after _n_ ticks; `sigreturn()` restores process state.                 |
| **Lottery-Based Scheduling (LBS)**    | Preemptive scheduler with ticket allocation. Processes call `settickets(int)` to adjust CPU share. Default is 1 ticket per process.                            |
| **Multi-Level Feedback Queue (MLFQ)** | Preemptive scheduler with four priority queues (0–3), varying time slices, and priority boosting to prevent starvation.                                        |
| **Lazy Copy-on-Write Fork**           | `fork()` shares pages read-only between parent and child. Private copies are created only on write attempts via page fault handling, reducing memory overhead. |

### Build & Run (xv6)

**Prerequisites:** RISC-V "newlib" toolchain, QEMU compiled for `riscv64-softmmu`.

```bash
# Default Round-Robin
make clean && make qemu

# Lottery-Based Scheduling
make clean && make qemu SCHEDULER=LBS

# Multi-Level Feedback Queue
make clean && make qemu SCHEDULER=MLFQ
```

---

## Project 2: C-Shell

A custom Unix-like shell implemented in C with support for built-in commands, aliases, custom functions, I/O redirection, piping, and process management.

### Core Features

- **Command Execution** — Sequential (`;`), piped (`|`), and background (`&`) execution
- **I/O Redirection** — Input (`<`), output (`>`), and append (`>>`) redirection
- **Built-in Commands** — `hop`, `reveal`, `seek`, `neonate`, `log`, `iMan`, `activities`, `bg`, `fg`, `exit`
- **Process Management** — Linked-list tracking of background processes; signal handling for `SIGINT`, `SIGQUIT`, `SIGTSTP`, `SIGCHLD`
- **Command Logging** — Persistent history with deduplication, indexed replay (`log execute <index>`), and purge capability
- **Aliases & Functions** — User-defined shortcuts and custom functions loaded from `.myshrc`
- **Colored Output** — ANSI color coding for errors (red), prompt (cyan), directories (blue), executables (green), and files (white)
- **Man Page Fetching** — `iMan` retrieves and renders HTML man pages from `man.he.net` via raw HTTP GET
- **Smart Prompt** — Displays username, hostname, relative working directory, and foreground process elapsed time (if > 2s)

### Component Overview

| Module           | Responsibility                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `main.c`         | Shell driver: initialization, input loop, cleanup                                           |
| `command.c/h`    | Command parsing, alias resolution, pipe/redirection/background handling, built-in dispatch  |
| `display.c/h`    | Prompt rendering with user, host, path, and timing info                                     |
| `hop.c/h`        | Directory navigation with `~`, `-`, `..`, and absolute path support                         |
| `reveal.c/h`     | Directory listing with flags and color-coded output                                         |
| `seek.c/h`       | File/directory search with exact and partial matching                                       |
| `neonate.c/h`    | Prints PID of the most recently created process at user-defined intervals until interrupted |
| `proclore.c/h`   | Process introspection (PID, state, memory, executable path)                                 |
| `iman.c/h`       | TCP socket setup and HTTP GET to fetch man pages from `man.he.net`                          |
| `linkedlist.c/h` | Process control block linked list: add, remove, sort, state lookup                          |
| `log.c/h`        | Persistent command log with automatic trimming to `MAX_LOG_ENTRIES`                         |
| `signal.c/h`     | Signal handlers for `SIGINT`, `SIGQUIT`, `SIGTSTP`, and background `SIGCHLD` reaping        |
| `color.c/h`      | ANSI escape sequence management for terminal color output                                   |
| `.myshrc`        | Configuration file for aliases and custom shell functions                                   |

### Build & Run (Shell)

```bash
cd C-Shell/
make
./a.out
```

---

## Repository Structure

```text
.
├── Enhanced-XV6/                 # Enhanced xv6 kernel and user programs
│   ├── kernel/                   # Kernel source (system calls, scheduler, VM)
│   ├── user/                     # User-space programs (syscount, alarmtest, etc.)
│   ├── Makefile                  # Build system with SCHEDULER flag support
│   └── analysis/                 # Report, plots, sample data, and analysis script
│
├── C-Shell/                      # Custom Unix-like shell
│   ├── src/main.c                # Shell entry point and REPL
│   ├── src/parser/               # Command parsing and execution engine
│   ├── src/core/                 # Prompt rendering and terminal color output
│   ├── src/builtins/             # Directory change, listing, search, and process commands
│   ├── src/runtime/              # Background process tracking, command history, and man-page fetcher
│   ├── .myshrc                   # Alias and function definitions
│   └── makefile                  # Build automation
│
└── README.md                     # This file
```
