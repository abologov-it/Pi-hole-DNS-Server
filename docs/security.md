
# Pi-hole Security Hardening

This document describes security recommendations for deploying Pi-hole in a private network.

## 1. Network Exposure

Pi-hole should serve DNS requests only from trusted networks.

Required ports:

| Port | Protocol | Purpose |
|---|---|---|
| 53 | TCP | DNS queries |
| 53 | UDP | DNS queries |
| 80 | TCP | Web administration |
| 443 | TCP | HTTPS administration, if configured |

Do not expose DNS services directly to the public Internet.

## 2. Firewall Configuration

Example UFW rules for a server in the `192.168.50.0/24` network:

Allow SSH from the trusted network:

```bash
sudo ufw allow from 192.168.50.0/24 to any port 22 proto tcp
```

Allow DNS:

```bash
sudo ufw allow from 192.168.50.0/24 to any port 53
```

Allow Web Administration:

```bash
sudo ufw allow from 192.168.50.0/24 to any port 80 proto tcp
```

Enable the firewall only after confirming SSH access is allowed.

```bash
sudo ufw enable
sudo ufw status verbose
```

Adapt the rules to your actual network and remote administration requirements.

## 3. Administrator Password

Use a strong, unique administrator password.

Store credentials in a local `.env` file.

Never commit:

- `.env`
- Passwords
- API tokens
- Private keys
- Configuration backups containing secrets

## 4. Docker Security

Recommended practices:

- Use trusted official container images.
- Avoid privileged containers unless absolutely necessary.
- Mount only required host directories.
- Keep Docker Engine updated.
- Restrict access to the Docker socket.
- Review container capabilities.
- Use fixed image versions for production deployments.

## 5. Web Interface Protection

- Restrict access to the administration interface.
- Do not publish the interface directly to the Internet.
- Use HTTPS through a properly configured reverse proxy when remote access is required.
- Use VPN for remote administration.
- Change the default administrator password.

## 6. DNS Security

- Do not configure an open DNS resolver.
- Allow queries only from trusted local networks.
- Avoid exposing port 53 through public router port forwarding.
- Review query logs for unexpected clients.
- Keep upstream DNS settings documented.

## 7. Updates and Maintenance

Update the host operating system:

```bash
sudo apt update
sudo apt upgrade
```

Update the Pi-hole container after reviewing the release notes:

```bash
docker compose pull
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

## 8. Backup Recommendations

- Back up Pi-hole configuration regularly.
- Store backups outside the container.
- Restrict backup file permissions.
- Keep a copy on separate storage.
- Test restoration periodically.

## 9. Security Validation Checklist

- [ ] Strong administrator password configured
- [ ] `.env` excluded from Git
- [ ] DNS access restricted to trusted networks
- [ ] Administration interface restricted
- [ ] No public DNS exposure
- [ ] Docker images and host updated
- [ ] Backups configured
- [ ] Restore procedure tested
- [ ] Secondary DNS server secured independently
