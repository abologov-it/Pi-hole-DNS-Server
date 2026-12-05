
# Pi-hole Configuration Guide

This guide describes the main Pi-hole configuration options after deployment.

## 1. Web Administration

Open the Pi-hole administration interface:

```text
http://192.168.50.10/admin
```

Use the administrator password configured during deployment.

## 2. Upstream DNS Servers

Navigate to:

Settings → DNS

Select the upstream DNS providers.

Example:

- Cloudflare IPv4: `1.1.1.1`
- Cloudflare IPv4: `1.0.0.1`

Upstream DNS servers are responsible for resolving requests that are not answered locally or blocked by Pi-hole.

## 3. DNS Blocklists

Navigate to:

Lists

Add trusted blocklist sources.

Examples:

- StevenBlack Hosts: https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
- OISD: https://oisd.nl/

After adding or changing lists, update Gravity to apply the changes.

Command-line update:

```bash
docker exec pihole pihole -g
```

Review the source lists before enabling them. Different lists may overlap or block legitimate services.

## 4. Local DNS Records

Navigate to:

Local DNS → DNS Records

Example records:

| Domain | IP address |
|---|---|
| router.lab.example.test | 192.168.50.1 |
| pihole.lab.example.test | 192.168.50.10 |
| pihole-backup.lab.example.test | 192.168.50.11 |

These are example records for a private lab network.

## 5. Query Logging

Navigate to:

Query Log

Use the query log to investigate:

- Which clients generate DNS requests
- Which domains are requested
- Which requests are blocked
- Whether DNS resolution succeeds

Query logging may contain information about users' browsing activity. Restrict access and retention appropriately.

## 6. DHCP Integration

Pi-hole can provide DHCP services if required.

Before enabling Pi-hole DHCP:

1. Check the current DHCP server on the router.
2. Avoid running two independent DHCP servers on the same network.
3. Define the DHCP address range.
4. Configure the default gateway.
5. Configure Pi-hole as the DNS server.
6. Test address assignment with a client.

Disable the router's DHCP service only when Pi-hole is ready to take over.

## 7. DNS Testing

Test a normal domain:

```bash
nslookup example.com 192.168.50.10
```

Test a local DNS record:

```bash
nslookup pihole.lab.example.test 192.168.50.10
```

Test a domain expected to be blocked:

```bash
nslookup doubleclick.net 192.168.50.10
```

A blocked domain may return `0.0.0.0`, `::`, or another configured blocking response.

## 8. Configuration Recommendations

- Use trusted blocklist sources.
- Review false positives.
- Keep local DNS records documented.
- Avoid enabling DHCP until the existing DHCP configuration is understood.
- Apply equivalent settings to the secondary Pi-hole.
- Back up configuration before major changes.
