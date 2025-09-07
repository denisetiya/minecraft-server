# 🎮 Paper Minecraft Server 1.21.8 with Docker

[![PaperMC](https://img.shields.io/badge/PaperMC-1.21.8-blue)](https://papermc.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-green)](https://docs.docker.com/compose/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-orange)](https://www.cloudflare.com/products/tunnel/)

A complete Docker Compose setup for running a Paper Minecraft server version 1.21.8 with optional Cloudflare Tunnel integration for secure remote access.

**Powered by [denisetiya](https://github.com/denisetiya)**

## 📋 Prerequisites

- Docker installed on your system
- Docker Compose installed on your system
- Basic understanding of command line operations

## 🚀 Quick Start

1. Create the necessary directories:
   ```bash
   mkdir data plugins cloudflared
   ```

2. Start the server:
   ```bash
   docker-compose up -d
   ```

3. View server logs:
   ```bash
   docker-compose logs -f
   ```

4. Stop the server:
   ```bash
   docker-compose down
   ```

## 🛠 Configuration

- **Port**: The server runs on port `25565` by default
- **Data Storage**: All server data is stored in the `data` directory
- **Plugins**: Place plugins in the `plugins` directory
- **EULA**: The server automatically accepts the Minecraft EULA

## ⚙️ Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `TZ` | Timezone for the server | Asia/Jakarta |
| `UID` | User ID for file permissions | 1000 |
| `GID` | Group ID for file permissions | 1000 |
| `EULA` | Automatically accepts the Minecraft EULA | true |
| `VERSION` | Minecraft version | 1.21.8 |

## 🌐 First-Time Setup

When starting the server for the first time, it will automatically download the PaperMC 1.21.8 server files and generate the necessary configuration files in the `data` directory.

### Configuration Files

After the first run, you can modify these files in the `data` directory:
- `server.properties` - Main server configuration
- `eula.txt` - EULA agreement (already accepted)
- `bukkit.yml` - Bukkit-specific configuration (generated after first start)
- `spigot.yml` - Spigot-specific configuration (generated after first start)
- `paper.yml` - Paper-specific configuration (generated after first start)

## 🎮 Connecting to the Server

After the server has started successfully, players can connect using:
- **Local**: `localhost:25565`
- **Network**: Your server's IP address with port 25565
- **Cloudflare Tunnel**: Your custom domain (if configured)

## 🌍 Dimension Configuration (Nether & The End)

By default, the server is configured to allow access to all dimensions:

### Nether
- Enabled by default in `server.properties` with `allow-nether=true`
- Players can build nether portals to access the Nether

### The End
- Accessible by finding or creating an End Portal
- Structure generation is enabled by default

### Customizing Dimensions
After the first server start, you can fine-tune dimension settings in Paper-specific configuration files:
1. `paper.yml` - Contains performance settings for dimensions
2. `bukkit.yml` - Contains world generation settings
3. `spigot.yml` - Contains additional world settings

For detailed information about dimensions, see [DIMENSIONS.md](DIMENSIONS.md)

## ☁️ Cloudflare Tunnel Setup (Optional)

To use Cloudflare Tunnel for secure remote access without port forwarding:

### 1. Prerequisites
- Cloudflare account with a domain
- Cloudflare Zero Trust subscription

### 2. Setup Process
1. Follow the detailed instructions in [CLOUDFLARE_TUNNEL_SETUP.md](CLOUDFLARE_TUNNEL_SETUP.md)
2. Configure the tunnel in the Cloudflare dashboard
3. Update the [cloudflared/config.yml](cloudflared/config.yml) file with your tunnel information
4. Place your credentials JSON file in the [cloudflared/](cloudflared/) directory

### 3. Benefits
- **No Port Forwarding**: Works behind NAT and firewalls
- **Security**: Server IP is hidden from players
- **DDoS Protection**: Protected by Cloudflare's network
- **Custom Domain**: Professional appearance with your own domain

## 📁 Directory Structure

```
minecraft-server/
├── docker-compose.yml     # Docker Compose configuration
├── README.md              # This file
├── DIMENSIONS.md          # Information about Minecraft dimensions
├── CLOUDFLARE_TUNNEL_SETUP.md  # Cloudflare Tunnel instructions
├── data/                  # Server data and configuration files
│   ├── server.properties  # Server configuration
│   ├── eula.txt           # EULA agreement
│   └── paper.example.yml  # Example Paper configuration
├── plugins/               # Server plugins directory
└── cloudflared/           # Cloudflare Tunnel configuration
    ├── config.yml         # Tunnel configuration
    └── *.json             # Credentials file
```

## 🐳 Docker Services

| Service | Description | Port |
|---------|-------------|------|
| `minecraft` | PaperMC Minecraft Server 1.21.8 | 25565 |
| `cloudflared` | Cloudflare Tunnel (optional) | N/A |

## 🔧 Useful Commands

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Restart Minecraft service only
docker-compose restart minecraft

# View running containers
docker-compose ps
```

## 🛡 Security Recommendations

1. Always keep `online-mode=true` in server.properties
2. Use a whitelist for private servers
3. Regularly update the PaperMC server
4. Backup your world data regularly
5. Use strong passwords for operator accounts

## 📚 Additional Resources

- [PaperMC Documentation](https://docs.papermc.io)
- [Docker Documentation](https://docs.docker.com)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)

---

**Powered by [denisetiya](https://github.com/denisetiya)** | 🎮 Happy Gaming!