# Installation and initial setup

This document is a checklist for documenting the personal Debian server. Adapt commands to the actual installation and do not paste secrets into this repository.

## 1. Update package metadata and installed packages

```bash
sudo apt update
sudo apt upgrade
```

## 2. Install administration utilities

Install only the packages needed on the machine. For example:

```bash
sudo apt install openssh-server ufw fail2ban unattended-upgrades ethtool htop btop ncdu
```

## 3. Create or verify the administration account

```bash
id yaabed
sudo -l
```

If creating a new account is required:

```bash
sudo adduser username
sudo usermod -aG sudo username
```

## 4. Verify services

```bash
systemctl is-active ssh
systemctl is-active fail2ban
systemctl is-active unattended-upgrades
```

## 5. Record evidence

Save terminal screenshots in `docs/screenshots/`. Hide credentials, private keys, and other sensitive information before publishing.
