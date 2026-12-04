# Security Configuration

This document describes the security mechanisms used or documented for the personal Debian home server.

The objective is to reduce unauthorized access, protect administrative privileges, and improve the overall security of the machine.

## 1. User and Root Account Security

The server uses a regular administration account named `yaabed`.

Everyday administration should be performed through this account rather than continuously working as root.

Inspect the account:

```bash
id yaabed
groups yaabed
```

Check whether the account belongs to the sudo group:

```bash
getent group sudo
```

### Why Avoid Using Root Directly?

The root account has unrestricted administrative privileges.

Using a regular account with `sudo` provides several advantages:

- Administrative access is requested explicitly.
- Commands are executed with elevated privileges only when needed.
- Everyday activities run without unrestricted root permissions.
- Sudo can provide an audit trail of administrative commands.

Check current sudo permissions:

```bash
sudo -l
```

Edit sudo permissions safely:

```bash
sudo visudo
```

Never grant administrative access to untrusted users.

## 2. Sudo Configuration

`sudo` stands for Superuser Do.

It allows authorized users to execute commands with elevated privileges.

Example:

```bash
sudo apt update
sudo systemctl restart ssh
sudo ufw status
```

Inspect sudo configuration:

```bash
sudo visudo
```

Inspect sudo group membership:

```bash
getent group sudo
```

The sudoers configuration should be modified carefully. An invalid configuration can prevent users from obtaining administrative privileges.

## 3. Password Security and PAM

PAM (Pluggable Authentication Modules) provides a flexible authentication framework in Linux.

Debian can use PAM modules to check password quality when users create or change passwords.

The `libpam-pwquality` package provides password strength checking.

Install it if required:

```bash
sudo apt install libpam-pwquality
```

Open its configuration:

```bash
sudo nano /etc/security/pwquality.conf
```

Example password policy:

```ini
minlen = 12
minclass = 3
maxrepeat = 3
```

Explanation:

| Setting | Purpose |
|---|---|
| `minlen` | Minimum password length |
| `minclass` | Minimum number of character classes |
| `maxrepeat` | Maximum consecutive repeated characters |

The four common character classes are:

- Lowercase letters.
- Uppercase letters.
- Numbers.
- Special characters.

Check whether PAM loads the password quality module:

```bash
grep -n pwquality /etc/pam.d/common-password
```

> These are example policy settings. They are not proof that the live server enforces them. Verify the package and PAM configuration before documenting password enforcement as an active feature.

Do not experiment with PAM authentication settings on a remote server without maintaining an alternative recovery method.

## 4. SSH Security

OpenSSH provides encrypted remote administration.

The personal server uses SSH port `22`.

Reported security settings:

- Public-key authentication using Ed25519.
- Direct root SSH login disabled.
- Password authentication disabled after successful key-login testing.

Inspect the effective SSH configuration:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
```

Check the SSH service:

```bash
sudo systemctl status ssh --no-pager
```

Validate SSH configuration syntax:

```bash
sudo sshd -t
```

Important SSH settings:

| Setting | Purpose |
|---|---|
| `Port` | Defines the SSH listening port |
| `PermitRootLogin` | Controls direct root login |
| `PasswordAuthentication` | Controls password-based SSH authentication |
| `PubkeyAuthentication` | Controls public-key authentication |

### SSH Key Authentication

Ed25519 is a modern public-key cryptographic algorithm supported by OpenSSH.

Generate a key on the client:

```bash
ssh-keygen -t ed25519
```

Copy the public key to the server:

```bash
ssh-copy-id yaabed@SERVER_IP
```

Connect:

```bash
ssh yaabed@SERVER_IP
```

Never share or publish the private key.

### SSH and Firewall Evidence

![SSH and firewall configuration](screenshots/ssh%20and%20firewall.png)

## 5. Firewall — UFW

UFW (Uncomplicated Firewall) provides an interface for managing firewall rules.

Inspect the current firewall:

```bash
sudo ufw status verbose
```

Display numbered rules:

```bash
sudo ufw status numbered
```

Allow SSH on port 22:

```bash
sudo ufw allow 22/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

The firewall should only expose services that are intentionally required.

If the SSH port changes, update the firewall rules before closing the existing remote session.

## 6. Fail2ban

Fail2ban monitors authentication logs and can block IP addresses that repeatedly fail authentication.

It helps reduce repeated automated login attempts against services such as SSH.

Reported SSH jail settings:

| Setting | Value | Description |
|---|---:|---|
| `maxretry` | 5 | Maximum failed attempts |
| `findtime` | 600 | Detection window in seconds |
| `bantime` | 600 | Ban duration in seconds |

Check the service:

```bash
sudo systemctl status fail2ban --no-pager
```

Check active jails:

```bash
sudo fail2ban-client status
```

Check SSH protection:

```bash
sudo fail2ban-client status sshd
```

![Fail2ban protection](screenshots/fail2ban.png)

## 7. Automatic Security Updates

The `unattended-upgrades` package can automatically install configured package updates.

This helps keep the system updated with security fixes.

Check the service:

```bash
sudo systemctl status unattended-upgrades --no-pager
```

Simulate an update:

```bash
sudo unattended-upgrade --dry-run --debug
```

Inspect the update configuration:

```bash
cat /etc/apt/apt.conf.d/50unattended-upgrades
```

The enabled repositories and update origins determine which packages are automatically installed.

![Security updates](screenshots/security-updates.png)

## 8. Security Best Practices

Follow these practices when maintaining the server:

1. Keep Debian and installed packages updated.
2. Use a regular account for daily administration.
3. Limit sudo access to trusted users.
4. Use strong and unique account passwords.
5. Prefer SSH public-key authentication.
6. Disable direct root SSH login.
7. Keep the firewall enabled.
8. Expose only required network services.
9. Monitor authentication failures.
10. Never publish private keys or credentials.
11. Review configuration changes before restarting services.
12. Maintain backups and test recovery procedures.

## 9. Sensitive Files

Never commit the following files or information:

| File or information | Reason |
|---|---|
| `/etc/shadow` | Contains password hashes |
| SSH private keys | Allow private-key authentication |
| Database passwords | Expose database access |
| API tokens | Can provide unauthorized access |
| `.env` files | May contain application secrets |
| Authentication logs | May expose sensitive information |

## 10. Security Verification Checklist

- [ ] Regular administration account configured.
- [ ] Sudo privileges reviewed.
- [ ] Root account not used for routine administration.
- [ ] Password quality policy verified.
- [ ] SSH public-key login tested.
- [ ] Direct root SSH login disabled.
- [ ] SSH password authentication verified.
- [ ] UFW firewall rules reviewed.
- [ ] Fail2ban SSH jail checked.
- [ ] Automatic security update configuration reviewed.
- [ ] Sensitive information removed from Git files and screenshots.
