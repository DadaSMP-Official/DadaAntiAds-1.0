# DadaAntiAds 1.0

<p align="center"><img src="assets/dadasmp-logo.png" alt="DadaSMP" width="180"></p>


> Filtro automatico per link, inviti Discord e IP pubblicitari.

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-green?style=for-the-badge)
![Paper](https://img.shields.io/badge/Paper%20%2F%20Spigot-Compatible-blue?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0-purple?style=for-the-badge)

## Overview

**DadaAntiAds 1.0** is a custom Minecraft plugin for Paper/Spigot servers.

Filtro automatico per link, inviti Discord e IP pubblicitari.

| Field | Value |
| --- | --- |
| Plugin | `DadaAntiAds` |
| Version | `1.0` |
| Category | Security and Staff Tools |
| Main class | `it.dadasmp.antiads.DadaAntiAdsPlugin` |
| Dependencies | `depend: [ProtocolLib]; loadbefore: [DadaChatFix]` |

## Features

| Feature | Description |
| --- | --- |
| Clean package | Public jar name without server-specific labels. |
| Server ready | Designed for Paper/Spigot Minecraft servers. |
| Configurable | Uses Bukkit/Paper plugin configuration where supported. |
| Automatic behavior | Runs through events, hooks or internal server logic. |
| Permissions | Includes permission nodes documented below. |

## Commands

This plugin does not expose public commands in `plugin.yml`.

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `dadaantiads.bypass` | `op` | Ignora il filtro anti-pubblicita. |
| `dadaantiads.alerts` | `op` | Riceve gli avvisi del filtro. |
| `dadaantiads.admin` | `op` | Gestisce il filtro. |

## Installation

1. Download the jar from the `release` folder.
2. Put it inside your server `plugins` folder.
3. Restart the server.
4. Configure the plugin if it creates a configuration folder.

Compiled jar:

`release/DadaAntiAds-1.0.jar`

## Support

For support, bug reports or setup help, join the Discord server:

https://discord.gg/yXrDpKCGAs

## License

All rights reserved. Redistribution, resale or modification is not allowed without written permission from DadaSMP.
