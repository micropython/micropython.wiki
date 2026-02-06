
# Topics and index to other wiki pages

## Getting started and essentials

- [Getting Started](Getting-Started) — build and setup overview.
- [Learn MicroPython](Learn-MicroPython) — language basics for MicroPython.
- [FAQ](FAQ) — common questions and quick answers.
- [Examples](Examples) — starter code snippets and demos.
- [Tips and Tricks](Tips-and-Tricks) — practical advice and shortcuts.
- [Differences](Differences) — CPython vs MicroPython differences.

## Development in MicroPython (MicroPython)
- [Developing on a Microcontroller](Developing-on-a-microcontroller) — workflow tips for on-device development.
<!-- 
 - mpremote mount . run file.py + repl
 - thonny 
 - vipderide 
 -->
- [Soft Reset](Soft-reset) — reset behavior and recovery.
- [VS Code](VS-Code) — VSCode editor setup tips.
- [Threads](Threads) — threading notes and status.
- [Standard Library Coverage](Standard-Library-Coverage) — module support matrix.
- [Collections Module](Collections-module) — status of collections types.
- [Viper Performance](Improving-performance-with-Viper-code) — speed up with Viper.
- [Floating Point Support](Floating-Point-Support) — float precision and tradeoffs.

## MicroPython Internals
- [Memory Manager](Memory-Manager) — GC and allocation internals.
## Hardware APIs and peripherals
- [Hardware API](Hardware-API) — design goals and principles.
- [Driver API Design Guidelines](Driver-API-Design-Guidelines.rest) — driver API guidance.

## Contributing to MicroPython
- [Adding Board Profiles](Adding-Board-Profiles) — how to add a new board profile.
- [New Port Development Guide](MicroPython-New-Port-Development-Guide) — porting 
- [Bundling and Deploying Code](Bundling-and-deploying-application-code-and-files) — firmware bundling notes.MicroPython.
- [Git Development Workflow](Micropython-Git-Development-Workflow) — rebase and workflow notes.
- [Contributor Guidelines](ContributorGuidelines) — contributing and code of conduct.



## Development of MicroPython; Build, flash, and tooling
- [Building MicroPython Binaries](Building-Micropython-Binaries) — output and layout.
- [Build Troubleshooting](Build-Troubleshooting) — common build issues.
<!-- 
- TODO: tools/ci.sh builds 
- TODO: MPBUILD 
-->
- [ESP32 Docker Build](Compiling-esp32-port-with-docker) — containerized build workflow.
- [Getting Started (STM)](Getting-Started-STM) — STM toolchain setup.
- [Getting Started (Ubuntu 16.04)](Getting-Started---Compiling-Micropython-for-Ubuntu-16.04) — legacy Linux build notes.
- [MicroPython on macOS](MicroPython-on-Mac-OSX) — build instructions for macOS.
- [Board Profile for RomFS](Board-profile-configuration-for-RomFS) — profile config notes.
- [LTO](LTO) — link-time optimization guidance.
- [MicroPython Configuration Macros](macros_micropy) — `MICROPY_*` macro reference.
- [MicroPython MP Macros](macros_mp) — `MP_*` macro reference.
- [Mboot Configuration Macros](macros_mboot) — `MBOOT_*` macro reference.
- [MIMXRT Configuration Macros](macros_mimxrt) — `MIMXRT_*` macro reference.
- [Pyboard Firmware Update](Pyboard-Firmware-Update) — flashing official firmware.

## Debugging, reliability, and security

- [ESP32 Debugging](ESP32-debugging) — debugging the ESP32 port.
- [Pyboard Debugging (ST-Link v2)](Programming-Debugging-the-Pyboard-using-ST‐Link-v2) — programming and debugging guide.
- [Symbolic Debugging for STM32](Symbolic-Debugging-for-STM32) — symbolic debug workflow.
- [Instrumenting with GPIOs](Instrumenting-code-using-GPIOs) — GPIO-based instrumentation.

- [Watchdogs and Crash Recovery](Watchdogs,-Crash-prevention,-Crash-recovery) — reliability techniques.
- [Securing a MicroPython System](Securing-a-MicroPython-System) — security guidance.

- [PPP on ESP32](PPP-on-ESP32) — USB-UART PPP setup.
  
## Libraries, ports, and deployment




## Community and meta




## Supported Boards 
Please refer to the [MicroPython download pages](https://micropython.org/download/) for the latest supported boards and firmware.

The below pages are retained for historical reference.

- [Boards Summary](Boards-Summary) — overview of supported boards.

### STM32 boards and hardware (historical)

- [Board: NUCLEO-F401RE](Board-NUCLEO-F401RE) — board profile notes.
- [Board: Nucleo-F767ZI](Board-Nucleo-F767ZI) — board profile notes.
- [Board: STM32F401 Discovery](Board-STM32F401-Discovery) — board profile notes.
- [Board: STM32F407 Discovery](Board-STM32F407-Discovery) — board profile notes.
- [Board: STM32F429](Board-STM32F429) — board profile notes.
- [Board: STM32F746 Discovery](Board-STM32F746-Discovery) — board profile notes.
- [Board: BLACK-F407VE](Board-BLACK-F407VE) — board profile notes.
- [Board: BLACK-F407ZE](Board-BLACK-F407ZE) — board profile notes.
- [Board: BLACK-F407ZG](Board-BLACK-F407ZG) — board profile notes.
- [Board: Olimex STM32-405STK](Board-Olimex-STM32-405STK) — board profile notes.
- [Board: Olimex STM32-E407](Board-Olimex-STM32-E407) — board profile notes.
- [Board: STM32F407VET6 Mini](Board-VCC-GND-STM32F407VET6-Mini) — board profile notes.
- [Board: HY-STM32F4xxCore144](HY-STM32F4xxCore144) — board profile notes.

### Other Boards and hardware (historical)

- [Board: FreeSOC](Board---FreeSOC) — board profile notes.
- [Board: Arduino Due](Board-Arduino-Due) — board profile notes.
- [Board: Crazyflie 2](Board-Crazyflie2) — board profile notes.
- [Board: Espruino Pico](Board-Espruino-Pico) — board profile notes.
- [Board: FEZ Cerb40 II](Board-FEZ-Cerb40-II) — board profile notes.
- [Board: FEZ Cerb40](Board-FEZ-Cerb40) — board profile notes.
- [Board: FEZ Lemur](Board-FEZ-Lemur) — board profile notes.
- [Board: G30HDR](Board-G30HDR) — board profile notes.
- [Board: HydraBus V1.0](Board-HydraBus-V1.0) — board profile notes.
- [Board: Netduino Plus 2](Board-NetduinoPlus2) — board profile notes.
- [Board: OpenMV](Board-OpenMV) — board profile notes.
- [Board: Teensy 3.1/3.5/3.6](Board-Teensy-3.1-3.5-3.6) — board profile notes.
- [Board: Tiva TM4C123G Launchpad](Board-Tiva-TM4C123G-Launchpad) — board profile notes.

## Board resources


## Outdated / legacy pages
- [Servos](Servos) — controlling hobby servos.
- [LCD Driver](LCD-driver) — notes on an LCD driver API.
- [STM32F405 Pinouts](STM32F405-pinouts) — pinout references.
- [Building st-flash](Building-st-flash) — flashing tool setup.
- [MicroPython vs eLua](MicroPythonVsELua) — comparative notes.
- [Cross Branch](CrossBranch) — cross branch overview.
- [Performance](Performance) — performance notes and benchmarks.
- [Projects Using MicroPython](ProjectsUsingMicroPython) — community project list.

## Timers and timebases (STM32 specific)
- [Timer Implementation](Timer-Implementation) — internal timer design notes.
- [Timer Capture Mode](Timer-capture-mode) — capture and compare setup.
- [Timer One Shot](Timer-one-shot) — one-shot configuration.
- [STM32 PWM Timers](PWM-Timers) — PWM timer usage.
- [STM32F405 Timer Triggering](STM32F405-Timer-Triggering) — trigger examples.
- [Timebase and Clock Sources](Timebase-calculation-and-Clock-sources) — clock source notes.