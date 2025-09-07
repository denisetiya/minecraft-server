<!-- markdownlint-disable MD033 MD041 -->
<div align="center">

# 🎮 Paper Minecraft Server 1.21.8

[![PaperMC](https://img.shields.io/badge/PaperMC-1.21.8-blue?style=for-the-badge)](https://papermc.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-green?style=for-the-badge)](https://docs.docker.com/compose/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-orange?style=for-the-badge)](https://www.cloudflare.com/products/tunnel/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

### A Complete Docker Compose Setup for Paper Minecraft Server with Cloudflare Tunnel Integration

**Powered by [denisetiya](https://github.com/denisetiya)**

</div>

---

## 📋 Table of Contents

- [📋 Table of Contents](#-table-of-contents)
- [✨ Features](#-features)
- [📋 Prerequisites](#-prerequisites)
- [🚀 Quick Start](#-quick-start)
- [🔄 Alternate Setup Options](#-alternate-setup-options)
- [🛠 Configuration](#-configuration)
- [🌍 Dimension Support](#-dimension-support)
- [☁️ Cloudflare Tunnel](#️-cloudflare-tunnel)
- [📂 Project Structure](#-project-structure)
- [🐳 Docker Services](#-docker-services)
- [🔧 Useful Commands](#-useful-commands)
- [🛡 Security Recommendations](#-security-recommendations)
- [📜 License](#-license)
- [📚 Additional Resources](#-additional-resources)

---

## ✨ Features

- 🎮 **PaperMC 1.21.8** - High-performance Minecraft server with plugin support
- 🐳 **Docker Compose** - Easy deployment and management
- ☁️ **Cloudflare Tunnel** - Secure remote access without port forwarding
- 🌍 **Full Dimension Support** - Overworld, Nether, and The End enabled by default
- ⚙️ **Pre-configured Settings** - Optimized default configuration
- 🔐 **Security Focused** - Best practices for server security
- 📄 **Comprehensive Documentation** - Detailed setup and usage guides

## 📋 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your system
- [Docker Compose](https://docs.docker.com/compose/install/) installed on your system
- Basic understanding of command line operations
- (Optional) Cloudflare account for tunnel setup

## 🚀 Quick Start

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd minecraft-server
   ```

2. **Create required directories**
   ```bash
   mkdir -p data plugins cloudflared
   ```

3. **Start the server**
   ```bash
   docker-compose up -d
   ```

4. **View server logs**
   ```bash
   docker-compose logs -f
   ```

5. **Stop the server**
   ```bash
   docker-compose down
   ```

## 🔄 Alternate Setup Options

### GitHub Codespaces Setup
Run your Minecraft server in the cloud using GitHub Codespaces:

1. **Fork this repository** to your GitHub account
2. **Create a new codespace** from your forked repository
3. **Forward port 25565** to public access in the codespace
4. **Connect to your server** using the codespace URL and port

### Comprehensive Alternate Setups
For detailed instructions on various alternate setup methods including:
- Docker run command setup
- Local development setup
- Cloud hosting options
- Advanced configuration

See [ALTERNATE_SETUPS.md](ALTERNATE_SETUPS.md) for complete documentation.

## 🛠 Configuration

| Component | Description | Default |
|----------|-------------|---------|
| **Port** | Minecraft server port | `25565` |
| **Data Storage** | Server data directory | `./data` |
| **Plugins** | Server plugins directory | `./plugins` |
| **Timezone** | Server timezone | `Asia/Jakarta` |
| **EULA** | Minecraft EULA acceptance | `true` (auto-accepted) |

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `TZ` | Timezone for the server | `Asia/Jakarta` |
| `UID` | User ID for file permissions | `1000` |
| `GID` | Group ID for file permissions | `1000` |
| `EULA` | Auto-accept Minecraft EULA | `true` |
| `VERSION` | Minecraft version | `1.21.8` |

## 🌍 Dimension Support

Your server comes with full support for all Minecraft dimensions enabled by default:

### Overworld
- Primary world with all biomes and structures
- Spawn point for new players

### Nether
- Enabled via `allow-nether=true` in server.properties
- Accessible through Nether portals
- Contains unique blocks and structures

### The End
- Accessible through End Portals in Strongholds
- Home to the Ender Dragon and End Cities

For detailed dimension configuration, see [DIMENSIONS.md](DIMENSIONS.md)

## ☁️ Cloudflare Tunnel

Secure remote access without port forwarding using Cloudflare Tunnel:

### Benefits
- 🔒 **Security** - Server IP never exposed
- 🌐 **No Port Forwarding** - Works behind NAT/firewalls
- 🛡 **DDoS Protection** - Cloudflare's network protection
- 🏷 **Custom Domain** - Professional domain access

### Setup
Follow the detailed instructions in [CLOUDFLARE_TUNNEL_SETUP.md](CLOUDFLARE_TUNNEL_SETUP.md)

## 📂 Project Structure

```
minecraft-server/
├── docker-compose.yml      # Docker Compose configuration
├── .gitignore             # Git ignore rules
├── .github/               # GitHub configurations (if any)
├── README.md              # This documentation
├── LICENSE                # MIT License
├── DIMENSIONS.md          # Dimension configuration guide
├── ALTERNATE_SETUPS.md    # Alternate setup methods
├── CLOUDFLARE_TUNNEL_SETUP.md  # Cloudflare Tunnel setup guide
├── data/                  # Server data (git-ignored except configs)
│   ├── server.properties  # Main server configuration
│   ├── eula.txt           # EULA agreement
│   └── paper.example.yml  # Example Paper configuration
├── plugins/               # Server plugins (git-ignored)
└── cloudflared/           # Cloudflare Tunnel configuration
    ├── config.yml         # Tunnel configuration
    └── *.json             # Credentials file (git-ignored)
```

## 🐳 Docker Services

| Service | Image | Description | Port |
|---------|-------|-------------|------|
| `minecraft` | `marctv/minecraft-papermc-server:1.21.8` | PaperMC Minecraft Server | `25565` |
| `cloudflared` | `cloudflare/cloudflared:latest` | Cloudflare Tunnel (optional) | N/A |

## 🔧 Useful Commands

```bash
# Start services in background
docker-compose up -d

# View live logs
docker-compose logs -f

# View specific service logs
docker-compose logs minecraft

# Stop services
docker-compose down

# Restart specific service
docker-compose restart minecraft

# View running containers
docker-compose ps

# Execute commands in running container
docker-compose exec minecraft <command>

# Update container images
docker-compose pull
```

## 🛡 Security Recommendations

1. **Always keep `online-mode=true`** in server.properties
2. **Use a whitelist** for private servers (`white-list=true`)
3. **Regularly update** the PaperMC server
4. **Backup your world data** regularly
5. **Use strong passwords** for operator accounts
6. **Configure firewall rules** to restrict access
7. **Monitor server logs** for suspicious activity
8. **Limit operator permissions** to trusted players only

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Deni Setiya

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📚 Additional Resources

- [PaperMC Documentation](https://docs.papermc.io)
- [Docker Documentation](https://docs.docker.com)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Minecraft Wiki](https://minecraft.wiki/)

---

<div align="center">

**Powered by [denisetiya](https://github.com/denisetiya)** | 🎮 Happy Gaming!

</div>