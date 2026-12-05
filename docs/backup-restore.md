
# Pi-hole Backup and Restore

This document describes backup and recovery procedures for Pi-hole running in Docker.

## 1. Backup Strategy

Pi-hole configuration should be backed up regularly.

Important data includes:

- DNS settings
- Local DNS records
- Blocklists and allowlists
- Group assignments
- DHCP configuration, if enabled
- Custom configuration files

Back up Primary and Secondary instances independently.

## 2. Create a Backup

Create a backup directory:

```bash
mkdir -p ~/pihole-backups
```

Create a timestamped archive of the Primary Pi-hole configuration:

```bash
sudo tar -czf ~/pihole-backups/pihole-primary-$(date +%F-%H%M).tar.gz \
  -C /opt/Pi-hole-DNS-Server/docker/primary etc-pihole
```

For the Secondary server, use:

```bash
sudo tar -czf ~/pihole-backups/pihole-secondary-$(date +%F-%H%M).tar.gz \
  -C /opt/Pi-hole-DNS-Server/docker/secondary etc-pihole
```

Adjust the project path if it is installed elsewhere.

## 3. Verify Backup

List the created archives:

```bash
ls -lh ~/pihole-backups/
```

Inspect archive contents:

```bash
tar -tzf ~/pihole-backups/pihole-primary-YYYY-MM-DD-HHMM.tar.gz
```

Replace the example filename with the actual archive name.

## 4. Restore Configuration

Stop the Pi-hole container:

```bash
docker compose down
```

Move the existing configuration directory to a temporary location:

```bash
sudo mv docker/primary/etc-pihole docker/primary/etc-pihole.old
```

Restore the backup:

```bash
sudo mkdir -p docker/primary
sudo tar -xzf ~/pihole-backups/pihole-primary-YYYY-MM-DD-HHMM.tar.gz \
  -C docker/primary
```

Start Pi-hole:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Review logs:

```bash
docker compose logs --tail=100 pihole
```

## 5. Recovery Validation

After restoration:

- Open the Pi-hole administration interface.
- Verify DNS upstream settings.
- Check local DNS records.
- Verify blocklists and filtering.
- Test DNS resolution.
- Confirm clients can access DNS.

Example:

```bash
nslookup example.com 192.168.50.10
```

## 6. Backup Best Practices

- Schedule regular backups.
- Keep backups on separate storage.
- Encrypt backups containing sensitive information.
- Retain multiple backup versions.
- Test restoration periodically.
- Never commit production backups to GitHub.

## 7. Important Notes

The backup procedure above archives the persistent `/etc/pihole` directory.

It does not automatically back up every possible host-level setting, Docker configuration, firewall rule, or external dependency.

For critical deployments, document and back up those components separately.
