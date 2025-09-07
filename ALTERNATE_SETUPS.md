# 🔄 Alternate Setup Options for Paper Minecraft Server

This document provides detailed instructions for various alternate setup methods for your Paper Minecraft server.

**Powered by [denisetiya](https://github.com/denisetiya)**

## 📋 Table of Contents

- [📋 Table of Contents](#-table-of-contents)
- [☁️ GitHub Codespaces Setup](#️-github-codespaces-setup)
- [🐳 Docker Run Command Setup](#-docker-run-command-setup)
- [🖥 Local Development Setup](#-local-development-setup)
- [🌐 Cloud Hosting Options](#-cloud-hosting-options)
- [🎛 Advanced Configuration](#-advanced-configuration)

---

## ☁️ GitHub Codespaces Setup

Run your Minecraft server in the cloud using GitHub Codespaces for free tier users (limited hours):

### Prerequisites
- GitHub account
- Understanding of port forwarding in Codespaces

### Setup Steps

1. **Fork the Repository**
   - Click the "Fork" button on the repository page
   - Select your GitHub account as the destination

2. **Create Codespace**
   - Navigate to your forked repository
   - Click "Code" → "Codespaces" → "New codespace"
   - Select the default machine type (4-core, 8GB RAM)

3. **Configure Port Forwarding**
   - Once the codespace is ready, open the terminal
   - Start the server with `docker-compose up -d`
   - In the "Ports" tab, find port 25565
   - Right-click and set visibility to "Public"

4. **Connect to Server**
   - Use the provided URL with port 25565 to connect
   - Example: `your-codespace-username.github.dev:25565`

### Limitations
- Free tier has limited hours per month
- May experience higher latency than local hosting
- Storage limitations (default 32GB)

### Benefits
- Access from anywhere without local hardware
- No port forwarding required on your network
- Automatic backups with GitHub
- Collaborative development environment

## 🐳 Docker Run Command Setup

For a simpler single-container approach without Docker Compose:

### Basic Setup
```bash
docker run -d \
  --name paper-server \
  -p 25565:25565 \
  -e TZ=Asia/Jakarta \
  -e EULA=true \
  -e VERSION=1.21.8 \
  -v ./data:/data \
  -v ./plugins:/plugins \
  marctv/minecraft-papermc-server:1.21.8
```

### Advanced Docker Run Options

#### Custom Memory Allocation
```bash
docker run -d \
  --name paper-server \
  -p 25565:25565 \
  -e TZ=Asia/Jakarta \
  -e EULA=true \
  -e VERSION=1.21.8 \
  -e MEMORY=4G \
  -v ./data:/data \
  -v ./plugins:/plugins \
  marctv/minecraft-papermc-server:1.21.8
```

#### With JVM Optimization
```bash
docker run -d \
  --name paper-server \
  -p 25565:25565 \
  -e TZ=Asia/Jakarta \
  -e EULA=true \
  -e VERSION=1.21.8 \
  -e MEMORY=2G \
  -e JVM_OPTS="-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200" \
  -v ./data:/data \
  -v ./plugins:/plugins \
  marctv/minecraft-papermc-server:1.21.8
```

### Useful Docker Commands

```bash
# View server logs
docker logs -f paper-server

# Stop the server
docker stop paper-server

# Start the server
docker start paper-server

# Restart the server
docker restart paper-server

# Remove the container
docker rm paper-server

# Execute commands in the running container
docker exec -it paper-server /bin/bash
```

## 🖥 Local Development Setup

For plugin development or server customization:

### Prerequisites
- Java Development Kit (JDK) 17 or higher
- IDE (IntelliJ IDEA, Eclipse, or VS Code)
- Maven or Gradle build tools

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd minecraft-server
   ```

2. **Mount Local Directories**
   Modify docker-compose.yml to mount local directories for immediate access:
   ```yaml
   volumes:
     - ./data:/data
     - ./plugins:/plugins
     - ./development:/development
   ```

3. **Enable Debug Mode**
   Add to server.properties:
   ```properties
   debug=true
   ```

4. **Hot-Reload Plugins**
   - Place plugin JAR files in the plugins directory
   - Use `/reload` command to reload plugins without restarting

### Development Best Practices

1. **Version Control**
   - Use separate branches for plugin development
   - Commit frequently with descriptive messages
   - Use .gitignore to exclude sensitive files

2. **Testing Environment**
   - Create a separate test server instance
   - Use different ports to run multiple instances
   - Backup world data before testing

3. **Plugin Development**
   - Follow PaperMC API documentation
   - Test plugins in isolation
   - Document plugin configurations

## 🌐 Cloud Hosting Options

Alternative cloud hosting solutions beyond GitHub Codespaces:

### AWS EC2 Setup
1. Launch an EC2 instance (t3.medium recommended)
2. Install Docker and Docker Compose
3. Clone the repository
4. Configure security groups to allow port 25565
5. Start the server with `docker-compose up -d`

### Google Cloud Run Setup
1. Containerize the server with a custom Dockerfile
2. Deploy to Cloud Run with appropriate resource allocation
3. Configure port mapping and environment variables

### Azure Container Instances Setup
1. Create container group with the PaperMC image
2. Mount Azure File Shares for persistent storage
3. Configure networking for public access

## 🎛 Advanced Configuration

### Custom Server Properties
Create a custom server.properties file with advanced settings:

```properties
# Performance Settings
view-distance=8
simulation-distance=6
max-tick-time=60000

# Network Settings
network-compression-threshold=256
rate-limit=0

# World Settings
allow-nether=true
generate-structures=true

# Player Settings
max-players=20
spawn-protection=16
```

### Multiple World Setup
To run multiple worlds or dimensions:

1. Create additional world directories in the data folder
2. Configure bukkit.yml to load multiple worlds
3. Use plugins like Multiverse-Core for easier management

### Backup Automation
Create a backup script:

```bash
#!/bin/bash
# backup.sh
DATE=$(date +%Y%m%d_%H%M%S)
tar -czf backups/minecraft_backup_$DATE.tar.gz data/
```

Schedule with cron:
```bash
# Daily backup at 2 AM
0 2 * * * /path/to/backup.sh
```

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Powered by [denisetiya](https://github.com/denisetiya)** | 🔄 Happy Configuring!