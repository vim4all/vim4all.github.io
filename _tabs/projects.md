---
# the default layout is 'page'
icon: fas fa-code-branch
order: 1
title: Projects
description: Open-source projects by Bohdan Pakhaliuk — VimCommander file manager, STM32 and ESP32 C templates, Obsidian widgets, dotfiles, and free Jupyter lecture courses on electronics.
---

Everything here is free and open source on [GitHub](https://github.com/vim4all).
If one of them saves you time, a ⭐ on the repo helps other people find it.

## VimCommander

[![VimCommander in Catppuccin Mocha, with a folder graph in quick view](/assets/img/vimcommander/graph-tree.webp)](https://github.com/vim4all/VimCommander)

A two-pane desktop file manager you drive with vim keys: Total Commander's layout,
vim's keyboard, and previews for code, linker map files, STM32CubeMX projects,
oscilloscope CSVs and 3D models. Windows, macOS and Linux.

```bash
pipx install vimcommander
```

[GitHub](https://github.com/vim4all/VimCommander) ·
[Download](https://github.com/vim4all/VimCommander/releases/latest) ·
[Blog post: what it does](/posts/VimCommander-file-manager-with-vim-keys/) ·
[Catppuccin theme](https://github.com/vim4all/catppuccin-vimcommander)

Cite: [![DOI 10.5281/zenodo.25626022](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25626022-blue)](https://doi.org/10.5281/zenodo.25626022)

## Embedded project templates

Start a firmware project with a working build, flash, debug and serial console on day one,
in a dev container that runs the same on Linux and Windows.

| Template | For | Walkthrough | Cite |
|---|---|---|---|
| [STM32_C_Template](https://github.com/vim4all/STM32_C_Template) | STM32CubeMX + CMake, STM32G431 (NUCLEO-G431RB), OpenOCD | [STM32 project template in C](/posts/STM32-C-Template/) | [![DOI 10.5281/zenodo.25626041](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25626041-blue)](https://doi.org/10.5281/zenodo.25626041) |
| [ESP32_C_Template](https://github.com/vim4all/ESP32_C_Template) | ESP-IDF v6, ESP32 / ESP32-S3, OpenOCD | [ESP32-S3 project template in C](/posts/ESP32-C-Template/) | [![DOI 10.5281/zenodo.25626044](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25626044-blue)](https://doi.org/10.5281/zenodo.25626044) |

## Free lecture courses (Ukrainian)

Interactive Jupyter lectures with circuit simulations. Open them in the browser
with Google Colab or Binder, nothing to install.

| Course | Topics | Cite |
|---|---|---|
| [Основи радіоелектроніки](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian) — Basics of Radio Electronics | circuit analysis, Kirchhoff's laws, nodal analysis | [![DOI 10.5281/zenodo.25606391](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25606391-blue)](https://doi.org/10.5281/zenodo.25606391) |
| [Електронні прилади та мікроелектроніка](https://github.com/vim4all/Lectures_Electronic_devices) — Electronic Devices | diodes, Zener diodes, BJTs, FETs, SPICE | [![DOI 10.5281/zenodo.25606473](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25606473-blue)](https://doi.org/10.5281/zenodo.25606473) |
| [Схемотехніка радіотехнічних пристроїв](https://github.com/vim4all/Lectures_Schematics_of_radio_technical-devices_in_Ukrainian) — Radio Circuit Design | amplifiers, multistage amplifiers, feedback | [![DOI 10.5281/zenodo.25606396](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25606396-blue)](https://doi.org/10.5281/zenodo.25606396) |
| [MicroPython на ESP32](https://github.com/vim4all/Lectures_MicroPython_for_ESP32) — MicroPython for ESP32 | lectures and lab works for ESP32 | [![DOI 10.5281/zenodo.25606568](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25606568-blue)](https://doi.org/10.5281/zenodo.25606568) |
| [Workshop: Python tools for teaching electronics](https://github.com/vim4all/Jupyter_workshop) | Jupyter, PySpice transistor and op-amp circuits | [![DOI 10.5281/zenodo.25626040](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25626040-blue)](https://doi.org/10.5281/zenodo.25626040) |

Using them in your own course? You're welcome to: they are open. I'd be glad to hear about it.
Each DOI leads to the latest archived version on Zenodo; the README of each repository has a ready citation and BibTeX.

## Productivity tools

- [**Obsidian daily-note widgets**](https://github.com/vim4all/Obsidian_iphone_widget) — today's tasks, a habit heatmap and focus nudges from your Obsidian daily notes, on the [iPhone](https://github.com/vim4all/Obsidian_iphone_widget), the [Windows desktop](https://github.com/vim4all/Obsidian_windows_widget) and the [browser's New Tab](https://github.com/vim4all/Obsidian_browser_widget). No sync service needed.
- [**EstLrn**](https://vim4all.github.io/Estonian_learning_tool/) — learn Estonian (A0–A2) from English or Ukrainian: lessons with audio and IPA, vocabulary drills. Runs in the browser. ([source](https://github.com/vim4all/Estonian_learning_tool))

## Workstation setup

- [**dotfiles**](https://github.com/vim4all/dotfiles) — i3, tmux, kitty, rofi, Neovim and Claude Code on Linux, Catppuccin Mocha, managed with GNU Stow. The same keys and look on [macOS](https://github.com/vim4all/dotfiles-macos) (AeroSpace) and [Windows](https://github.com/vim4all/dotfiles-windows) (GlazeWM).
- [**Neovim config**](https://github.com/vim4all/Neovim_lua_config) — Lua, lazy.nvim, LSP and DAP debugging for embedded C/C++, Python and LaTeX.
- [**TMUX workspaces**](https://github.com/vim4all/TMUX_workspaces) — tmux session launcher for dev workspaces with a built-in Pomodoro timer.

## Research

- [**WeCharge**](https://github.com/vim4all/WeCharge_startup_presentation) — sensorless dynamic wireless charging for electric vehicles with hybrid inductive and capacitive coupling. Pitch deck and video.
- Papers, patents and conference talks are listed on the [About](/about/) page.
