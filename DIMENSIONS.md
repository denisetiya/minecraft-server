# 🌍 Minecraft Dimensions Configuration

This document explains how dimensions work in Minecraft and how they are configured in your Paper server setup.

**Powered by [denisetiya](https://github.com/denisetiya)**

## 📋 Overview of Minecraft Dimensions

Minecraft features three primary dimensions:

### 1. Overworld (Main World)
- The default dimension where players spawn
- Contains all biomes, villages, structures, and most gameplay elements
- Connected to the Nether and The End through portals

### 2. Nether
- A hell-like dimension accessible through Nether portals
- Contains unique blocks like netherrack, soul sand, and nether quartz
- Features special structures like Nether Fortresses and Bastion Remnants
- Mobs like ghasts, piglins, and wither skeletons spawn here

### 3. The End
- A dark, floating dimension with islands of End Stone
- Home to the Ender Dragon and End Cities
- Accessible through End Portals found in Strongholds
- Contains unique blocks like End Stone and Purpur

## ⚙️ Default Configuration

Your server is configured by default to allow access to all dimensions:

### Server Properties Settings
- `allow-nether=true` - Enables Nether portals
- Structure generation enabled - Allows finding End Portals in Strongholds

### What This Means
- Players can build Nether portals using obsidian and flint & steel
- Players can find Strongholds and activate End Portals
- All dimensions work as expected in standard Minecraft gameplay

## 🔧 Customizing Dimensions

After the server starts for the first time, additional configuration options become available:

### Paper Configuration (paper.yml)
- Performance settings specific to each dimension
- Chunk loading optimizations
- Entity activation settings per dimension

### Bukkit Configuration (bukkit.yml)
- World generator settings
- Spawn point configurations for each dimension
- Environment-specific settings

### Spigot Configuration (spigot.yml)
- View distance per world
- Mob spawning settings per dimension
- Tile entity tick settings

## 🚀 First-Time Setup Recommendations

1. **Start the server once** to generate all configuration files
2. **Join the server** to explore the Overworld
3. **Find or create a Nether portal** to access the Nether
4. **Locate a Stronghold** to access The End

## 🛠 Troubleshooting Dimension Issues

### If Nether Portals Don't Work
- Check that `allow-nether=true` in server.properties
- Verify that the nether world folder exists in your world directory

### If End Portals Don't Work
- Ensure structure generation is enabled (`generate-structures=true`)
- Confirm that the End dimension is not disabled in any configuration files

### Performance Considerations
- Each dimension loads chunks independently
- Consider adjusting view distance for each dimension based on your server's hardware
- Monitor entity counts in each dimension to prevent lag

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📚 Additional Resources

- [Minecraft Wiki - Dimensions](https://minecraft.wiki/w/Dimension)
- [PaperMC Documentation](https://docs.papermc.io)
- [Minecraft Official Documentation](https://www.minecraft.net/)

---

**Powered by [denisetiya](https://github.com/denisetiya)** | 🌍 Happy Exploring!