# Linux Filesystem Exploration

## Experiment 01 — Understanding the Linux Filesystem

**Date:** 02 December 2026  
**Environment:** Ubuntu 24.04.5 LTS on WSL 2

### Objective
Understand the Linux filesystem hierarchy, explore the home directory, identify hidden files and access Windows files through WSL.

### 1. Exploring the Root Directory

**Command:**
```bash
ls /
```

The root directory `/` is the starting point of the Linux filesystem hierarchy.

Important directories explored:

| Directory | Purpose |
|---|---|
| `/bin` | Essential user commands |
| `/dev` | Device interfaces |
| `/etc` | System configuration |
| `/home` | User home directories |
| `/mnt` | Mounted filesystems |
| `/proc` | Process and kernel information |
| `/root` | Root user's home directory |
| `/tmp` | Temporary files |
| `/usr` | Applications and utilities |
| `/var` | Logs and variable application data |

### 2. Exploring the Home Directory

**Commands:**
```bash
ls /home
ls -la ~
```

**Observations:**
- `/home` contains the personal directory `dishti`.
- `~` represents the current user's home directory.
- `-a` displays hidden files.
- `-l` displays detailed file information.

Examples of hidden configuration files:
- `.bashrc`
- `.profile`
- `.cache`
- `.config`

### 3. Understanding Windows and Linux Filesystem Integration

**Commands:**
```bash
pwd
ls /mnt/c
ls /mnt/c/GitHub/infrastructure-engineering-labs
```

**Observations:**
- Windows C: drive is accessible through `/mnt/c`.
- Windows directories and files can be accessed from Ubuntu.
- The GitHub repository is accessible from the Linux environment.
- Some protected Windows system files return permission-denied messages.

### 4. Key Learnings

1. Linux uses `/` as the root of its filesystem hierarchy.
2. Every file and directory belongs to a filesystem hierarchy.
3. Hidden files begin with a dot (`.`).
4. `~` is shorthand for the current user's home directory.
5. WSL mounts Windows drives under `/mnt/`.
6. Linux permissions control access to files and directories.

### 5. Commands Practised

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls /` | List root directory contents |
| `ls /home` | List home directories |
| `ls -la ~` | List all home directory contents, including hidden files |
| `ls /mnt/c` | List Windows C: drive contents |

### Conclusion

Successfully explored the Linux filesystem hierarchy, examined user configuration files and accessed the Windows filesystem through WSL 2.