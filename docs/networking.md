# Networking

This document describes network inspection and troubleshooting on the personal Debian home server.

The reported Ethernet interface is `enp6s0`. Always verify the actual interface name before running interface-specific commands.

## 1. Inspect Network Interfaces

Display network interfaces and their IP addresses:

```bash
ip -br addr
```

Display detailed interface information:

```bash
ip link
```

Display all network interfaces:

```bash
ip addr
```

### Network Interface Screenshot

![Network configuration](screenshots/network.png)

## 2. Understand Network Addresses

Linux networking uses different types of addresses.

| Address | Description |
|---|---|
| IPv4 | Identifies a device on an IP network |
| IPv6 | Provides another IP addressing system |
| MAC | Identifies a network interface at the link layer |
| Gateway | Routes traffic to external networks |

Inspect the MAC address:

```bash
ip link show enp6s0
```

Inspect assigned IP addresses:

```bash
ip addr show enp6s0
```

## 3. Inspect Routing

Display the routing table:

```bash
ip route
```

Display the route selected for an external destination:

```bash
ip route get 1.1.1.1
```

The default gateway is generally used when the destination is outside the directly connected networks.

## 4. Inspect Ethernet Properties

The `ethtool` utility provides information about Ethernet interfaces.

Run:

```bash
sudo ethtool enp6s0
```

It can display:

- Link detected status.
- Supported link modes.
- Current speed.
- Duplex mode.
- Auto-negotiation status.

The reported Ethernet connection is 100 Mbps. Verify the actual negotiated speed using `ethtool`.

## 5. Check Network Connectivity

Test connectivity to an external IP:

```bash
ping -c 4 1.1.1.1
```

Test DNS resolution:

```bash
ping -c 4 debian.org
```

Inspect DNS configuration:

```bash
cat /etc/resolv.conf
```

Inspect the system's hostname:

```bash
hostnamectl
```

## 6. Find the Default Gateway

Use:

```bash
ip route | grep default
```

The output usually includes the gateway address and the interface used to reach it.

## 7. Static IP and DHCP

A server can obtain its local IP address dynamically through DHCP or use a manually configured static address.

A DHCP reservation on the router is often a convenient way to maintain a stable local IP address without manually configuring the server's network interface.

Before changing network settings remotely, make sure you have an alternative way to access the machine.

## 8. Useful Networking Commands

| Command | Purpose |
|---|---|
| `ip -br addr` | Display interfaces and addresses |
| `ip link` | Display interface states |
| `ip route` | Display routing table |
| `ip route get 1.1.1.1` | Inspect route selection |
| `ping` | Test network connectivity |
| `ethtool` | Inspect Ethernet properties |
| `ss -tlnp` | Display listening TCP sockets |
| `hostnamectl` | Display hostname and OS information |

## Security Considerations

Do not publish sensitive network information if it should remain private.

Review screenshots and terminal output before uploading them to GitHub.

In particular, consider whether to hide:

- Public IP addresses.
- Private network details.
- MAC addresses.
- Hostnames containing personal information.
- Router credentials.
