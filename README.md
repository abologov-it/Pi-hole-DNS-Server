
# Pi-hole DNS Server

A self-hosted DNS filtering infrastructure built with Pi-hole and Docker Compose.

The project provides network-wide ad blocking, DNS filtering, local DNS records, redundancy and centralized DNS management.

Designed for practical deployment on Ubuntu Server.

## Architecture

```text
                   Internet
                      |
                Router / Gateway
                 192.168.50.1
                      |
                Local Network
                      |
             +--------+--------+
             |                 |
        Pi-hole Primary   Pi-hole Secondary
        192.168.50.10     192.168.50.11
             |                 |
             +--------+--------+
                      |
                 DNS Clients
              192.168.50.100-200
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server 24.04 LTS | Host operating system |
| Docker | Container runtime |
| Docker Compose | Container management |
| Pi-hole | DNS filtering and ad blocking |
| Cloudflare DNS | Upstream DNS resolver |
| Linux networking | Network configuration |

## Features

- Network-wide ad and tracker blocking
- DNS filtering using blocklists
- Local DNS records
- Web administration interface
- Query logging and statistics
- Docker-based deployment
- Primary and secondary DNS servers
- Configuration synchronization
- Backup and restore procedures
- Security hardening

## Network Configuration

Example network used throughout this documentation:

| Component | Example IP |
|---|---|
| Network | 192.168.50.0/24 |
| Gateway | 192.168.50.1 |
| Primary Pi-hole | 192.168.50.10 |
| Secondary Pi-hole | 192.168.50.11 |
| DHCP clients | 192.168.50.100-200 |
| Upstream DNS | 1.1.1.1 / 1.0.0.1 |

All IP addresses are examples and must be adjusted for the target environment.

## Project Structure

```text
Pi-hole-DNS-Server/
├── docker/
│   ├── primary/
│   └── secondary/
├── config/
│   ├── dns/
│   └── blocklists/
├── scripts/
│   ├── backup/
│   ├── restore/
│   └── maintenance/
├── docs/
│   ├── installation.md
│   ├── configuration.md
│   ├── redundancy.md
│   ├── security.md
│   ├── backup-restore.md
│   └── troubleshooting.md
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Deployment

The project is designed for deployment on Ubuntu Server 24.04 LTS using Docker Compose.

The deployment guide will cover:

1. Preparing the Ubuntu Server.
2. Installing Docker and Docker Compose.
3. Configuring network interfaces and static IP addresses.
4. Deploying Pi-hole containers.
5. Configuring upstream DNS servers.
6. Connecting network clients.
7. Testing DNS resolution and filtering.

## Redundancy

The architecture supports two independent Pi-hole instances.

Both instances can serve DNS requests. Configuration synchronization will be documented separately.

DNS redundancy depends on client and DHCP configuration. A secondary DNS address does not guarantee strict failover behavior for every operating system.

## Security

- Store credentials in environment variables.
- Never commit `.env` files or passwords.
- Restrict access to the administration interface.
- Avoid exposing DNS services directly to the public Internet.
- Use firewall rules to limit DNS access to trusted networks.
- Back up configuration before updates.
- Keep Docker images and the host operating system updated.

## Project Status

- [x] Repository structure planned
- [x] Network architecture documented
- [ ] Docker Compose configuration
- [ ] Primary Pi-hole deployment
- [ ] Secondary Pi-hole deployment
- [ ] DNS filtering configuration
- [ ] Local DNS records
- [ ] Configuration synchronization
- [ ] Backup and restore scripts
- [ ] Security hardening
- [ ] Deployment testing
- [ ] Documentation and screenshots

## Disclaimer

This project is intended for educational and practical infrastructure deployment.

All network addresses are examples. Adapt the configuration to your own network before deployment.
