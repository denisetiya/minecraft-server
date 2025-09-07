# ☁️ Cloudflare Tunnel Setup for Minecraft Server

A comprehensive guide to setting up Cloudflare Tunnel for your Paper Minecraft server, enabling secure remote access without port forwarding.

**Powered by [denisetiya](https://github.com/denisetiya)**

## 📋 Prerequisites

- Cloudflare account with a domain
- Cloudflare Zero Trust subscription
- Docker and Docker Compose installed
- Basic understanding of command line operations

## 🚀 Step-by-Step Setup

### 1. Create a Cloudflare Tunnel

1. Log in to your [Cloudflare dashboard](https://dash.cloudflare.com)
2. Navigate to **Zero Trust** > **Networks** > **Tunnels**
3. Click **Create a tunnel**
4. Give your tunnel a descriptive name (e.g., "minecraft-server")
5. Select **Cloudflared** as the connector type
6. Click **Next**

### 2. Install the Connector

You'll see installation instructions for cloudflared. Since we're using Docker, you don't need to install cloudflared manually on your system.

### 3. Configure the Tunnel

1. In the **Configure** tab, click **Save tunnel**
2. Note down the **Tunnel ID** and **Tunnel Secret** (or download the credentials JSON file)

### 4. Update Configuration Files

1. Edit `cloudflared/config.yml`:
   ```yaml
   tunnel: YOUR_TUNNEL_ID_HERE
   credentials-file: /etc/cloudflared/YOUR_TUNNEL_ID_HERE.json
   
   ingress:
     - hostname: mc.yourdomain.com  # Replace with your domain
       service: tcp://minecraft:25565
     - service: http_status:404
   ```

2. Rename the credentials JSON file downloaded from Cloudflare to match your Tunnel ID and place it in the `cloudflared` directory.

### 5. Update Docker Compose (if needed)

The docker-compose.yml file already includes the cloudflared service. You can set the TUNNEL_TOKEN environment variable:

Option 1 - Environment variable (recommended):
```bash
TUNNEL_TOKEN=your_token_here docker-compose up -d
```

Option 2 - Direct configuration in docker-compose.yml (less secure):
```yaml
environment:
  - TUNNEL_TOKEN=your_token_here
```

### 6. Configure DNS

1. In the Cloudflare dashboard, go to the **DNS** section
2. Create a CNAME record:
   - **Name**: mc (or your preferred subdomain)
   - **Target**: YOUR_TUNNEL_ID.cfargotunnel.com
   - **Proxy status**: DNS only (gray cloud)

### 7. Start the Services

```bash
docker-compose up -d
```

## 🎮 Connecting to Your Server

Players can now connect to your server using your custom domain (e.g., `mc.yourdomain.com`) instead of your IP address.

## ✨ Benefits of Using Cloudflare Tunnel

| Benefit | Description |
|---------|-------------|
| **🔒 Security** | Your server's IP is never exposed to the internet |
| **🌐 No Port Forwarding** | Works behind NAT and firewalls |
| **🛡 DDoS Protection** | Protected by Cloudflare's global network |
| **🏷 Custom Domain** | Professional appearance with your own domain |
| **⚡ Performance** | Cloudflare's global network can improve connection quality |

## 🔧 Troubleshooting

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| **Connection issues** | Check that the tunnel is connected in the Cloudflare dashboard |
| **DNS not resolving** | Ensure the CNAME record is correctly set up with gray cloud |
| **Authentication errors** | Verify the credentials JSON file is correct and properly named |
| **Container not starting** | Check the logs with `docker-compose logs cloudflared` |
| **Players can't connect** | Verify the ingress rules in config.yml are correct |

### Checking Logs

```bash
# View Minecraft server logs
docker-compose logs minecraft

# View Cloudflare Tunnel logs
docker-compose logs cloudflared

# View all logs
docker-compose logs
```

## 🔐 Security Best Practices

1. **Keep credentials secure**: Never share your credentials JSON file
2. **Use strong firewall rules**: Configure your server's firewall appropriately
3. **Monitor access logs**: Regularly check Cloudflare's access logs
4. **Update regularly**: Keep your Docker images and server software updated
5. **Limit access**: Use whitelisting for private servers

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📚 Additional Resources

- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [PaperMC Documentation](https://docs.papermc.io)
- [Docker Documentation](https://docs.docker.com)

---

**Powered by [denisetiya](https://github.com/denisetiya)** | ☁️ Secure Gaming!