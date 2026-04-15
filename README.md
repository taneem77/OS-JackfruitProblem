# Supervised Multi-Container Runtime with Kernel Memory Monitor

## Team Members

* **PES1UG24CS491** – Tanisha Mathur
* **PES1UG24CS489** – Pavithra Reddy

---

## Overview

This project implements a lightweight container runtime in user space along with a Linux kernel module for monitoring and enforcing memory limits on containers.

The runtime supports container creation and isolation using the `clone()` system call and Linux namespaces. It also provides container lifecycle management, logging, and inter-process communication between client and supervisor.

By bridging user-space orchestration with kernel-space resource guarding, this project demonstrates the fundamental building blocks of modern containerization technology.

The system consists of:

* User-space runtime (`engine.c`)
* Kernel module (`monitor.c`)

---

## Architecture

### User Space (engine.c)

The user-space runtime is responsible for managing containers and handling client requests. It acts as the primary controller for container management and client-side interactions.

**Key components:**

* **Supervisor Architecture:** Implements a persistent supervisor process that manages container states and communicates via **UNIX Domain Sockets**
* **Lifecycle Management:** Supports robust commands including:
  * `start` – Launch new containers
  * `stop` – Terminate containers
  * `ps` – List running containers
  * `logs` – Retrieve container logs
* **Logging System:**
  * Bounded buffer (producer-consumer model)
  * Dedicated logging thread to prevent I/O blocking
  * File-based persistent logs stored at `logs/<container>.log`
* **Graceful Shutdown:** 
  * Uses `SIGTERM` for container termination
  * Automatic fallback to `SIGKILL` for unresponsive containers
* **Client-Server Architecture:** Request/response communication between client and supervisor

---

### Containerization & Isolation

Isolation is achieved by leveraging native Linux kernel primitives to sandbox processes:

**Process Creation:**

* `clone()` system call for creating isolated processes
* Each container spawned in a private environment

**Linux Namespaces:**

* **PID Namespace:** Isolates the process ID hierarchy (container process identifies as PID 1)
* **UTS Namespace:** Isolates system hostname and domain name
* **Mount Namespace:** Provides independent filesystem view

**Filesystem Sandboxing:**

* `chroot()` to confine the process within a minimal `rootfs`
* Minimal root filesystem template (`rootfs`) used for container roots
* Mounting `/proc` inside the container to allow system tools to reflect isolated state accurately

---

### Kernel Space (monitor.c)

The kernel module provides low-level oversight, ensuring containers adhere to assigned resource limits.

**Key components:**

* **Character Device:** Interfaces with user space via `/dev/container_monitor`
* **State Tracking:** Maintains a thread-safe **Linked List** to monitor all active container processes
* **Resource Auditing:** Employs a **Kernel Timer** for periodic memory usage evaluation
* **Limit Enforcement:**
  * **Soft Limit:** Triggers warning messages logged to kernel ring buffer (visible via `dmesg`)
  * **Hard Limit:** Forces immediate termination of process to protect host system integrity
* **Synchronization:** Uses mutexes for thread-safe operations
* **IPC:** Facilitates communication with user-space engine through the `ioctl` interface

---

## Key Features

* **Multi-Container Support:** Simultaneous orchestration of multiple isolated environments
* **Namespace Isolation:** Secure partitioning of PID, UTS, and Mount points
* **Process Creation:** From-scratch implementation using `clone()`
* **Filesystem Isolation:** Using `chroot()` with minimal rootfs
* **Kernel Enforcement:** Real-time memory auditing and policy-driven process termination
* **Threaded Logging:** High-performance, synchronized logging with persistent storage
* **Bounded Buffer:** Producer-consumer model prevents I/O blocking
* **Structured IPC:** Reliable client-supervisor communication via UNIX sockets
* **Signal Handling:** Graceful container shutdown with SIGTERM/SIGKILL fallback
* **Persistent Logs:** File-based container logs in `logs/` directory

---

## How to Run

### 1. Build the Project

```bash
make
```

### 2. Load Kernel Module

```bash
sudo insmod monitor.ko
```

### 3. Start Supervisor

```bash
sudo ./engine supervisor rootfs
```

### 4. Container Management Commands

#### Start Container

```bash
sudo ./engine start c1 rootfs /bin/bash
```

#### Inside Container (Examples)

Display PID (should show 1):
```bash
echo $$
```

Display hostname (should match container ID):
```bash
echo $(</proc/sys/kernel/hostname)
```

#### List Containers

```bash
sudo ./engine ps
```

#### View Container Logs

```bash
sudo ./engine logs c1
```

#### Stop Container

```bash
sudo ./engine stop c1
```

---

## Verification & Expected Output

### Isolation Tests

* **PID Isolation Test:** Running `echo $$` inside a container should return PID 1
* **Hostname Test:** The hostname inside the container will match the assigned Container ID
* **Mount Isolation:** Each container has independent filesystem view via `/proc`

### Logging and Monitoring

* **Persistent Logs:** Check `logs/` directory for automated session captures
* **Log Files:** Created as `logs/<container>.log` for each container
* **Kernel Feedback:** Use `dmesg` to view memory monitoring logs and limit enforcement actions
* **Kernel Ring Buffer:** Soft and hard limit violations logged to dmesg

### Runtime Behavior

* Container starts successfully with unique PID on host side
* Inside container:
  * PID appears as 1 (PID namespace isolation)
  * Hostname matches container ID (UTS namespace isolation)
  * Logs are printed via logging system
* Memory limits are enforced at kernel level

---

## Project Structure

```
engine.c                    – Core user-space runtime and supervisor logic
monitor.c                   – Linux kernel module for memory monitoring
monitor_ioctl.h             – IOCTL interface definitions for kernel-user communication
Makefile                    – Build configuration for entire system
logs/                       – Directory for container-specific persistent logs
rootfs/                     – Minimal filesystem template used for container roots
```

---

## Technical Implementation Details

### Producer-Consumer Model

* Bounded buffer prevents unbounded memory growth
* Dedicated logging thread decouples I/O operations
* Ensures non-blocking container operations

### Kernel Module Design

* Timer-based periodic monitoring prevents expensive continuous polling
* Mutex synchronization ensures thread-safe linked list operations
* Two-tier limit system (soft/hard) provides flexibility and safety

### IPC Mechanism

* UNIX domain sockets provide local process communication
* Structured request-response protocol for reliability
* Character device (/dev/container_monitor) for kernel-user interaction

### Namespace Implementation

* PID namespace makes container PID 1 within its namespace
* UTS namespace isolates hostname configuration
* Mount namespace provides independent filesystem trees

---

## Conclusion

This project serves as a comprehensive implementation of Linux System Programming concepts. By integrating:

* Process creation with `clone()`
* Namespace-based isolation (PID, UTS, Mount)
* Filesystem isolation using `chroot()`
* Kernel-user communication via ioctl
* Memory monitoring via kernel module
* IPC and concurrent logging mechanisms
* Graceful process lifecycle management

The system provides a Docker-like environment implemented from scratch, demonstrating core operating system concepts in practice and highlighting the fundamental building blocks of modern cloud infrastructure and containerization technology.

---

## Learning Outcomes

We understood:

* Linux system call interface (`clone()`, `chroot()`, `ioctl()`)
* Namespace implementation and isolation
* Kernel module development
* Inter-process communication patterns
* Thread synchronization and concurrent programming
* Process lifecycle management
* Resource monitoring and enforcement
* Container orchestration principles