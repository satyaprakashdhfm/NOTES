# 18CSC205J-OS

## Index

- [1. System Architecture & Boot Process](#1-system-architecture-boot-process)
  - [1.1 Hardware to Software Stack](#11-hardware-to-software-stack)
  - [1.2 Boot Process Components](#12-boot-process-components)
  - [1.3 Storage Device Naming](#13-storage-device-naming)
- [2. Standards & Compatibility](#2-standards-compatibility)
  - [2.1 POSIX (Portable Operating System Interface)](#21-posix-portable-operating-system-interface)
  - [2.2 SUS (Single UNIX Specification)](#22-sus-single-unix-specification)
  - [2.3 OS Compliance Matrix](#23-os-compliance-matrix)
- [3. Virtualization Technologies](#3-virtualization-technologies)
  - [3.1 Types of Virtualization](#31-types-of-virtualization)
  - [3.2 Hypervisor Types](#32-hypervisor-types)
  - [3.3 Virtualization Comparison Matrix](#33-virtualization-comparison-matrix)
- [4. Development Environments](#4-development-environments)
  - [4.1 Environment Types Comparison](#41-environment-types-comparison)
  - [4.2 Container Architecture](#42-container-architecture)
- [5. Process Management](#5-process-management)
  - [5.1 Process States & System Calls](#51-process-states-system-calls)
  - [5.2 Process Monitoring Tools](#52-process-monitoring-tools)
- [6. File Systems & Permissions](#6-file-systems-permissions)
  - [6.1 File System Hierarchy](#61-file-system-hierarchy)
  - [6.2 Hidden Directories (.folders)](#62-hidden-directories-folders)
  - [6.3 File Permissions System](#63-file-permissions-system)
    - [6.3.1 Permission Structure (ls -l output)](#631-permission-structure-ls-l-output)
    - [6.3.2 Permission Values](#632-permission-values)
    - [6.3.3 Common Permission Combinations](#633-common-permission-combinations)
- [7. Networking & Services](#7-networking-services)
  - [7.1 Network Configuration](#71-network-configuration)
  - [7.2 Service Management (systemd)](#72-service-management-systemd)

---

<a id="operating-system-concepts"></a>

# Operating System Concepts

<a id="1-system-architecture-boot-process"></a>

# 1. System Architecture & Boot Process

<a id="11-hardware-to-software-stack"></a>

## 1.1 Hardware to Software Stack
```
Hardware → Kernel (OS) → File System & Desktop GUI & Network
```

<a id="12-boot-process-components"></a>

## 1.2 Boot Process Components
| Component | Example Device | Purpose |
|-----------|----------------|---------|
| Bootloader (GRUB) | /dev/sda1 | Loads kernel + initrd |
| Kernel | /boot/vmlinuz | Core of the OS |
| Initrd/Initramfs | /boot/initrd.img | Helps mount root filesystem |
| Root filesystem | /dev/sda2 | Actual Linux system files |
| Swap (optional) | /dev/sda3 | Extra virtual memory |

<a id="13-storage-device-naming"></a>

## 1.3 Storage Device Naming
- **sda** = SCSI Disk A (entire disk)
- **sda1, sda2, sda3** = Partitions on that disk
- Example Layout:
  ```
  sda      -> Entire disk 
  ├─ sda1 -> /boot partition 
  ├─ sda2 -> Linux root `/` 
  └─ sda3 -> swap area
  ```

<a id="2-standards-compatibility"></a>

# 2. Standards & Compatibility

<a id="21-posix-portable-operating-system-interface"></a>

## 2.1 POSIX (Portable Operating System Interface)
**Purpose**: Ensure portability and compatibility between Unix-like systems

| Category | Features / Examples |
|----------|-------------------|
| System APIs | fork(), exec(), wait(), open(), read(), write() |
| Shell & Scripting | /bin/sh, scripting rules, command substitution |
| Utilities & Commands | ls, cat, grep, awk, sed, cp, mv, find |
| Threads | POSIX Threads (pthreads): mutexes, condition variables |
| Signals & IPC | kill(), signal(), pipe(), mmap(), semaphores |
| Filesystem & I/O | File descriptors, hierarchical FS, symbolic links |
| File Permissions | Classic rwx model (user/group/others) |
| Process Control | Process groups, sessions, setuid(), nice() |

<a id="22-sus-single-unix-specification"></a>

## 2.2 SUS (Single UNIX Specification)
**Purpose**: Define what it means to be a "UNIX®" operating system

| Aspect | POSIX | SUS |
|--------|-------|-----|
| Owner | IEEE | The Open Group |
| Goal | Portability of Unix-like APIs | Define and certify true UNIX® systems |
| Scope | Core APIs, shell, utilities | POSIX + extra utilities + branding |
| Certification | Not required | Mandatory for UNIX® branding |

<a id="23-os-compliance-matrix"></a>

## 2.3 OS Compliance Matrix
| OS | POSIX Compliance | SUS Certified | Trademarked UNIX® |
|----|-----------------|---------------|-------------------|
| Unix (AIX, HP-UX, Solaris) | ✅ Yes | ✅ Yes | ✅ Yes |
| macOS | ✅ Yes | ✅ Yes | ✅ Yes |
| Linux | ⚠️ Partial | ❌ No | ❌ No |
| Windows | ❌ No | ❌ No | ❌ No |

<a id="3-virtualization-technologies"></a>

# 3. Virtualization Technologies

<a id="31-types-of-virtualization"></a>

## 3.1 Types of Virtualization
| Type | Description | Example Tools |
|------|-------------|---------------|
| Hardware Virtualization | Virtualizing physical hardware | Hyper-V, KVM, VMware, VirtualBox |
| OS-Level Virtualization | Sharing single OS kernel | Docker, LXC |
| Application Virtualization | Running apps isolated from host | Wine, App-V |

<a id="32-hypervisor-types"></a>

## 3.2 Hypervisor Types
| Type | Description | Example Products |
|------|-------------|------------------|
| Type 1 | Bare Metal - runs directly on hardware | Microsoft Hyper-V, VMware ESXi, KVM, Xen |
| Type 2 | Hosted - runs on top of an OS | VirtualBox, VMware Workstation, QEMU |

<a id="33-virtualization-comparison-matrix"></a>

## 3.3 Virtualization Comparison Matrix
| Software | Type | Requires Hypervisor | OS Kernel Used | Runs On |
|----------|------|-------------------|----------------|---------|
| Hyper-V | Hardware Virtualization | ✅ Yes | Real Kernel (Guest) | Windows Pro/Enterprise |
| VirtualBox | Hardware Virtualization | ✅ Yes | Real Kernel (Guest) | Windows/Linux/macOS |
| WSL 1 | System Call Translation | ❌ No | Windows NT Kernel | Windows 10+ |
| WSL 2 | Lightweight VM | ✅ Yes (Hyper-V) | Real Linux Kernel | Windows 10+ |
| Docker Desktop | OS-Level/Container | ✅ Yes | Shared Linux Kernel | Windows 10+ |

<a id="4-development-environments"></a>

# 4. Development Environments

<a id="41-environment-types-comparison"></a>

## 4.1 Environment Types Comparison
| Environment | Hardware Access | File System | Network | GUI |
|-------------|----------------|-------------|---------|-----|
| **Dual Boot** | Direct | Separate (ext4) | Same IP (different boots) | Full DE |
| **Virtual Machine** | Virtual | Separate (ext4) | Different IP | Full GUI |
| **WSL 1** | Shared | Shared (NTFS) | Same IP | Needs X Server |
| **WSL 2** | Virtual | Separate (ext4 VHD) | Same IP | Needs X Server |
| **Containers** | Shared Kernel | Layered (UnionFS) | Isolated namespaces | Headless |

<a id="42-container-architecture"></a>

## 4.2 Container Architecture
```
Hardware → Kernel(OS) → Container Runtime (Docker) → 
Namespaces (Process/Network/FS isolation) → 
Cgroups (Resource limits) → 
UnionFS (Layered file system) → 
Containerized Application
```

<a id="5-process-management"></a>

# 5. Process Management

<a id="51-process-states-system-calls"></a>

## 5.1 Process States & System Calls
- **Process Creation**: fork(), exec(), wait()
- **Process Control**: setuid(), nice(), process scheduling
- **Inter-Process Communication**: pipe(), mmap(), semaphores, message queues
- **Signal Handling**: kill(), signal(), alarm()

<a id="52-process-monitoring-tools"></a>

## 5.2 Process Monitoring Tools
| Tool | Type | Features |
|------|------|----------|
| ps | Static snapshot | Simple process listing |
| htop | Real-time interactive | Process monitoring, sorting, killing |
| top | Real-time basic | Continuously updating, less interactive |

<a id="6-file-systems-permissions"></a>

# 6. File Systems & Permissions

<a id="61-file-system-hierarchy"></a>

## 6.1 File System Hierarchy
| Directory | Purpose |
|-----------|---------|
| /boot | Kernel files, bootloader |
| /home | User home directories |
| /etc | Configuration files |
| /var | Variable data (logs, caches) |
| /usr | User programs and libraries |
| /tmp | Temporary files |
| /dev | Device files |
| /proc | Process information |

<a id="62-hidden-directories-folders"></a>

## 6.2 Hidden Directories (.folders)
| Folder | Purpose |
|--------|---------|
| .m2 | Maven config and local repository |
| .bashrc | Shell startup script |
| .git | Git repository metadata |
| .config | App settings (GNOME, VS Code, etc.) |
| .cache | App caches |
| .local | App installs, user data |
| .ssh | SSH keys and configs |

<a id="63-file-permissions-system"></a>

## 6.3 File Permissions System
<a id="631-permission-structure-ls-l-output"></a>

### 6.3.1 Permission Structure (ls -l output)
| Position | Meaning | Example (drwxr-xr-x) |
|----------|---------|---------------------|
| 1st char | File type | d (Directory), - (File), l (Link) |
| 2-4 | Owner Permissions | rwx (Read, Write, Execute) |
| 5-7 | Group Permissions | r-x (Read, No Write, Execute) |
| 8-10 | Others Permissions | r-x (Read, No Write, Execute) |

<a id="632-permission-values"></a>

### 6.3.2 Permission Values
| Symbol | Meaning | Octal Value |
|--------|---------|-------------|
| r | Read | 4 |
| w | Write | 2 |
| x | Execute | 1 |
| - | No permission | 0 |

<a id="633-common-permission-combinations"></a>

### 6.3.3 Common Permission Combinations
| Command | Octal | Permissions | Use Case |
|---------|-------|-------------|----------|
| chmod 777 | 777 | rwxrwxrwx | Full access for everyone |
| chmod 755 | 755 | rwxr-xr-x | Executable files, directories |
| chmod 644 | 644 | rw-r--r-- | Regular files |
| chmod 600 | 600 | rw------- | Private files |
| chmod 400 | 400 | r-------- | Read-only files |

<a id="7-networking-services"></a>

# 7. Networking & Services

<a id="71-network-configuration"></a>

## 7.1 Network Configuration
- **Interface Management**: ip a, ifconfig
- **Connection Testing**: ping, netstat -tulnp
- **Service Management**: systemctl (systemd)

<a id="72-service-management-systemd"></a>

## 7.2 Service Management (systemd)
- **systemd**: Main system and service manager
- **systemctl**: Command-line tool to control systemd
- **Common Commands**:
  - `systemctl start service`
  - `systemctl stop service`
  - `systemctl enable service` (auto-start at boot)
  - `systemctl status service`
