# Installation and Initial Setup

This document describes the installation and initial configuration process for the personal Debian home server.

The instructions are intended as a practical administration checklist. Commands should be adapted to the actual machine.

## 1. Operating System

Install Debian GNU/Linux 13 (Trixie) and complete the initial system configuration.

Verify the installed operating system:

```bash
cat /etc/os-release
hostnamectl
uname -r
```

![System information](screenshots/system-info.png)

## 2. Update the System

Refresh APT package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Remove unnecessary dependencies:

```bash
sudo apt autoremove
```

## 3. Install Administration Utilities

Install the required administration and monitoring tools:

```bash
sudo apt install openssh-server ufw fail2ban unattended-upgrades ethtool htop btop ncdu
```

Additional useful utilities can be installed when needed.

## 4. Create the Administration Account

Create a regular user:

```bash
sudo adduser yaabed
```

Add the user to the sudo group:

```bash
sudo usermod -aG sudo yaabed
```

Verify the account:

```bash
id yaabed
groups yaabed
```

## 5. Configure Sudo Access

Sudo allows authorized users to execute administrative commands without continuously using the root account.

Check the current user's permissions:

```bash
sudo -l
```

Inspect the sudo group:

```bash
getent group sudo
```

Use `visudo` when modifying sudo permissions:

```bash
sudo visudo
```

Avoid granting unrestricted administrative permissions to unnecessary accounts.

## 6. Password Security

Install password quality checking if it is part of the server's security policy:

```bash
sudo apt install libpam-pwquality
```

Inspect the configuration:

```bash
sudo nano /etc/security/pwquality.conf
```

Example settings:

```ini
minlen = 12
minclass = 3
maxrepeat = 3
```

Verify whether the PAM password configuration actually loads the quality module:

```bash
grep -n pwquality /etc/pam.d/common-password
```

Do not assume these policies are active until the configuration has been verified.

## 7. Configure SSH

Check that OpenSSH Server is installed:

```bash
sudo systemctl enable --now ssh
```

Inspect the service:

```bash
sudo systemctl status ssh --no-pager
```

Generate an Ed25519 key on the client:

```bash
ssh-keygen -t ed25519
```

Install the public key on the server:

```bash
ssh-copy-id yaabed@SERVER_IP
```

Test remote login before disabling password authentication.

See [Security Configuration](security.md) for SSH security details.

![SSH and firewall configuration](screenshots/ssh%20and%20firewall.png)

## 8. Configure the Firewall

Allow the SSH port before enabling UFW:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Inspect the rules:

```bash
sudo ufw status verbose
```

Make sure the allowed port matches the actual SSH configuration.

## 9. Enable Fail2ban

Enable the service:

```bash
sudo systemctl enable --now fail2ban
```

Check its status:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

![Fail2ban status](screenshots/fail2ban.png)

## 10. Automatic Security Updates

Enable the unattended-upgrades service:

```bash
sudo systemctl enable --now unattended-upgrades
```

Check its status:

```bash
systemctl status unattended-upgrades --no-pager
```

Test the update process without installing packages:

```bash
sudo unattended-upgrade --dry-run --debug
```

![Automatic security updates](screenshots/security-updates.png)

## 11. Verify Hardware and Storage

Inspect hardware information:

```bash
lscpu
free -h
lsblk
df -h
```

![Hardware information](screenshots/hardware.png)

![Storage information](screenshots/storage.png)

## 12. Verify Installed Monitoring Tools

Run:

```bash
htop
btop
sudo ncdu /
```

These tools help monitor system resources and identify large directories.

## 13. Record Evidence

Store relevant screenshots in:

```text
docs/screenshots/
```

Suggested screenshots:

- System information.
- Hardware specifications.
- Storage usage.
- Network interfaces.
- SSH and firewall configuration.
- Fail2ban status.
- Automatic security updates.
- htop.
- btop.
- ncdu.

Before publishing screenshots, hide passwords, private keys, tokens, and other sensitive information.

## Final Checklist

- [ ] Debian installation verified.
- [ ] System packages updated.
- [ ] Administration account created.
- [ ] Sudo permissions checked.
- [ ] Password quality policy verified.
- [ ] SSH access tested.
- [ ] SSH public-key authentication tested.
- [ ] Firewall rules verified.
- [ ] Fail2ban service checked.
- [ ] Automatic security updates checked.
- [ ] Monitoring tools tested.
- [ ] Screenshots reviewed and saved.
