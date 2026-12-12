---
title: Basic Pacman Commands on Arch Linux
date: 2025-11-28 00:00:00 -0500
categories: [linux]
tags: [linux, archlinux]
description: The pacman commands I use most on Arch Linux to update the system, install packages and search for them.
---

## Main points

Update all packages:
```bash
sudo pacman -Syu
```

Force refresh package databases and update:
```bash
sudo pacman -Syyu
```

Install or update a specific package:
```bash
sudo pacman -S package_name
```

> Arch does not support partial upgrades. Do not run `pacman -Sy package_name`
> (refresh the databases but not the rest of the system). Use `-Syu` instead.
{: .prompt-warning }

Search for an installed package by string:
```bash
pacman -Qs string
```

Search the repositories for a package to install:
```bash
pacman -Ss string
```

## Links
- [How to update Arch Linux (How-To Geek)](https://www.howtogeek.com/740578/how-to-update-arch-linux/)
- [ArchWiki: pacman](https://wiki.archlinux.org/title/Pacman)
- [ArchWiki: partial upgrades are unsupported](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported)
