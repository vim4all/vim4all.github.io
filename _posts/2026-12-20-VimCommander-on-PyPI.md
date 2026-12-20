---
title: "VimCommander 0.4.1 is on PyPI: one command on Linux and macOS"
date: 2026-12-20 03:00:00 +0200
categories: [programming]
tags: [vim, linux, python, open-source, pypi]
description: VimCommander, the two-pane file manager with vim keys, is now on PyPI, so pipx install vimcommander installs it on Linux, macOS and Windows. Version 0.4.1 adds a lualine-style status line, flash-style jumps and a clickable path.
image:
  path: /assets/img/vimcommander/visual-status.webp
  alt: VimCommander in Catppuccin Mocha, in VISUAL mode with three firmware files tagged
---


Until now, running [VimCommander](https://github.com/vim4all/VimCommander) on Linux or macOS meant cloning the repository and setting up a virtual environment by hand. Since version 0.4.1 it's on [PyPI](https://pypi.org/project/vimcommander/), so one command installs it:

```bash
pipx install vimcommander
vimcommander
```

[pipx](https://pipx.pypa.io/) gives it its own environment, so it doesn't touch your system Python. `pipx upgrade vimcommander` updates it later. With uv, `uv tool install vimcommander` does the same. It needs Python 3.10 or newer, and pip picks a Qt (PySide6) version that works with your Python.

On Windows nothing changes: download the zip from the [release page](https://github.com/vim4all/VimCommander/releases/latest), unzip it and run `VimCommander.exe`, no Python needed. If you have Python there anyway, `pipx install vimcommander` works on Windows too.

If you haven't seen VimCommander before: it's a two-pane desktop file manager where every action is a vim key or a `:` command, with a quick view for code, PDFs, CSV plots, firmware map files and 3D models. The [0.4 post](/posts/VimCommander-file-manager-with-vim-keys/) shows it all. Here is what 0.4.1 adds.

## A status line like lualine

The bar at the bottom now looks like [lualine](https://github.com/nvim-lualine/lualine.nvim) in Neovim. On the left, the mode sits in a coloured pill: NORMAL, VISUAL, COMMAND, SEARCH or JUMP. On the right you see the keys typed so far (`3y` while you're in the middle of a command), what's in the register, how many items are tagged and how big they are, the free space, and the cursor position in a second pill.

![VimCommander in VISUAL mode: three files tagged, the status line shows "3 tagged · 293.9 K"](/assets/img/vimcommander/visual-status.webp)
_VISUAL mode with three build outputs tagged_

## `s` to jump anywhere on screen

Press `s` and type part of a name. Every name on screen that contains it gets a letter; press the letter and the cursor is there. It works like [flash.nvim](https://github.com/folke/flash.nvim): letters that could continue a name never become labels, so you can keep typing to narrow it down, and `Enter` takes the nearest match.

![Jump mode: after typing "te", the four STM32_C_Template files are labelled a, s, d and f](/assets/img/vimcommander/jump.webp)
_`s` then `te`: one more key reaches any of the four files_

## Smaller things

- **A clickable path.** Click any folder in the path above a pane to go there. The path starts with a home or drive glyph and ends with the git branch, and tabs and the drive button have icons now.
- **`:colorscheme`** switches between the Catppuccin flavours (`latte`, `frappe`, `macchiato`, `mocha`, or `auto` to follow the system's dark mode) and saves the choice.
- **Spectrum bars in the music player**, like [cava](https://github.com/karlstav/cava). `v` in the playlist turns them on and off. They only take samples while they're on screen.
- The playlist's rows now line up with the file list in the other pane.

## Try it

```bash
pipx install vimcommander
```

The full list of changes is in the [release notes](https://github.com/vim4all/VimCommander/releases/tag/v0.4.1). If a key doesn't do what your vim fingers expect, please [open an issue](https://github.com/vim4all/VimCommander/issues) or start a [discussion](https://github.com/vim4all/VimCommander/discussions).
