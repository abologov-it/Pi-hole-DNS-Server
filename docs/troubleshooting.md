
# Pi-hole Troubleshooting Guide

This document provides common diagnostic commands and troubleshooting procedures for Pi-hole running in Docker.

## 1. Check Docker Container Status

```bash
docker compose ps
```

Check whether the Pi-hole container is running.

## 2. View Container Logs

Show recent logs:

```bash
docker compose logs --tail=100 pihole
```

Follow logs in real time:

```bash
docker compose logs -f pihole
```

## 3. Check DNS Port Availability

Check whether port 53 is occupied:

```bash
sudo ss -tulpn | grep ':53'
```

Check web administration port:

```bash
sudo ss -tulpn | grep ':80'
```

If another service is using these ports, identify it before changing the configuration.

## 4. Test DNS Resolution

Query the Primary Pi-hole:

```bash
nslookup example.com 192.168.50.10
```

Query the Secondary Pi-hole:

```bash
nslookup example.com 192.168.50.11
```

Test with dig:

```bash
dig @192.168.50.10 example.com
```

## 5. Check Domain Blocking

Test a domain expected to be blocked:

```bash
nslookup doubleclick.net 192.168.50.10
```

A blocking response depends on the configured Pi-hole blocking mode.

Check the Query Log in the administration interface to confirm whether the request was blocked.

## 6. Check Pi-hole DNS Service

Execute a DNS query from inside the container:

```bash
docker exec pihole pihole status
```

Check the Pi-hole version:

```bash
docker exec pihole pihole -v
```

## 7. Update Gravity

Refresh blocklists:

```bash
docker exec pihole pihole -g
```

Review the command output for errors.

## 8. Restart Pi-hole

Restart the container:

```bash
docker compose restart pihole
```

Check its status again:

```bash
docker compose ps
```

## 9. Common Problems

### DNS queries time out

Possible causes:

- Container is stopped.
- Port 53 is unavailable.
- Firewall blocks DNS traffic.
- Incorrect client DNS configuration.
- Incorrect Docker network configuration.

### Web interface is unavailable

Possible causes:

- Container is not running.
- Port 80 is already occupied.
- Firewall blocks access.
- Incorrect host IP address.

### Domains are not blocked

Possible causes:

- Gravity has not been updated.
- Domain is not present in active blocklists.
- Client is using another DNS resolver.
- Browser or operating system uses DNS-over-HTTPS.
- Domain is allowed by a whitelist or group assignment.

### Secondary DNS behaves differently

Possible causes:

- Blocklists are not synchronized.
- Local DNS records differ.
- Client is sending queries to both servers.
- One instance has outdated configuration.

## 10. Diagnostic Checklist

- [ ] Container is running
- [ ] DNS port 53 is available
- [ ] Web interface is accessible
- [ ] DNS queries resolve successfully
- [ ] Blocklists are updated
- [ ] Local DNS records work
- [ ] Firewall allows trusted clients
- [ ] Primary and Secondary configurations are consistent
