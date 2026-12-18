# Linux File Permissions – CHMOD and CHOWN

## 1. Overview

This lab explores Linux file permissions, ownership and access control using the Ubuntu command line.

The objective was to develop practical experience managing file and directory permissions, changing ownership, and troubleshooting access issues.

## 2. Learning Objectives

- Understand Linux file permission structures.
- Interpret read, write and execute permissions.
- Use numerical and symbolic CHMOD notation.
- Change file and directory ownership using CHOWN.
- Change group ownership using CHGRP.
- Apply permissions and ownership recursively.
- Understand the differences between file and directory permissions.
- Inspect and troubleshoot Linux access restrictions.

## 3. Linux Permission Fundamentals

### Permission Types

| Permission | Symbol | Description |
|---|---|---|
| Read | `r` | View file contents or list directory contents |
| Write | `w` | Modify files or create and remove directory entries |
| Execute | `x` | Execute files or traverse directories |

### Permission Categories

| Category | Symbol | Description |
|---|---|---|
| Owner | `u` | File owner |
| Group | `g` | Associated group |
| Others | `o` | All other users |
| All | `a` | Owner, group and others |

### Numerical Permissions

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Common permission combinations practised:

| Number | Permissions |
|---|---|
| `600` | Owner read/write |
| `640` | Owner read/write, group read |
| `644` | Owner read/write, group and others read |
| `700` | Owner full access |
| `740` | Owner full access, group read |
| `750` | Owner full access, group read/execute |
| `755` | Owner full access, group and others read/execute |

## 4. Commands Practised

### CHMOD – Change Permissions

Numerical notation:

```bash
chmod 755 filenameX
