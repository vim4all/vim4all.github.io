---
title: "ESP32-S3 project template in C: build, flash and debug with ESP-IDF v6"
date: 2026-12-12 12:00:00 +0200
categories: [programming]
tags: [esp32, esp-idf, embedded, c, freertos, openocd]
description: How to use my ESP-IDF v6 C template for the ESP32-S3, with one-command build and flash, a serial console, OpenOCD debugging over the chip's built-in USB-JTAG, and a VS Code dev container.
---

Every new ESP-IDF project starts with the same chores: install the toolchain, copy the CMake boilerplate, find the right serial port and remember how to start OpenOCD. I put all of that into **[ESP32_C_Template](https://github.com/vim4all/ESP32_C_Template)**, so a new project starts with `git clone`.

The template targets the **ESP32-S3** with **ESP-IDF v6.0.1**. Flashing, the serial console and JTAG debugging all go through the chip's own USB port, so you don't need an external adapter. The example app is a FreeRTOS task that blinks two LEDs. This post walks through using it, from an empty machine to a breakpoint in `app_main`.

## What you need

- **An ESP32-S3 board with the native USB port wired to a connector.** On the ESP32-S3-DevKitC-1, use the USB-C port labelled **USB**. The one labelled **UART** goes through a USB-to-serial chip instead.
- **Two LEDs with 330 Ω resistors on GPIO 4 and GPIO 5.** The DevKitC-1's own LED is an addressable RGB LED (GPIO 48, or GPIO 38 on board v1.1), and a plain GPIO write can't light it.
- **Debian or Ubuntu** for the install script, which uses `apt`. Or Docker and VS Code for the dev container (see [below](#8-or-build-in-the-dev-container)).

## 1. Make it your project

On GitHub, click **Use this template** on the [repository page](https://github.com/vim4all/ESP32_C_Template) to get your own copy with a fresh history, then clone that. Or clone the template directly:

```bash
git clone https://github.com/vim4all/ESP32_C_Template.git my_blinky
cd my_blinky
rm -rf .git && git init     # start your own history
```

The project name appears in two places, `CMakeLists.txt` and the binary name in `run_flash.sh`. Change both:

```bash
sed -i 's/project(ESP32_C_Template)/project(my_blinky)/' CMakeLists.txt
sed -i 's#build/ESP32_C_Template.bin#build/my_blinky.bin#' run_flash.sh
```

## 2. Install ESP-IDF (once per machine)

```bash
./install_esp_idf.sh
```

The script:

- installs the build prerequisites with `apt`, plus `picocom` for the serial console;
- clones ESP-IDF v6.0.1 into `~/esp/esp-idf` and installs its tools to `~/.espressif` (the Xtensa toolchain it installs covers the ESP32, ESP32-S2 and ESP32-S3);
- adds ESP-IDF's `export.sh` to your `~/.bashrc`, so `idf.py` works in every new terminal;
- adds you to the `dialout` group so you can open serial ports;
- installs OpenOCD's udev rule, so the debugger can open the chip's USB-JTAG without root.

**Log out and back in once** afterwards, so the new group takes effect.

## 3. Build and flash

Plug the board in through its **USB** port and run:

```bash
./run_rebuild.sh
```

It runs `idf.py build` and, if the build succeeds, flashes the board over `/dev/ttyACM0`. `./run_flash.sh` flashes the last build without rebuilding. Both scripts take another port as an argument, for example `./run_rebuild.sh /dev/ttyUSB0` for the **UART** port.

The build ends with the size of the app. The blink example takes about 160 KB, so most of the 1 MB app partition is still free:

```text
my_blinky.bin binary size 0x283d0 bytes. Smallest app partition is 0x100000 bytes. 0xd7c30 bytes (84%) free.
```

> If flashing stops with *No serial data received*, put the chip into download mode by hand: hold **BOOT**, press and release **RST**, release **BOOT**, and flash again. You need this when the firmware on the chip has crashed or taken over the USB pins. Press **RST** afterwards if the new app doesn't start by itself.
{: .prompt-tip }

## 4. Watch the serial console

```bash
./run_terminal.sh
```

This opens `/dev/ttyACM0` in picocom at 115200 baud; quit with `Ctrl-A Ctrl-X`. The template sends the console to the native USB port (that's the one line in `sdkconfig.defaults.esp32s3`), so the log arrives on the same cable you flash with:

```text
I (…) main: ESP32 C template — LED blink
I (…) espGPIO: LEDs initialised on GPIO 4 and 5
```

When the app crashes, use ESP-IDF's monitor instead, `idf.py -p /dev/ttyACM0 monitor` (quit with `Ctrl-]`). It turns the addresses in a crash backtrace into file names and line numbers.

## 5. Debug with OpenOCD and GDB

The ESP32-S3 has a JTAG debugger built into its USB port. Start OpenOCD in one terminal:

```bash
./run_openocd.sh     # GDB server on :3333, telnet on :4444
```

Then GDB in another. This resets the chip and stops at `app_main`:

```bash
xtensa-esp32s3-elf-gdb build/my_blinky.elf \
    -ex "target remote :3333" \
    -ex "set remote hardware-watchpoint-limit 2" \
    -ex "mon reset halt" \
    -ex "maintenance flush register-cache" \
    -ex "thb app_main" \
    -ex "continue"
```

From there, `break`, `next`, `step`, `print` and `bt` work as usual.

`run_openocd.sh` contains two settings that took me a while to get right:

- **`ESP_RTOS none`** turns off OpenOCD's list of FreeRTOS tasks. With the list on, GDB's DAP mode (what VS Code and nvim-dap talk to) sees every task appear as a new thread, decides the target is running, and stack traces fail with `notStopped`. You lose the per-task view, but the halted core debugs normally. I debug from Neovim this way; the nvim-dap setup is in my [Neovim config](https://github.com/vim4all/Neovim_lua_config).
- **Both cores stay under OpenOCD.** Limiting OpenOCD to core 0 (`ESP_ONLYCPU 1`) looks harmless, but at boot the app starts core 1 and waits for it, and it then hangs there forever.

The script runs the OpenOCD that comes with your ESP-IDF, so it keeps working after an ESP-IDF update.

## 6. Add your own code

The code lives in `main/`: `main.c` creates the task, and `espGPIO.c` / `espGPIO.h` hold the LED helpers. To grow it:

- **New source files** go into `SRCS` in `main/CMakeLists.txt`. Each ESP-IDF peripheral driver is its own component, so also add the drivers you use to `REQUIRES`, for example `esp_driver_i2c` for I²C or `esp_driver_uart` for UART:

  ```cmake
  idf_component_register(SRCS "main.c"
                              "espGPIO.c"
                              "sensor.c"
                      INCLUDE_DIRS "."
                      REQUIRES
                          esp_driver_gpio
                          esp_driver_i2c
                          freertos
                          log)
  ```

- **LED pins** are `BLINK_GPIO_1` and `BLINK_GPIO_2` in `main/espGPIO.h`.
- **Task stacks:** in ESP-IDF the stack size you pass to `xTaskCreate` is in bytes, not in words as in standard FreeRTOS. The blink task gets 2048 bytes.
- **Settings:** `idf.py menuconfig` edits `sdkconfig`. Put settings you want in every project built from your copy into `sdkconfig.defaults`, which ESP-IDF reads whenever it creates a new `sdkconfig`.
- **Memory use:** `idf.py size-components` shows which components take up flash and RAM, and `build/my_blinky.map` has every symbol.
- **Editor support:** every build writes `build/compile_commands.json`, so clangd finds ESP-IDF's headers. clangd also has to be allowed to run the Xtensa compiler (its `--query-driver` option) to find the system headers; my Neovim config does that for `~/.espressif`.

## 7. Use another chip

`idf.py set-target` switches the project to another chip and regenerates `sdkconfig`:

```bash
idf.py set-target esp32
./run_rebuild.sh /dev/ttyUSB0
```

The ESP32 and ESP32-S2 use the Xtensa toolchain you already have. RISC-V chips (ESP32-C3, C6, H2, P4 and others) need their toolchain first, for example `~/esp/esp-idf/install.sh esp32c3`.

What changes with the chip:

- **ESP32** has no native USB. Flash it through the board's USB-to-serial chip (usually `/dev/ttyUSB0`, as above) and debug with an external JTAG adapter such as ESP-Prog; the OpenOCD line for that is in the comment at the top of `run_openocd.sh`.
- **ESP32-C3, C6 and H2** have the same built-in USB-JTAG as the S3. In `run_openocd.sh`, change `board/esp32s3-builtin.cfg` to your chip's file, such as `board/esp32c3-builtin.cfg`. To keep the console on USB, copy `sdkconfig.defaults.esp32s3` to a file named for your chip, such as `sdkconfig.defaults.esp32c3`.

## 8. Or build in the dev container

Open the folder in VS Code and choose **Reopen in Container**. VS Code starts Espressif's `espressif/idf:v6.0.1` image with the ESP-IDF and C/C++ extensions, so you can build without installing anything but Docker.

The container can't see the board, because `.devcontainer/devcontainer.json` doesn't pass any USB device into it. Flash from the host instead:

- **With ESP-IDF on the host:** `./run_flash.sh`.
- **Without it:** `pipx install esptool`. Then, in the `build` folder, run the `esptool … write-flash "@flash_args"` command that the build prints at the end, with `-p /dev/ttyACM0` added.

On Linux the container runs as root, so the `build` folder it creates belongs to root. Delete it (`sudo rm -rf build`) before you build on the host.

## When something goes wrong

- **`Permission denied` on `/dev/ttyACM0`:** you aren't in the `dialout` group yet. Log out and back in after running the install script.
- **`/dev/ttyACM0 not found`:** the cable is in the **UART** port, or it's a charge-only cable. `ls /dev/ttyACM* /dev/ttyUSB*` shows what the board appeared as.
- **`the port is busy`:** `run_terminal.sh` is still open on the port. Quit picocom with `Ctrl-A Ctrl-X`, then flash.
- **`No serial data received`:** put the chip into download mode: hold **BOOT**, press **RST**.
- **`esp_usb_jtag: could not find or open device!` from OpenOCD:** the board isn't on its **USB** port, or the udev rule isn't active yet. Unplug the board and plug it back in after running the install script.
- **Python environment errors after changing ESP-IDF versions:** run `unset IDF_PYTHON_ENV_PATH`, then `source ~/esp/esp-idf/export.sh`. The scripts already do this.
- **`build/ESP32_C_Template.bin not found`:** you renamed the project but not `BIN` in `run_flash.sh` (step 1).

The template is free and MIT-licensed. If a step doesn't work on your board or distribution, please [open an issue](https://github.com/vim4all/ESP32_C_Template/issues).
