
# Pi-hole Installation Guide

This guide describes how to deploy Pi-hole using Docker Compose on Ubuntu Server 24.04 LTS.

## 1. Requirements

- Ubuntu Server 24.04 LTS
- Docker Engine
- Docker Compose plugin
- Static IP address
- Internet connectivity
- Administrative privileges

Example network:

| Component | Address |
|---|---|
| Gateway | 192.168.50.1 |
| Primary Pi-hole | 192.168.50.10 |
| Secondary Pi-hole | 192.168.50.11 |

## 2. Install Docker

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Docker:

```bash
sudo apt install docker.io docker-compose-v2 -y
```

Enable Docker:

```bash
sudo systemctl enable --now docker
```

Verify installation:

```bash
docker --version
docker compose version
```

## 3. Prepare the Project

Clone the repository:

```bash
git clone https://github.com/USERNAME/Pi-hole-DNS-Server.git
cd Pi-hole-DNS-Server
```

Replace USERNAME with your GitHub username.

## 4. Configure Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

Edit it:

```bash
nano .env
```

Set a strong administrator password and verify the timezone and upstream DNS servers.

Never commit the `.env` file to GitHub.

## 5. Deploy Primary Pi-hole

The primary server uses:

```text
192.168.50.10
```

From the project root:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f pihole
```

## 6. Access the Web Interface

Open the following address from a device that can reach the server:

```text
http://192.168.50.10/admin
```

Log in using the password configured in `.env`.

## 7. Configure DNS Clients

Configure the router DHCP settings or individual clients to use:

```text
Primary DNS: 192.168.50.10
Secondary DNS: 192.168.50.11
```

Deploy and validate the secondary server separately using its own host and configuration.

## 8. Verify DNS Resolution

Test DNS resolution:

```bash
nslookup example.com 192.168.50.10
```

Check Pi-hole logs:

```bash
docker compose logs --tail=100 pihole
```

## 9. Important Notes

- Ensure port 53 TCP and UDP are available on the host.
- Ensure port 80 is available for the web interface.
- Check whether systemd-resolved or another DNS service is occupying port 53.
- Configure the firewall to allow DNS only from trusted networks.
- Do not expose the Pi-hole administration interface to the public Internet.
- Use separate host machines for Primary and Secondary deployments.

## 10. Troubleshooting

Check container status:

```bash
docker compose ps
```

Check container logs:

```bash
docker compose logs pihole
```

Restart the service:

```bash
docker compose restart pihole
```

Stop the service:

```bash
docker compose down
```
