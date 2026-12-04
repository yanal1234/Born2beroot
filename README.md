# Debian Home Server

A personal Debian-based home server project focused on Linux administration, remote access, security hardening, system monitoring, and networking.

> This repository documents the personal Debian server and the configuration work performed on it. It is separate from the original 42 Born2beroot virtual-machine submission. Settings such as SSH port 22 and the physical server hardware belong to this personal server, not necessarily to the 42 VM.

## Overview

The goal of this project is to turn a Debian machine into a manageable and secure home server while learning practical Linux system administration.

The work documented here includes:

- Debian installation and package maintenance.
- A dedicated non-root administration account (`yaabed`).
- SSH remote administration and public-key authentication.
- UFW firewall configuration.
- Fail2ban protection for SSH.
- Automatic security updates with `unattended-upgrades`.
- System and hardware monitoring.
- Network-interface inspection and troubleshooting.
- A place to document development tools installed on the server.

## Server specifications

The following specifications were provided during project documentation. They should be rechecked if the hardware or installation changes.

| Component | Reported specification |
|---|---|
| CPU | Intel Pentium P6200 |
| CPU cores | 2 |
| RAM | Approximately 1.8 GiB |
| Swap | Approximately 1.9 GiB |
| Storage | Approximately 465.8 GB |
| Ethernet | 100 Mbps |
| Operating system | Debian GNU/Linux 13.8 |
| Kernel | 6.12.118 |

Screenshots and command output are stored in [`docs/screenshots/`](docs/screenshots/).

## Features and configuration

### 1. Operating system and package management

- Debian GNU/Linux 13 (Trixie) is used as the server operating system.
- APT repositories and package sources were configured.
- The system and essential packages were updated.
- The Linux kernel version is documented in the specifications section.

Useful commands:

```bash
cat /etc/os-release
uname -r
sudo apt update
sudo apt upgrade
```

### 2. User management

- A regular administration account named `yaabed` is configured.
- The account is a member of the `sudo` group.
- Administrative commands are run through `sudo` instead of using the root account for everyday work.

Useful commands:

```bash
id yaabed
groups yaabed
getent group sudo
sudo -l
```

### 3. SSH remote access

The personal server's SSH service is configured for remote administration.

Documented configuration:

- OpenSSH Server installed and enabled.
- SSH service enabled at startup.
- Ed25519 SSH key pair created for key-based authentication.
- Public key installed for the intended remote account.
- Direct root login over SSH disabled.
- Password-based SSH authentication disabled after key-based access was tested.
- SSH access tested from a separate client.

The personal server configuration described here uses port `22`. This is distinct from the 42 Born2beroot VM configuration, which was configured to use port `4242`.

Useful commands:

```bash
sudo systemctl status ssh --no-pager
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
ss -tlnp | grep ssh
```

Connect from a client:

```bash
ssh yaabed@SERVER_IP
```

If a non-default SSH port is configured, specify it with `-p PORT`.

**Security note:** Keep an existing SSH session open while testing a new key-based session. Do not disable password authentication until key-based login has been confirmed from another terminal.

### 4. Firewall — UFW

UFW (Uncomplicated Firewall) is used to manage the server's host firewall.

The documented personal-server setup allows SSH traffic on port `22`. Check the actual rules before relying on this description:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Only expose services that are intentionally used. If the SSH port changes, update the firewall rule before closing the current SSH session.

### 5. Fail2ban

Fail2ban is configured to help protect SSH against repeated failed authentication attempts.

Reported SSH jail settings:

| Setting | Value | Meaning |
|---|---:|---|
| `maxretry` | 5 | Failed attempts allowed before a ban |
| `findtime` | 600 seconds | Window in which failures are counted |
| `bantime` | 600 seconds | Duration of the ban |

Useful commands:

```bash
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

### 6. Automatic security updates

`unattended-upgrades` was installed and configured using Debian's configuration tools to prepare the system for automatic security updates.

Useful checks:

```bash
sudo systemctl status unattended-upgrades --no-pager
sudo unattended-upgrade --dry-run --debug
```

The dry-run command is useful for inspecting what the updater would do. Review the output and local configuration to confirm which repositories and update origins are enabled.

### 7. System monitoring tools

The following interactive tools were installed and tested, as reported during setup:

| Tool | Purpose |
|---|---|
| `htop` | Interactive view of processes, CPU, memory, and system load |
| `btop` | Interactive dashboard for CPU, RAM, network, storage, and processes |
| `ncdu` | Interactive disk-usage analysis |

Run them with:

```bash
htop
btop
sudo ncdu /
```

### 8. Hardware and networking

The `ethtool` utility is used to inspect Ethernet-interface properties.

Reported interface name: `enp6s0`.

Useful commands:

```bash
ip -br addr
ip link
ip route
ip route get 1.1.1.1
sudo ethtool enp6s0
```

These commands help identify:

- Interface names and operational state.
- IPv4/IPv6 addresses.
- MAC addresses.
- Default gateway and routing decisions.
- Link speed and duplex mode, when supported by the adapter and driver.

### 9. Development environment

The following tools were included in the installation plan. **Do not treat every item as installed unless it has been verified on the server.**

| Tool | Intended use | Status |
|---|---|---|
| Git | Version control | Verify on server |
| Node.js | JavaScript runtime | Verify on server |
| npm | JavaScript package manager | Verify on server |
| Python 3 | Python development | Verify on server |
| Python `venv` | Isolated Python environments | Verify on server |
| GCC | C compiler | Verify on server |
| G++ | C++ compiler | Verify on server |
| MariaDB Server | Relational database server | Verify on server |
| MariaDB Client | Database client | Verify on server |
| React + Vite | Frontend development tooling | Project-level dependencies; verify separately |

To check common tools:

```bash
git --version
node --version
npm --version
python3 --version
gcc --version
g++ --version
mariadb --version
```

React and Vite are generally installed as project dependencies, not as system-wide server services.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── configs/
│   └── examples/
│       └── README.md
├── docs/
│   ├── installation.md
│   ├── networking.md
│   ├── security.md
│   └── screenshots/
│       └── .gitkeep
└── scripts/
    └── README.md
```

Only add real configuration files and scripts after reviewing them and removing secrets or machine-specific information.

## Future improvements

These are ideas for future work, not features claimed as completed:

- Cockpit for browser-based server administration.
- Nginx for hosting web applications.
- `tmux` for persistent terminal sessions.
- DHCP reservation for a stable local IP address.
- A domain name and HTTPS with Let's Encrypt.
- Automated backups with tested restore procedures.
- Service monitoring and alerting.
- Docker for containerized workloads.

## Screenshots

Add your own screenshots to `docs/screenshots/`. Suggested filenames:

- `system-info.png`
- `hardware.png`
- `storage.png`
- `network.png`
- `ssh.png`
- `firewall.png`
- `fail2ban.png`
- `security-updates.png`
- `htop.png`
- `btop.png`
- `ncdu.png`

Example:

```md
![Network configuration](docs/screenshots/network.png)
```

Do not include screenshots that expose passwords, private SSH keys, tokens, public IP addresses you do not want to disclose, or other sensitive information.

## Resources

- [Debian Documentation](https://www.debian.org/doc/)
- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [UFW documentation](https://manpages.debian.org/ufw)
- [Fail2ban documentation](https://www.fail2ban.org/)
- [Unattended Upgrades documentation](https://wiki.debian.org/UnattendedUpgrades)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [ethtool manual](https://man7.org/linux/man-pages/man8/ethtool.8.html)

## AI usage

AI assistance was used as a learning and documentation aid to:

- Explain Linux commands and system-administration concepts.
- Help troubleshoot package, SSH, firewall, and networking configuration.
- Explain monitoring utilities and hardware information.
- Organize project documentation and prepare a GitHub README structure.

Configuration and feature claims should reflect commands actually executed and verified on the server. The project owner is responsible for understanding and validating the final configuration.
