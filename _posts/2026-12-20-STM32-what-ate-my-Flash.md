---
title: "What ate my Flash? Reading an STM32 linker map, with real numbers"
date: 2026-12-20 03:30:00 +0200
categories: [programming]
tags: [stm32, embedded, c, gcc, newlib, linker]
description: Where the Flash of an STM32 firmware goes, measured on a real project. How to read arm-none-eabi-size, nm and the GNU ld map file, why one printf costs 3.5 KB and %f costs 13 KB more, and how to see it all as a treemap.
image:
  path: /assets/img/stm32-flash/vimcommander-memmap.webp
  alt: The Flash of an STM32G431 blinky as a treemap, in VimCommander's quick view
---


My [STM32 template](/posts/STM32-C-Template/) blinks two LEDs and prints one line to a serial port. Its Release build takes 11,584 bytes of Flash. That's not much on a 128 KB STM32G431, but who would guess that the line of text costs more Flash than all of my own code?

This post takes that firmware apart with the tools GCC already gives you: `arm-none-eabi-size`, `nm` and the linker map file. Then it measures what a few common lines of code cost, because a single `printf` with a float in it can triple the size of a small program.

Everything here comes from building [STM32_C_Template](https://github.com/vim4all/STM32_C_Template) with `./run_build.sh Release`, using Ubuntu's `arm-none-eabi-gcc` 10.3.1 and newlib-nano.

## 1. The totals: size and the linker's summary

The template links with `-Wl,--print-memory-usage`, so every build ends with a summary:

```text
Memory region         Used Size  Region Size  %age Used
             RAM:        1848 B        32 KB      5.64%
           FLASH:       11584 B       128 KB      8.84%
```

`arm-none-eabi-size` gives the same numbers split differently:

```text
   text    data     bss     dec     hex filename
  11472     112    1736   13320    3408 STM32_C_Template.elf
```

- **text** is code and constants. It lives in Flash.
- **data** is variables with a starting value. They live in RAM, but their starting values are stored in Flash and copied at reset, so they count twice.
- **bss** is variables that start at zero, plus the heap and stack the linker script reserves. RAM only.

So **Flash = text + data** (11,472 + 112 = 11,584) and **RAM = data + bss** (112 + 1,736 = 1,848). Of the 1,736 bytes of bss, 1,540 are the heap and stack reservation from the CubeMX linker script; only 196 are real variables.

## 2. The biggest pieces: nm

`nm --size-sort` lists every function and variable by size. The last lines are the largest:

```bash
arm-none-eabi-nm --size-sort -S --radix=d build/Release/STM32_C_Template.elf | tail -10
```

```text
134220436 00000276 T __sflush_r
134228016 00000284 T main
134219592 00000384 T setvbuf
134227304 00000416 T HAL_GPIO_Init
134217728 00000472 R g_pfnVectors
134226108 00000488 T HAL_RCC_ClockConfig
134226668 00000636 T HAL_RCCEx_PeriphCLKConfig
134223060 00000660 T UART_SetConfig
134218384 00000720 T __udivmoddi4
134224952 00001048 T HAL_RCC_OscConfig
```

The second column is the size in bytes. Clock setup (`HAL_RCC_*`) is the biggest, which is expected. Two names are surprising, though: `setvbuf`, a C library function, and `__udivmoddi4`, a 720-byte function I never called. The map file says where they come from.

## 3. Who pulled it in: the map file

The template links with `-Wl,-Map=STM32_C_Template.map`. The map is long (179 KB here), but its first section answers the most useful question: **why** is each library piece in the firmware? Each entry reads "this member was included because that file needed this symbol". Shortened:

```text
Archive member included to satisfy reference by file (symbol)

libg_nano.a(lib_a-puts.o)       main.c.obj (puts)
libg_nano.a(lib_a-setvbuf.o)    main.c.obj (setvbuf)
libg_nano.a(lib_a-findfp.o)     libg_nano.a(lib_a-puts.o) (__sinit)
libg_nano.a(lib_a-malloc.o)     libg_nano.a(lib_a-setvbuf.o) (malloc)
libg_nano.a(lib_a-nano-mallocr.o) libg_nano.a(lib_a-findfp.o) (_malloc_r)
libgcc.a(_aeabi_uldivmod.o)     stm32g4xx_hal_uart.c.obj (__aeabi_uldivmod)
libgcc.a(_udivmoddi4.o)         libgcc.a(_aeabi_ldivmod.o) (__udivmoddi4)
```

Two stories are in there.

**The C library's stdio.** `main.c` calls

```c
setvbuf(stdout, NULL, _IONBF, 0);  /* printf goes straight to USART2 */
printf("\r\nSTM32 C template: LED blink\r\n");
```

There's no `printf` in the list, though: the map says `puts`. GCC replaces a `printf` of a plain string that ends in `\n` with `puts`, which is smaller. But `puts` still brings the stdio machinery: `__sinit` sets up the `FILE` structures, which needs `malloc`, which needs `_sbrk`, and so on down the chain. `setvbuf` needs `malloc` and `free` as well. Most of the 3.8 KB of newlib-nano in this firmware is there for that one line of text.

**64-bit division in the UART driver.** `__udivmoddi4` is libgcc's 64-bit division; the Cortex-M4 can only divide 32-bit numbers in hardware. The HAL's `UART_SetConfig()` computes the baud rate register for the low-power UART with a `uint64_t` (the `UART_DIV_LPUART` macro). The template only uses USART2, but that branch is in the same function, decided at run time, so the 720 bytes come along anyway.

Adding up the map's sections by where they come from gives roughly:

| From | Flash |
|---|---:|
| ST HAL drivers | 5,188 B |
| newlib-nano (C library) | 3,848 B |
| My code and the CubeMX init code | 1,030 B |
| libgcc (the 64-bit division) | 772 B |
| Startup code and vector table | 554 B |
| C runtime start (crtbegin) | 136 B |

My own code is the third-smallest item.

## 4. What a line of code costs

To see the cost of formatted output, I added lines after the existing `printf` one at a time and rebuilt:

| Build | Flash | RAM |
|---|---:|---:|
| Template, Release (`-Os`) | 11,584 B | 1,848 B |
| Template, Debug (`-O0`) | 16,124 B | 1,848 B |
| + `printf("tick %lu\r\n", HAL_GetTick());` | 15,144 B | 1,848 B |
| + `printf("t = %.2f s\r\n", HAL_GetTick() / 1000.0f);` | 16,096 B | 1,848 B |
| + the linker flag `-u _printf_float` | 28,820 B | 2,208 B |
| The same, but full newlib instead of newlib-nano | 40,116 B | 4,264 B |

What the rows show:

- **The first real `printf` costs 3.5 KB.** A format string with `%lu` can't become `puts`, so the formatter itself gets linked.
- **`%f` silently prints nothing** without float support. newlib-nano leaves float formatting out unless you ask for it, so the line compiles and runs, and the number is just missing from the output. This one catches everyone once.
- **Float support costs 12.7 KB**: `-u _printf_float` links the float formatter and the double-precision math it needs. That's more than the whole program before it.
- **Full newlib costs another 11 KB of Flash and 2 KB of RAM.** Keep `--specs=nano.specs` unless you need something only the full library has.

## 5. What to do about it

- **Build Release with `-Os`** for anything that ships. Here it's 28% smaller than `-O0`.
- **Keep `-ffunction-sections -fdata-sections` and `-Wl,--gc-sections`**, so the linker can drop every function nobody calls. The template has them on; CubeMX projects usually do too.
- **Print integers, not floats.** Print `1234 mV` instead of `1.234 V`, or split a value into whole and fractional parts yourself. Add `-u _printf_float` only when you really need it, and know that it costs about 13 KB.
- **Check the map after adding a library or a HAL module.** The "Archive member included" section tells you exactly which call brought each piece in.

On a 128 KB part none of this is urgent. On a 32 KB part, float support in `printf` alone would take 40% of the chip.

## Seeing it as a picture

Reading the map by hand works, but a picture is quicker. My file manager [VimCommander](https://github.com/vim4all/VimCommander) shows a GNU ld or Keil `.map` (or an `.elf`) in its quick view as RAM and Flash bars plus a treemap of sections, object files and functions. This is the same firmware:

![VimCommander's quick view of STM32_C_Template.map: Flash 11.3 K of 128 K, with stm32g4xx_hal_rcc.c.obj and stm32g4xx_hal_uart.c.obj as the largest boxes](/assets/img/stm32-flash/vimcommander-memmap.webp)
_The HAL's clock and UART drivers are the two big boxes; libgcc's 64-bit division sits right next to them_

Click a box to zoom into it. Install it with `pipx install vimcommander` on Linux and macOS, or get the Windows zip from the [releases page](https://github.com/vim4all/VimCommander/releases/latest).

One caveat: writing this post, I found that VimCommander 0.4.1 also counts `.bss` and the heap and stack reservation as Flash, so for this project it shows 13.0 K instead of the linker's 11.3 K. The fix is on `main` and will be in the next release; until then, `pipx install git+https://github.com/vim4all/VimCommander.git` gets it.
