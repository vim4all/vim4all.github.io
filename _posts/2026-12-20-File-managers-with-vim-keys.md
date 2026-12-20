---
title: "File managers with vim keys: vifm, ranger, yazi, Double Commander and VimCommander"
date: 2026-12-20 04:00:00 +0200
categories: [programming]
tags: [vim, linux, file-manager, open-source, vimcommander]
description: A comparison of file managers you can drive with vim keys, in the terminal (vifm, ranger, yazi) and on the desktop (Double Commander, VimCommander), and which one fits which way of working.
image:
  path: /assets/img/vimcommander/graph-tree.webp
  alt: VimCommander in Catppuccin Mocha
---


If vim keys are in your fingers, a file manager that wants the mouse feels slow. There are good options that don't, and they split into two camps: terminal programs that live where your shell lives, and desktop programs with real windows. I wrote one of them, [VimCommander](https://github.com/vim4all/VimCommander), so take my view of it with that in mind. This post is about which one fits which way of working, including when mine is the wrong choice.

## The short version

| | vifm | ranger | yazi | Double Commander | VimCommander |
|---|---|---|---|---|---|
| Runs in | terminal | terminal | terminal | desktop window | desktop window |
| Layout | two panes | three columns (Miller) | three columns (Miller) | two panes | two panes, Miller columns as an option |
| Vim keys | modal, `:` commands, very close to vim | vim-like keys | vim-like keys | configurable hotkeys, no modal vim mode | modal: counts, registers, macros, marks, visual mode, `:s`, `:g` |
| Previews | external scripts | scripts (`scope.sh`), images in some terminals | built in, images in terminals that support them | built-in viewer and plugins | built in: code, images, PDF, CSV plots, linker maps, 3D models |
| Systems | Linux, macOS, Windows | Linux, macOS (Windows through WSL) | Linux, macOS, Windows | Linux, macOS, Windows | Linux, macOS, Windows |
| Written in | C | Python | Rust | Free Pascal | Python (Qt) |

## In the terminal

**[vifm](https://vifm.info)** is the closest thing to vim for files. Two panes, `:` commands, a `vifmrc` that reads like a `vimrc`, and key behaviour that follows vim's grammar more strictly than most. It's small and fast and starts instantly. Previews come from external programs you configure. If you already live in tmux and want the most vim-like file manager there is, start here.

**[ranger](https://ranger.fm)** shows three columns: the parent folder, the current one and a preview. Moving with `h` and `l` feels like walking through the tree. It's written in Python and easy to extend with your own commands. Previews go through a script you can edit, and images work in terminals that can show them. It's been around for years and has a large community.

**[yazi](https://yazi-rs.github.io)** is the newest of the three: Rust, asynchronous (it stays responsive while it reads big folders or makes previews), with image previews built in for terminals that support them and a Lua plugin system. If you liked ranger's layout but want speed and a modern setup, try it.

All three share the big advantage of the terminal: they run on the server you're SSH'd into, inside your existing tmux session, with nothing to install on your own machine.

## On the desktop

**[Double Commander](https://doublecmd.sourceforge.io)** is a free, open-source take on Total Commander for Linux, macOS and Windows: two panes, function-key operations, tabs, and support for many Total Commander plugins. It's mature and works well with a mouse or a keyboard. You can rebind its hotkeys, but it has no modal vim mode, so counts, operators and registers aren't part of the deal.

**[VimCommander](https://github.com/vim4all/VimCommander)** is the one I wrote because I wanted both halves: a desktop window with drag and drop and real previews, and vim's grammar for everything. `3yy`, `d3j`, `"ayy`, macros, marks, `.` to repeat, `u` to undo a move even after a restart, `:s/old/new/` on file names. Its quick view knows the files I deal with as an embedded engineer: firmware memory maps, STM32CubeMX projects, oscilloscope CSVs, LTspice results and STEP models, besides code, PDFs and Markdown.

## Where VimCommander is the wrong choice

- **On a server.** It's a desktop app. It can open SSH and FTP folders from your machine, but it doesn't run inside an SSH session the way vifm, ranger and yazi do.
- **When startup time matters.** It's Python and Qt: it starts in a moment, not instantly like vifm or yazi.
- **When you want plugins.** There's a config file, user `:` commands, key maps and external programs, but no plugin system like yazi's or Double Commander's.
- **When you want a big community.** It's young and has one maintainer. The others have years of answered questions behind them.

## Which one?

- You live in the terminal and want vim's behaviour exactly: **vifm**.
- You want columns, previews and a scriptable tool: **ranger**, or **yazi** if you want it fast and modern.
- You want Total Commander on Linux or macOS, mouse included: **Double Commander**.
- You want a desktop window with vim's grammar and previews for engineering files: **VimCommander**. On Linux and macOS it's `pipx install vimcommander`; on Windows, a [zip to unzip and run](https://github.com/vim4all/VimCommander/releases/latest).

If you use one I left out, or think I got one of them wrong, tell me in the [VimCommander discussions](https://github.com/vim4all/VimCommander/discussions).
