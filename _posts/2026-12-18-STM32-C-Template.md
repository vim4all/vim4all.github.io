---
title: "STM32 project template in C: CubeMX, CMake and OpenOCD, on Linux and Windows"
date: 2026-12-18 00:30:00 +0200
categories: [programming]
tags: [stm32, stm32cubemx, embedded, c, cmake, openocd, devcontainer]
description: How to use my STM32G431 C template, with STM32CubeMX for the hardware setup, CMake and Ninja for the build, OpenOCD and an ST-Link for flashing and debugging, VS Code F5 debugging, and a dev container that works on Linux and Windows.
---

After the [ESP32-S3 template](/posts/ESP32-C-Template/) I wanted the same thing for STM32: a project that builds from the command line, flashes and debugs with open tools, and doesn't tie me to an IDE. The result is **[STM32_C_Template](https://github.com/vim4all/STM32_C_Template)**.

It targets the **STM32G431RB**, the chip on the NUCLEO-G431RB board. STM32CubeMX owns the hardware setup, CMake and Ninja build it with `arm-none-eabi-gcc`, and OpenOCD flashes and debugs it through the board's ST-Link. The example blinks two LEDs and prints to a serial console. This post walks through using it, from an empty machine to a breakpoint in `main()`, and then through the dev container, which is how I use the same project on Windows.

## What you need

- **A NUCLEO-G431RB**, or any board with an STM32G431RB and an SWD probe. The Nucleo has an ST-Link on board, so one USB cable gives you flashing, debugging and a serial port.
- **An LED with a 330 Ω resistor from PB0 to GND** for the second LED. The first one is the Nucleo's own green LED **LD2** on PA5.
- **Debian or Ubuntu** for the install script, which uses `apt`. Or Docker and VS Code for the [dev container](#7-the-dev-container-linux-and-windows), on Linux or Windows.
- **STM32CubeMX**, only if you want to change pins, clocks or peripherals. Building doesn't need it.

## 1. Make it your project

On GitHub, click **Use this template** on the [repository page](https://github.com/vim4all/STM32_C_Template) to get your own copy with a fresh history, then clone that. Or clone the template directly:

```bash
git clone https://github.com/vim4all/STM32_C_Template.git my_blinky
cd my_blinky
rm -rf .git && git init     # start your own history
```

The project name appears in `CMakeLists.txt` (`CMAKE_PROJECT_NAME`), in the `.elf` path of the `run_*.sh` scripts and `.vscode/launch.json`, and in the name of the `.ioc` file. Keeping the name while you try the template is fine; the README lists every place to change when you rename it.

## 2. Install the toolchain (once per machine)

```bash
./install_toolchain.sh
```

The script installs, with `apt`:

- `gcc-arm-none-eabi` and `libnewlib-arm-none-eabi`, the compiler and C library;
- `cmake` and `ninja-build`;
- `openocd` and `stlink-tools`, which also bring the udev rules that let you open an ST-Link without root;
- `gdb-multiarch` for debugging and `picocom` for the serial console.

It then adds you to the `plugdev` group (for the probe) and `dialout` (for the serial port). **Log out and back in once** afterwards, so the new groups take effect.

## 3. Build

```bash
./run_build.sh            # Debug
./run_build.sh Release
```

The build goes to `build/Debug/` or `build/Release/` and produces `STM32_C_Template.elf`, `.bin` and `.hex`. It ends with the memory use. The Debug build of the example:

```text
Memory region         Used Size  Region Size  %age Used
             RAM:        1848 B        32 KB      5.64%
           FLASH:       16124 B       128 KB     12.30%
```

Release, built with `-Os`, takes 11.6 KB of flash.

Two choices in `CMakeLists.txt` are worth knowing about:

- **Strict warnings only for your code.** `-Wall -Wextra -Wshadow -Wdouble-promotion` are set on your source files, not on the HAL, which would otherwise bury your warnings under its own. Add every new source file to that list as well as to `target_sources`.
- **`compile_commands.json`** is written on every build, so clangd understands the project in any editor.

## 4. Flash and watch the console

Plug the Nucleo in and run:

```bash
./run_rebuild.sh          # build Debug, then flash it
./run_terminal.sh         # serial console, quit with Ctrl-A Ctrl-X
```

`run_flash.sh` flashes the last build without rebuilding. Both take a build type and an OpenOCD interface file, so another probe works too, for example `./run_flash.sh Debug interface/cmsis-dap.cfg`.

`printf` goes to **USART2** (PA2/PA3). On the Nucleo that UART is wired to the ST-Link, which passes it to the PC as a virtual COM port, `/dev/ttyACM0`, so no USB-UART adapter is needed. After a reset you see:

```text
STM32 C template: LED blink
[stmGPIO] LEDs initialised on PA5 and PB0
```

The redirection is a few lines in `main.c`: `syscalls.c` calls `__io_putchar()` for every character, and the template sends it to USART2. `stdout` is unbuffered, so text appears even without a trailing newline.

## 5. Debug

**In VS Code**, press **F5**. The *Cortex-Debug* configuration builds Debug, starts OpenOCD, flashes the board and stops at `main()`. **Ctrl+Shift+B** only builds. The tasks also include Flash and Serial terminal.

**From the command line**, in two terminals:

```bash
./run_openocd.sh          # GDB server on :3333, telnet on :4444
./run_debug.sh            # gdb-multiarch, attached and halted at reset
```

From there, `break main`, `continue`, `next`, `step`, `print` and `bt` work as usual.

`run_openocd.sh` also sets up **SWO** on PB3: anything the firmware writes to ITM port 0 lands in `swo.log`. The SWO speed depends on the core clock, so the script has `CORE_HZ=170000000`; change it if you change the clock tree.

## 6. Change the hardware setup with CubeMX

`STM32_C_Template.ioc` is the source of truth for pins, clocks and peripherals. It's deliberately small: the 170 MHz clock from the internal oscillator (no crystal needed), the two LED pins, USART2 and the SWD/SWO pins.

To add a peripheral, open the `.ioc` in STM32CubeMX, change it, keep *Project Manager → Toolchain/IDE* on **CMake**, and generate the code. Or regenerate without opening the window:

```bash
./run_cubemx.sh           # CUBEMX=/path/to/STM32CubeMX if it isn't in ~/STM32CubeMX
```

CubeMX rewrites `main.c`, `Core/` and `Drivers/` and keeps only the code between `USER CODE BEGIN` and `USER CODE END`. So keep real application code in your own files, like the template's `stmGPIO.c`, and call it from those blocks. The top-level `CMakeLists.txt`, `CMakePresets.json` and the linker script are never overwritten.

> CubeMX writes Windows line endings. `run_cubemx.sh` converts them back, and `.gitattributes` keeps the repository on LF, so a regeneration doesn't show up as every line of every file changed.
{: .prompt-tip }

## 7. The dev container: Linux and Windows

I use this project on Linux and Windows machines, and I didn't want two sets of scripts. So the template has a dev container: an Ubuntu 22.04 image with the whole toolchain. Inside it every machine is Linux, and the same scripts, tasks and F5 work everywhere. In VS Code, open the folder and choose **Reopen in Container**.

The hard part of a dev container for embedded work isn't the compiler, it's the USB probe. These are the details that make it work:

- **The board has to be visible in the container.** The container runs with `--privileged` and the host's `/dev/bus/usb` mounted, so OpenOCD sees the ST-Link and picocom sees `/dev/ttyACM0`. Plug the board in **before** the container starts; otherwise `/dev/ttyACM0` is missing until you rebuild or reopen the container.
- **No root-owned files.** The container runs as a normal user, `dev`. On a Linux host VS Code changes its user ID to yours, so `build/` and `.git` stay owned by you, and committing from inside the container is safe.
- **USB permissions without udev.** The container has no udev to give the `dev` user access to the probe, so `tools/usb_access.sh` does it, for ST devices only (USB vendor ID 0483). It runs when the container starts and before every flash, debug or terminal session, so a replugged probe works again without any manual step.
- **Separate build folders.** The container builds to `build/container-Debug/`, the host to `build/Debug/`. CMake stores absolute paths in its cache, and they differ between the two.
- **Line endings.** `.gitattributes` forces LF, so a Windows checkout with `core.autocrlf` still gives scripts that run in the Linux container.

**On Windows** there is one more step. Docker Desktop runs containers in WSL2, which can't see USB devices until they are passed to it with [usbipd-win](https://github.com/dorssel/usbipd-win):

1. Once: `winget install usbipd`.
2. Each session, before opening the container, in PowerShell:

   ```powershell
   powershell -ExecutionPolicy Bypass -File tools\attach_stlink.ps1
   ```

   The script finds the ST-Link, shares it with WSL (this asks for admin rights the first time) and attaches it. Leave the window open: it attaches the probe again after a replug.
3. While it's attached, Windows itself can't use the ST-Link: no COM port, no STM32CubeProgrammer. Close the window and replug to give it back.

Clone the project inside WSL (under `\\wsl$\`) rather than on `C:\`; builds from a Windows drive are much slower.

STM32CubeMX isn't in the container. Run it, and `run_cubemx.sh`, on the host.

## 8. Use another STM32

The scripts and the LED module don't depend on the G431. To move to another chip:

1. Create a new CubeMX project for it, with *Toolchain/IDE* set to **CMake**, and generate it.
2. Copy in `Core/Src/stmGPIO.c`, `Core/Inc/stmGPIO.h`, the `run_*.sh` scripts, `.devcontainer/`, `.vscode/` and `tools/`, and the `USER CODE` blocks of `main.c`.
3. Change the OpenOCD target, `target/stm32g4x.cfg`, in `run_flash.sh`, `run_openocd.sh` and `.vscode/launch.json`, for example to `target/stm32f4x.cfg`, and `CORE_HZ` in `run_openocd.sh`.

## When something goes wrong

- **`LIBUSB_ERROR_ACCESS` or `open failed` from OpenOCD on the host:** you aren't in `plugdev` yet, or the udev rules weren't active when the probe was plugged in. Log out and back in, then replug the board.
- **The same in the dev container:** run the *USB access* task, or `tools/usb_access.sh`, after a replug.
- **`/dev/ttyACM0 not found`:** the board isn't plugged in, or, in the container, it was plugged in after the container started. Reopen the container.
- **Flashing fails while you're debugging:** only one OpenOCD can use the probe at a time. Stop `run_openocd.sh`, or the VS Code debug session, before running `run_flash.sh`. The serial console can stay open: it doesn't go through OpenOCD.
- **The code you wrote in `main.c` is gone after regenerating:** it was outside the `USER CODE` markers. Keep it in your own files.
- **CMake errors about a different source or build directory:** a build folder was configured on the host and reused in the container, or the other way round. Delete that `build/` subfolder.

The template is free and MIT-licensed. If a step doesn't work on your board or system, please [open an issue](https://github.com/vim4all/STM32_C_Template/issues).
