# Linux User and Access Management Using Kali Linux

## Project Overview

This project demonstrates practical Linux user and access management using Kali Linux. It documents the process of creating a user account, assigning a password, verifying user identity, and managing administrative privileges.

## Project Objectives

- Create a new Linux user account.
- Assign a password to the newly created user.
- Verify user identity and account information.
- Switch between user accounts.
- Add a user to the sudo group.
- Verify group membership and administrative privileges.

## Tools and Technologies

- Kali Linux
- Linux Command Line Interface (CLI)
- Bash Terminal
- Linux user and group management commands

## Practical Implementation

### 1. Creating a New User

Created a new user account named aliceuser.

Command:
```bash
sudo adduser aliceuser
```

### 2. Verifying User Information

Used the id command to display the user's identity and group information.

```bash
id aliceuser
```

### 3. Switching Between User Accounts

Used the su command to switch to the newly created account.

```bash
su - aliceuser
```

Verified the active user:

```bash
whoami
```

### 4. Assigning Administrative Privileges

Added aliceuser to the sudo group:

```bash
sudo usermod -aG sudo aliceuser
```

Verified group membership:

```bash
groups aliceuser
```

## Results

The practical exercise demonstrated how to:

- Create and configure a Linux user account.
- Verify user identity and account details.
- Switch between user accounts.
- Manage group membership.
- Assign administrative privileges through sudo group membership.

## Skills Developed

- Linux user administration
- Basic access management
- Linux command-line operations
- User and group management
- Administrative privilege management

## Evidence

Screenshots of the practical implementation and command outputs are available in the evidence folder.

The evidence includes:

* 02 – User Creation and Access Management
* 03 – User Account Switching
* 04 – Sudo Group Membership
## Learning Reflection

This practical improved my understanding of Linux user administration and access management. It provided hands-on experience with creating user accounts, verifying identities, managing group membership, and assigning administrative privileges.

---

**Author:** Alice Olusolape Ilori
**Platform:** Kali Linux  
**Project Area:** Linux Administration and Cybersecurity
