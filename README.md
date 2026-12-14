# FOG Docker

**⚠️ BETA SOFTWARE - This project is in active development and may have bugs or incomplete features.**

A Docker containerization of the FOG Project - an open-source computer cloning and imaging solution. This project provides a complete FOG server running in Docker containers with automatic configuration and setup.

## Quick Start

### Production Setup (Recommended)

1. **Create a directory and download the required files:**
   ```bash
   mkdir fog-docker && cd fog-docker
   curl -O https://raw.githubusercontent.com/88fingerslukee/fog-docker/main/docker-compose.yml
   curl -O https://raw.githubusercontent.com/88fingerslukee/fog-docker/main/.env.example
   cp .env.example .env
   ```

2. **Edit .env with your settings:**
   ```bash
   # Required settings
   FOG_WEB_HOST=192.168.1.100
   FOG_DB_ROOT_PASSWORD=your-secure-password
   ```

3. **Start FOG:**
   ```bash
   docker compose up -d
   ```

4. **Access FOG:**
   - Web Interface: `https://your-server-ip/fog/management/` (accept the self-signed certificate warning on first visit)
   - Default login: `fog` / `password` (change immediately!)

### Development Setup

For development, testing, or custom FOG versions:

```bash
git clone https://github.com/88fingerslukee/fog-docker.git
cd fog-docker
cp .env.example .env
# Edit .env to set your variables
docker compose -f docker-compose-dev.yml up -d --build
```

## Configuration

### Required Settings

Edit your `.env` file and set these **required** variables:

```bash
# Your server's IP address or FQDN that clients will use to access FOG
FOG_WEB_HOST=192.168.1.100

# Secure password for the MySQL root user
FOG_DB_ROOT_PASSWORD=your-secure-password
```

### Common Optional Settings

```bash
# Network configuration (defaults to FOG_WEB_HOST if not set)
FOG_STORAGE_HOST=192.168.1.100
FOG_TFTP_HOST=192.168.1.100
FOG_WOL_HOST=192.168.1.100

# TLS mode (default: HTTPS UI + HTTP netboot — see docs/tls-modes.md)
FOG_TLS_MODE=standard

# FTP passive mode (default: 21100-21110)
FOG_FTP_PASV_MIN_PORT=21100
FOG_FTP_PASV_MAX_PORT=21110

# FOG 1.6 capture finalize — SSH/SFTP move from /images/dev/ (default for Docker)
FOG_STORAGE_NODE_SSH_HOST=127.0.0.1
```

## Ports

FOG Docker exposes the following ports:

- **80/443**: Web interface (HTTP/HTTPS)
- **69/UDP**: TFTP server
- **21**: FTP server
- **21100-21110**: FTP passive mode port range (configurable)
- **2049**: NFS server
- **111**: NFS RPC portmapper
- **32765**: NFS RPC statd (kernel NFS only)
- **32767**: NFS RPC mountd

## Userland NFS (optional)

Kernel NFS is the default and needs privileged mode. To use the userland NFSv3 server instead:

```bash
FOG_NFS_MODE=unfs3
FOG_PRIVILEGED=false
```

Ports 111, 2049, and 32767 are still required. Port 32765 is used only by kernel NFS.

## Available Image Tags

Published images use **generic tags only** (see [GitHub Releases](https://github.com/88fingerslukee/fog-docker/releases) for the current version names):

| Tag | Meaning |
|-----|---------|
| `ghcr.io/88fingerslukee/fog-docker:latest` | Newest **final** upstream FOG release (default in `docker-compose.yml`) |
| `ghcr.io/88fingerslukee/fog-docker:fog-<release>` | Pin to a specific published build, e.g. `fog-1.5.10.2518` |
| `ghcr.io/88fingerslukee/fog-docker:rc` | Newest **release candidate** (GitHub pre-release; **not** `:latest`) |

To build an arbitrary FOG git ref (branch, RC tag, SHA), use **`docker-compose-dev.yml`** and set `FOG_VERSION` in `.env` — that path builds from source and does not use these registry tags.

Pushes to this repo’s **`main`** branch rebuild `:latest` (final FOG) and `:rc` (newest upstream RC) automatically.

## Documentation

**👉 [View Complete Documentation](https://88fingerslukee.github.io/fog-docker/)**

Our comprehensive documentation covers:

### Quick Reference
- **[Installation Guide](https://88fingerslukee.github.io/fog-docker/installation)** - Detailed installation instructions
- **[Windows (WSL2)](https://88fingerslukee.github.io/fog-docker/wsl)** - Run fog-docker on WSL for lab and UI testing
- **[Configuration Guide](https://88fingerslukee.github.io/fog-docker/configuration)** - Complete configuration options
- **[Environment Variables](https://88fingerslukee.github.io/fog-docker/environment-variables)** - All 50+ variables explained

### Advanced Topics
- **[TLS Modes](https://88fingerslukee.github.io/fog-docker/tls-modes)** - `FOG_TLS_MODE` (web UI vs PXE presets)
- **[SSL/HTTPS Setup](https://88fingerslukee.github.io/fog-docker/ssl-https)** - SSL certificate configuration
- **[Secure Boot](https://88fingerslukee.github.io/fog-docker/secure-boot)** - UEFI Secure Boot enrollment (FOG 1.6 PXE flow)
- **[Reverse Proxy Setup](https://88fingerslukee.github.io/fog-docker/reverse-proxy)** - Deploy behind Traefik, Nginx, Apache, or Caddy
- **[Network Boot Setup](https://88fingerslukee.github.io/fog-docker/network-boot)** - PXE and HTTPBoot configuration
- **[DHCP Integration](https://88fingerslukee.github.io/fog-docker/dhcp-integration)** - Integrate with existing DHCP servers
- **[Internal DHCP in Docker](https://88fingerslukee.github.io/fog-docker/internal-dhcp-docker)** - Built-in DHCP with Docker (standalone PXE)

### Migration & Integration
- **[Migration from Bare Metal](https://88fingerslukee.github.io/fog-docker/migration-bare-metal)** - Migrate existing FOG installations
- **[External Database](https://88fingerslukee.github.io/fog-docker/external-database)** - Use external MySQL/MariaDB
- **[Troubleshooting Guide](https://88fingerslukee.github.io/fog-docker/troubleshooting)** - Common issues and solutions

## Common Use Cases

### Single Server Setup (default — `standard`)
```bash
FOG_WEB_HOST=192.168.1.100
FOG_DB_ROOT_PASSWORD=your-secure-password
FOG_TLS_MODE=standard
# Browse https://192.168.1.100/fog/management/ — PXE uses http://…/boot.php
```

### HTTP Only (lab/testing)
```bash
FOG_WEB_HOST=192.168.1.100
FOG_DB_ROOT_PASSWORD=your-secure-password
FOG_TLS_MODE=http-only
# Browse http://192.168.1.100/fog/management/
```

### Reverse Proxy with HTTPS (Traefik, Nginx, Caddy — access via proxy only)
```bash
FOG_WEB_HOST=fog.example.com
FOG_DB_ROOT_PASSWORD=your-secure-password
FOG_TLS_MODE=reverse-proxy
FOG_STORAGE_NODE_SSH_HOST=127.0.0.1
```

### Mounted certificate (Let's Encrypt on Apache)
```bash
FOG_WEB_HOST=fog.example.com
FOG_DB_ROOT_PASSWORD=your-secure-password
FOG_TLS_MODE=mounted-certs
FOG_APACHE_SSL_CERT_FILE=fullchain.pem
FOG_APACHE_SSL_KEY_FILE=privkey.pem
```

## Troubleshooting

### Quick Fixes

**Container won't start:**
```bash
docker compose logs fog-server
```

**Can't access web interface:**
- Check `FOG_WEB_HOST` is correct
- Verify port 80/443 is accessible
- Check firewall rules

**PXE boot not working:**
- Verify `FOG_TFTP_HOST` is reachable
- Check DHCP option 66 (next-server) points to your server
- Ensure port 69/UDP is open

**FTP image upload fails:**
- Check FTP passive port range (21100-21110) is open
- Verify `FOG_WEB_HOST` resolves correctly from clients

**Default admin login (fog/password) loops back to empty form:**
This usually means the URL in your browser does not match your `FOG_TLS_MODE`. See [TLS Modes](https://88fingerslukee.github.io/fog-docker/tls-modes) and the [Troubleshooting Guide](https://88fingerslukee.github.io/fog-docker/troubleshooting#login-loops-back-to-empty-form-no-error).

**Default admin login (fog/password) doesn't work:**
If the default credentials `fog` / `password` don't work, verify the admin user was created:

```bash
# Check if admin user exists in database
docker exec fog-server mysql -h fog-db -u fogmaster -pfogmaster123 -e "SELECT uName FROM fog.users WHERE uName='fog';"

# If the user doesn't exist, you may need to complete installation through the web interface
# Visit: http://your-server-ip/fog/management/index.php?node=schema
# Click "Install/Update Now" to ensure the admin user is created
```

**Note:** Future versions will automatically verify and report admin user creation status in the logs.

For detailed troubleshooting, see the [Troubleshooting Guide](https://88fingerslukee.github.io/fog-docker/troubleshooting).

## Contributing

This project is in active development. Contributions, bug reports, and feature requests are welcome!

## Support

If you find this project useful, consider supporting development:

[![PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/88fingerslukee)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

FOG Project software included in the container image is licensed separately under the GPL; see [FOG Project](https://github.com/FOGProject/fogproject).

## Acknowledgments

- [FOG Project](https://github.com/FOGProject/fogproject) - The original FOG imaging solution
- [@Cpasjuste](https://github.com/Cpasjuste) for the userland NFS approach in [docker-fog](https://github.com/Cpasjuste/docker-fog)
- [@MonolithicRamone](https://github.com/MonolithicRamone) for testing and issue reporting
- [@LuukBlankenstijn](https://github.com/LuukBlankenstijn) for UDP Casting testing and fix
- [@IMazarithI](https://github.com/IMazarithI) for extensive ongoing testing — FOG 1.6 on Docker, internal DHCP, storage node and iPXE behavior, FOG Agent/certificates, and WSL2 lab setups
- [@derricklee88](https://github.com/derricklee88) for tftpboot testing
- [@craiggc-hub](https://github.com/craiggc-hub) for boot file and login testing
- [@Toratoru](https://github.com/Toratoru) for login testing
- [@BennettPaul](https://github.com/BennettPaul) for Compose database configuration testing
- Docker community for containerization best practices
