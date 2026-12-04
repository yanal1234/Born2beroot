# Debian Home Server

A personal Debian-based home server project focused on Linux system administration, server security, remote access, networking, automation, and system monitoring.

> This repository documents a personal Debian home server. It is separate from the original 42 Born2beroot virtual-machine submission. Configuration details such as SSH port 22 and physical hardware specifications belong to this personal server.

## Project Overview

The goal of this project is to configure and maintain a secure, manageable Debian home server while developing practical Linux system administration skills.

The project covers:

- Debian installation and system maintenance.
- Linux user and group management.
- Administrative privileges using `sudo`.
- Password security and password quality policies.
- SSH remote administration.
- SSH public-key authentication using Ed25519.
- UFW firewall configuration.
- Fail2ban intrusion protection.
- Automatic security updates.
- System and hardware monitoring.
- Network configuration and troubleshooting.
- Development environment preparation.
- Shell scripting and server administration automation documentation.

## Server Specifications

The following specifications were recorded during project setup. They should be rechecked if the hardware or installation changes.

| Component | Specification |
|---|---|
| CPU | Intel Pentium P6200 |
| CPU Cores | 2 |
| RAM | Approximately 1.8 GiB |
| Swap | Approximately 1.9 GiB |
| Storage | Approximately 465.8 GB |
| Ethernet | 100 Mbps |
| Operating System | Debian GNU/Linux 13.8 |
| Kernel | 6.12.118 |
| Network Interface | enp6s0 |

### System Information

![System information](docs/screenshots/system-info.png)

### Hardware Information

![Hardware information](docs/screenshots/hardware.png)

### Storage Information

![Storage information](docs/screenshots/storage.png)

## Features and Configuration

### 1. Operating System and Package Management

The server uses Debian GNU/Linux 13 (Trixie).

APT is used to manage packages, install software, and maintain the system.

Update package information and upgrade installed packages:

```bash
sudo apt update
sudo apt upgrade
```

Check operating system and kernel information:

```bash
cat /etc/os-release
uname -r
hostnamectl
```

### 2. User and Group Management

A dedicated administration account named `yaabed` is used for normal server administration.

The account belongs to the `sudo` group, allowing authorized administrative operations without using the root account for everyday tasks.

Useful commands:

```bash
id yaabed
groups yaabed
getent group sudo
```

Create a new user:

```bash
sudo adduser username
```

Add a user to the sudo group:

```bash
sudo usermod -aG sudo username
```

### 3. Sudo and Administrative Privileges

`sudo` (Superuser Do) allows permitted users to execute administrative commands with elevated privileges.

Instead of working continuously as root, an administrator can execute individual commands using `sudo`.

Examples:

```bash
sudo apt update
sudo systemctl restart ssh
sudo ufw status
sudo -l
```

Important security practices:

- Use a regular account for everyday activities.
- Grant administrative privileges only to trusted users.
- Avoid using root for routine operations.
- Review sudo permissions when managing users.

Inspect sudo permissions:

```bash
sudo -l
getent group sudo
sudo visudo
```

`visudo` safely edits the sudoers configuration and validates its syntax before saving.

### 4. Password Security

Strong passwords are an important part of server security.

A good password should:

- Be sufficiently long.
- Avoid predictable words and personal information.
- Avoid common password patterns.
- Be unique to the server account.
- Never be published in configuration files or Git repositories.

Debian systems can use PAM (Pluggable Authentication Modules) to enforce password quality requirements.

The `libpam-pwquality` package provides password quality checking.

Install it if password quality enforcement is required:

```bash
sudo apt install libpam-pwquality
```

Inspect the configuration:

```bash
sudo nano /etc/security/pwquality.conf
```

Example policy settings:

```ini
minlen = 12
minclass = 3
maxrepeat = 3
```

These example settings require a minimum password length of 12 characters, at least three character classes, and limit repeated consecutive characters.

Check the PAM configuration:

```bash
grep -n pwquality /etc/pam.d/common-password
```

> Password quality enforcement should only be described as enabled after verifying the installed package and active PAM configuration. Do not modify PAM settings without understanding their effect on account authentication.

### 5. SSH Remote Administration

OpenSSH Server provides encrypted remote administration.

Documented configuration:

- OpenSSH Server installed and enabled.
- SSH service configured to start automatically.
- Ed25519 SSH key pair created.
- Public key installed for the intended account.
- Direct root SSH login disabled.
- Password-based SSH authentication disabled after testing key-based login.

The personal server uses SSH port `22`. This is different from the original 42 Born2beroot VM configuration, which uses port `4242`.

Inspect SSH:

```bash
sudo systemctl status ssh --no-pager
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
```

Connect from another machine:

```bash
ssh yaabed@SERVER_IP
```

Generate an Ed25519 key on the client:

```bash
ssh-keygen -t ed25519
```

Install the public key:

```bash
ssh-copy-id yaabed@SERVER_IP
```

Security note: Always test key-based login in a separate terminal before disabling password authentication. Keep an existing session open during SSH configuration changes.

### 6. Firewall — UFW

UFW (Uncomplicated Firewall) provides a simple interface for managing firewall rules.

The personal server allows SSH traffic on port `22`, according to the documented setup.

Inspect firewall rules:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Example of allowing SSH:

```bash
sudo ufw allow 22/tcp
```

Enable the firewall:

```bash
sudo ufw enable
```

Remove a rule by its number:

```bash
sudo ufw status numbered
sudo ufw delete RULE_NUMBER
```

> Always allow the correct SSH port before enabling or changing firewall rules on a remote server. Verify the actual firewall output before claiming that only specific ports are accessible.

### 7. Fail2ban

Fail2ban monitors authentication logs and can temporarily block IP addresses that repeatedly fail authentication.

It helps reduce automated SSH password-guessing attempts.

Reported SSH jail settings:

| Setting | Value | Description |
|---|---:|---|
| maxretry | 5 | Maximum failed attempts |
| findtime | 600 seconds | Failure detection window |
| bantime | 600 seconds | Temporary ban duration |

Check the service:

```bash
sudo systemctl status fail2ban --no-pager
```

Check all active jails:

```bash
sudo fail2ban-client status
```

Check the SSH jail:

```bash
sudo fail2ban-client status sshd
```

### 8. Automatic Security Updates

`unattended-upgrades` helps automatically install configured package updates, including security updates.

Check its service:

```bash
sudo systemctl status unattended-upgrades --no-pager
```

Run a simulation:

```bash
sudo unattended-upgrade --dry-run --debug
```

The actual update origins and package selection depend on the Debian APT configuration.

### 9. System Monitoring

Several command-line tools were installed and tested to monitor server resources.

| Tool | Purpose |
|---|---|
| htop | Process and resource monitoring |
| btop | Interactive system resource dashboard |
| ncdu | Disk usage analysis |

#### htop

![htop monitoring](docs/screenshots/htop.png)

Run:

```bash
htop
```

#### btop

![btop monitoring](docs/screenshots/btop.png)

Run:

```bash
btop
```

#### ncdu

![Disk usage with ncdu](docs/screenshots/ncdu.png)

Run:

```bash
sudo ncdu /
```

These utilities help inspect CPU usage, memory consumption, running processes, and disk usage.

### 10. Networking and Hardware Inspection

The reported Ethernet interface is `enp6s0`.

Useful commands:

```bash
ip -br addr
ip link
ip route
ip route get 1.1.1.1
sudo ethtool enp6s0
```

These commands help inspect:

- Network interfaces.
- IP addresses.
- MAC addresses.
- Default gateway.
- Routing decisions.
- Ethernet speed and duplex mode.

#### Network Configuration

![Network configuration](docs/screenshots/network.png)

### 11. Development Environment

The server is also intended to support development tools.

| Tool | Purpose |
|---|---|
| Git | Version control |
| Node.js | JavaScript runtime |
| npm | JavaScript package manager |
| Python 3 | Python development |
| Python venv | Isolated Python environments |
| GCC | C compiler |
| G++ | C++ compiler |
| MariaDB | Relational database |
| React | Frontend library |
| Vite | Frontend development server |

Check installed tools:

```bash
git --version
node --version
npm --version
python3 --version
gcc --version
g++ --version
mariadb --version
```

> The development tools listed above are intended tools. Their installation status should be verified individually. React and Vite are normally project dependencies rather than system-wide services.

## Repository Structure

```text
Born2beRoot-personal/
├── configs/
│   └── examples/
│       └── README.md
├── docs/
│   ├── installation.md
│   ├── networking.md
│   ├── security.md
│   └── screenshots/
│       ├── btop.png
│       ├── fail2ban.png
│       ├── hardware.png
│       ├── htop.png
│       ├── ncdu.png
│       ├── network.png
│       ├── security-updates.png
│       ├── ssh and firewall.png
│       ├── storage.png
│       └── system-info.png
├── scripts/
│   └── README.md
├── .gitignore
└── README.md
```

## Future Improvements

Possible future improvements:

- Cockpit for browser-based server administration.
- Nginx for hosting web applications.
- Domain name configuration.
- HTTPS with Let's Encrypt.
- DHCP reservation for a stable local IP.
- Automated backups and restore testing.
- Server monitoring and alerting.
- Docker for containerized applications.
- Automated administration scripts.
- Improved logging and security auditing.

## Security Considerations

Never commit:

- Passwords.
- Private SSH keys.
- Authentication tokens.
- Database credentials.
- Sensitive environment files.
- Unredacted logs.
- Private network information that should not be public.

Review all configuration files and screenshots before pushing changes to GitHub.

## Resources

- [Debian Documentation](https://www.debian.org/doc/)
- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [UFW Manual](https://manpages.debian.org/ufw)
- [Fail2ban Documentation](https://www.fail2ban.org/)
- [Unattended Upgrades](https://wiki.debian.org/UnattendedUpgrades)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [ethtool Manual](https://man7.org/linux/man-pages/man8/ethtool.8.html)

## AI Usage

AI assistance was used as a learning and documentation aid to:

- Explain Linux commands and system administration concepts.
- Troubleshoot package installation and system configuration.
- Understand SSH, firewall, and networking.
- Explain system monitoring tools.
- Organize project documentation.

All configuration and feature claims should be validated against the actual server. The project owner is responsible for understanding and verifying the final configuration.
