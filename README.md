# Falcon Mod

<div align="center">

![Falcon Mod](https://github.com/user-attachments/assets/83dfdbb2-ede7-4b7b-ab29-8cad281ca87a)

*A Minecraft Fabric mod that enhances Box PvP gameplay by automating shop operations, trading, inventory management, and bulk item purchases.*

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.X-brightgreen.svg)](https://minecraft.net/)
[![Fabric](https://img.shields.io/badge/Fabric-0.83.0-blue.svg)](https://fabricmc.net/)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2.svg?logo=discord&logoColor=white)](https://discord.gg/ksEzkxmXeK)
[![GitHub](https://img.shields.io/badge/GitHub-falcon--mod-orange.svg)](https://github.com/TryOmar/falcon-mod)

</div>

## Monorepo Layout

```text
falcon-mod/
├── app/                      # Minecraft Fabric 1.20.x Gradle project
├── discord/                  # Community server folder linked to discord-command-center
├── marketing/                # Screenshots and launch assets
├── falcon-mod.code-workspace # Multi-root IDE workspace
└── README.md
```

## Compatibility

| Component | Version |
| :--- | :--- |
| Minecraft | 1.20.X (1.20, 1.20.1, 1.20.2) |
| Fabric API | 0.83.0+1.20 |
| Fabric Loader | 0.16.2+ |

## Key Features

- **Fast Shopping:** Quick `/shop` navigation, bulk purchasing automation, and buying presets.
- **Inventory Management:** Fast item compression, auto shulker packing, save/recovery, and PV integration.
- **Memory System:** Save inventory states, auto organization, quick recovery, and PV location tracking.
- **Trade Optimization:** Resource planning and fast multi-step trades.

## Building

```powershell
cd app
.\gradlew.bat build
```

## Contributing & Support

- **Contributions:** Ideas and pull requests are welcome. Please reach out on [Discord](https://discord.gg/ksEzkxmXeK) first to align on scope before opening large PRs.
- **Support:** Help keep projects free and actively maintained on [Buy Me a Coffee](https://buymeacoffee.com/tryomar).

## Links

- **Discord:** https://discord.gg/ksEzkxmXeK
- **GitHub:** https://github.com/TryOmar/falcon-mod
- **Support:** https://buymeacoffee.com/tryomar
