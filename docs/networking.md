# Networking

The reported Ethernet interface is `enp6s0`. Confirm the interface name on the server before using commands below.

## Inspect interfaces and addresses

```bash
ip -br addr
ip link
```

## Inspect routing

```bash
ip route
ip route get 1.1.1.1
```

## Inspect Ethernet link properties

```bash
sudo ethtool enp6s0
```

The MAC address identifies a network interface at the link layer. An IPv4 address identifies the interface at the IP layer. A default route identifies where traffic for destinations outside directly connected networks is sent.

Do not publish a public IP address or other network details if you consider them sensitive.
