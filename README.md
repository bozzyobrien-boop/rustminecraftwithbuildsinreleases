# Horizon game build

This repository contains the [Horizon](https://github.com/horizon-rust/horizon)
source snapshot at upstream commit
[`f1bb66f`](https://github.com/horizon-rust/horizon/commit/f1bb66f353cf67f2aa4665293fc75c8d91186fc7).
The Windows x64 game build and its matching source are available from this
repository's [Releases](https://github.com/bozzyobrien-boop/rustminecraftwithbuildsinreleases/releases).

The release includes `horizon-client.exe` and a ZIP with the client and the
companion files Horizon needs. It does not include the Horizon launcher or
Minecraft game files.

## First run

Horizon needs your own Minecraft: Java Edition 26.3 installation and Java 25.
Install Minecraft 26.3 with the official launcher and start it once. Then, in
the extracted game folder, prepare Horizon using the matching server JAR:

```powershell
.\horizon-prepare.exe --prepare --server-jar C:\path\to\minecraft-26.3-server.jar
.\horizon-client.exe
```

See `horizon/README.md` and `horizon/packaging/PLAY.txt` for upstream project
information and further instructions. Horizon is an unofficial project and is
not affiliated with Mojang or Microsoft. The upstream source and licenses are
included in `horizon/`.
