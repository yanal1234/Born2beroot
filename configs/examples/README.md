# Configuration Examples

This directory contains sanitized examples of server configuration files.

The purpose is to document important configuration settings without exposing sensitive information from the live server.

## Guidelines

Before adding a configuration file:

1. Copy only the configuration sections relevant to the project.
2. Remove passwords, private SSH keys, tokens, and credentials.
3. Remove unnecessary personal and machine-specific information.
4. Clearly identify example configurations.
5. Never assume an example file represents the active server configuration.

## Suggested Configuration Examples

Possible examples that can be documented here:

| Configuration | Purpose |
|---|---|
| SSH | Remote access and authentication settings |
| UFW | Firewall rules |
| Fail2ban | SSH protection and jail settings |
| PAM | Password quality policies |
| Sudoers | Administrative privilege rules |
| Unattended Upgrades | Automatic security updates |

## Security Warning

Never publish the following:

- `/etc/shadow`
- Private SSH keys
- Password hashes
- Database credentials
- Authentication tokens
- Unredacted `/etc/sudoers` files
- Sensitive network information

Prefer documenting individual settings rather than copying entire system configuration files.

See [Security Configuration](../../docs/security.md) for additional details.
