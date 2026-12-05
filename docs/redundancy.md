
# Pi-hole DNS Redundancy

## Overview

This project uses two independent Pi-hole DNS servers to improve DNS availability.

| Parameter | Primary | Secondary |
|---|---|---|
| IP address | 192.168.50.10 | 192.168.50.11 |
| Hostname | pihole-primary | pihole-secondary |
| Role | Primary DNS | Secondary DNS |
| DNS port | 53 | 53 |
| Web interface | Port 80 | Port 80 |

Both servers run independently on separate Linux hosts.

## DNS Client Configuration

Configure DHCP or network clients to use both DNS servers:

```text
Primary DNS:   192.168.50.10
Secondary DNS: 192.168.50.11
```

Important: DNS clients do not universally treat the secondary DNS server as a strict standby.

Some operating systems may send queries to either configured server. Both Pi-hole instances should therefore have consistent filtering and local DNS configuration.

## Configuration Synchronization

Pi-hole instances maintain independent configurations.

The following settings should be synchronized:

- Adlists and blocklists
- Allow lists and deny lists
- Local DNS records
- Groups and client assignments
- Relevant DNS settings

Synchronization must be configured and tested separately.

A synchronization tool must support the installed Pi-hole version.

## Failure Scenarios

### Primary DNS unavailable

Clients should still be able to resolve DNS through the secondary server, depending on their resolver behavior.

### Secondary DNS unavailable

The primary server continues handling DNS requests.

### Both DNS servers unavailable

DNS resolution through these servers will fail. Clients may still have other configured resolvers, depending on network configuration.

## Validation

Test both DNS servers independently:

```bash
nslookup example.com 192.168.50.10
nslookup example.com 192.168.50.11
```

Check a domain expected to be blocked:

```bash
nslookup doubleclick.net 192.168.50.10
nslookup doubleclick.net 192.168.50.11
```

Compare filtering results and local DNS records on both instances.

## Operational Recommendations

- Keep both Pi-hole instances on separate hosts.
- Use static IP addresses.
- Synchronize configuration regularly.
- Back up both instances independently.
- Monitor DNS availability.
- Test failover after configuration changes.
