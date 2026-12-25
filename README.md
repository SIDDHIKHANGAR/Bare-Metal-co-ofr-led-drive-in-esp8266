# Bare-Metal ESP8266 C Firmware Collection

Direct register-level C projects for the ESP8266 built with the official RTOS SDK under WSL2. Each folder targets hardware peripherals directly through memory-mapped registers rather than high-level drivers.

## 1. Folder Layout
Every project directory inside `/mnt/c/C_Projects` builds independently and follows the same layout:
- `CMakeLists.txt` — Top-level SDK build entry point.
- `main/CMakeLists.txt` — Component registration for `main.c`.
- `main/bm.h` — Low-level register macros, pin muxing, GPIO control, and delay routines.
- `main/bm_timer.h` — Hardware timer register definitions (used in timer and interrupt tasks).
- `main/bm_uart.h` — Custom UART0 routines (`bm_putc`, `bm_puts`, `bm_getc`, number printers, `mini_printf`).
- `main/main.c` — Firmware logic starting at `app_main()`.

## 2. Included Projects (21 Total)
- **GPIO & State Logic (6 projects):** Single and dual LED drivers, Morse SOS signaling, a 4-bit binary counter, a debounced finite-state-machine toggle switch, and base GPIO driver setup.
- **Timers & Interrupts (6 projects):** Blocking microsecond delays, a hardware stopwatch, periodic timer-interrupt blinking, multi-rate cooperative software timers, external pin ISRs, and a live button event logger.
- **UART & Serial Utilities (9 projects):** Register-level UART TX/RX, pointer-based string transmission, custom integer-to-ASCII conversion, a 32-bit hex register dumper, variadic `mini_printf`, a serial command-line parser, remote LED control, a frame receiver, and an internal TX-RX loopback integrity tester.

## 3. Connect USB Adapter to WSL2
Open an elevated Windows PowerShell terminal to forward your USB-to-serial bridge into Linux:
1. Run `usbipd list` to find the adapter's `BUSID`.
2. Run `usbipd bind --busid <BUSID>` (first time only).
3. Run `usbipd attach --wsl --busid <BUSID>`.
4. Confirm `/dev/ttyUSB0` appears in WSL2 using `ls -l /dev/ttyUSB*`.

## 4. Environment Setup (WSL2)
Load your Python virtual environment and export the SDK and Xtensa compiler paths:
```bash
source ~/esp/venv/bin/activate
export IDF_PATH=~/esp/ESP8266_RTOS_SDK
export PATH="PATH:HOME/esp/xtensa-lx106-elf/bin"
export CMAKE_POLICY_VERSION_MINIMUM=3.5
```

## 5. Compile, Flash & Monitor
Enter any project directory and build or flash over UART at 115200 baud:
```bash
cd /mnt/c/C_Projects/<project_folder>
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```
- Exit the built-in monitor with `Ctrl + ]`.
- Or use `picocom -b 115200 /dev/ttyUSB0` (exit via `Ctrl + A` followed by `Ctrl + X`).
