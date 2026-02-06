
# Topics and index to other wiki pages

## Getting started and essentials

- [Getting Started](Getting-Started.md) — build and setup overview.
- [Learn MicroPython](Learn-MicroPython.md) — language basics for MicroPython.
- [FAQ](FAQ.md) — common questions and quick answers.
- [Examples](Examples.md) — starter code snippets and demos.
- [Tips and Tricks](Tips-and-Tricks.md) — practical advice and shortcuts.
- [Differences](Differences.md) — CPython vs MicroPython differences.

## Development in MicroPython (MicroPython)
- [Developing on a Microcontroller](Developing-on-a-microcontroller.md) — workflow tips for on-device development.
<!-- 
 - mpremote mount . run file.py + repl
 - thonny 
 - vipderide 
 -->
- [Soft Reset](Soft-reset.md) — reset behavior and recovery.
- [VS Code](VS-Code.md) — VSCode editor setup tips.
- [Threads](Threads.md) — threading notes and status.
- [Standard Library Coverage](Standard-Library-Coverage.md) — module support matrix.
- [Collections Module](Collections-module.md) — status of collections types.
- [Viper Performance](Improving-performance-with-Viper-code.md) — speed up with Viper.
- [Floating Point Support](Floating-Point-Support.md) — float precision and tradeoffs.

## MicroPython Internals
- [Memory Manager](Memory-Manager.md) — GC and allocation internals.
## Hardware APIs and peripherals
- [Hardware API](Hardware-API.md) — design goals and principles.
- [Driver API Design Guidelines](Driver-API-Design-Guidelines.rest) — driver API guidance.

## Contributing to MicroPython
- [Adding Board Profiles](Adding-Board-Profiles.md) — how to add a new board profile.
- [New Port Development Guide](MicroPython-New-Port-Development-Guide.md) — porting 
- [Bundling and Deploying Code](Bundling-and-deploying-application-code-and-files.md) — firmware bundling notes.MicroPython.
- [Git Development Workflow](Micropython-Git-Development-Workflow.md) — rebase and workflow notes.
- [Contributor Guidelines](ContributorGuidelines.md) — contributing and code of conduct.



## Development of MicroPython; Build, flash, and tooling
- [Building MicroPython Binaries](Building-Micropython-Binaries.md) — output and layout.
- [Build Troubleshooting](Build-Troubleshooting.md) — common build issues.
<!-- 
- TODO: tools/ci.sh builds 
- TODO: MPBUILD 
-->
- [ESP32 Docker Build](Compiling-esp32-port-with-docker.md) — containerized build workflow.
- [Getting Started (STM)](Getting-Started-STM.md) — STM toolchain setup.
- [Getting Started (Ubuntu 16.04)](Getting-Started---Compiling-Micropython-for-Ubuntu-16.04.md) — legacy Linux build notes.
- [MicroPython on macOS](MicroPython-on-Mac-OSX.md) — build instructions for macOS.
- [Board Profile for RomFS](Board-profile-configuration-for-RomFS.md) — profile config notes.
- [LTO](LTO.md) — link-time optimization guidance.
- [MicroPython Configuration Macros](macros_micropy.md) — `MICROPY_*` macro reference.
- [MicroPython MP Macros](macros_mp.md) — `MP_*` macro reference.
- [Mboot Configuration Macros](macros_mboot.md) — `MBOOT_*` macro reference.
- [MIMXRT Configuration Macros](macros_mimxrt.md) — `MIMXRT_*` macro reference.
- [Pyboard Firmware Update](Pyboard-Firmware-Update.md) — flashing official firmware.

## Debugging, reliability, and security

- [ESP32 Debugging](ESP32-debugging.md) — debugging the ESP32 port.
- [Pyboard Debugging (ST-Link v2)](Programming-Debugging-the-Pyboard-using-ST‐Link-v2.md) — programming and debugging guide.
- [Symbolic Debugging for STM32](Symbolic-Debugging-for-STM32.md) — symbolic debug workflow.
- [Instrumenting with GPIOs](Instrumenting-code-using-GPIOs.md) — GPIO-based instrumentation.

- [Watchdogs and Crash Recovery](Watchdogs,-Crash-prevention,-Crash-recovery.md) — reliability techniques.
- [Securing a MicroPython System](Securing-a-MicroPython-System.md) — security guidance.

- [PPP on ESP32](PPP-on-ESP32.md) — USB-UART PPP setup.
  
## Libraries, ports, and deployment




## Community and meta




## Supported Boards 
Please refer to the [MicroPython download pages](https://micropython.org/download/) for the latest supported boards and firmware.

The below pages are retained for historical reference.

- [Boards Summary](Boards-Summary.md) — overview of supported boards.

### STM32 boards and hardware (historical)

- [Board: NUCLEO-F401RE](Board-NUCLEO-F401RE.md) — board profile notes.
- [Board: Nucleo-F767ZI](Board-Nucleo-F767ZI.md) — board profile notes.
- [Board: STM32F401 Discovery](Board-STM32F401-Discovery.md) — board profile notes.
- [Board: STM32F407 Discovery](Board-STM32F407-Discovery.md) — board profile notes.
- [Board: STM32F429](Board-STM32F429.md) — board profile notes.
- [Board: STM32F746 Discovery](Board-STM32F746-Discovery.md) — board profile notes.
- [Board: BLACK-F407VE](Board-BLACK-F407VE.md) — board profile notes.
- [Board: BLACK-F407ZE](Board-BLACK-F407ZE.md) — board profile notes.
- [Board: BLACK-F407ZG](Board-BLACK-F407ZG.md) — board profile notes.
- [Board: Olimex STM32-405STK](Board-Olimex-STM32-405STK.md) — board profile notes.
- [Board: Olimex STM32-E407](Board-Olimex-STM32-E407.md) — board profile notes.
- [Board: STM32F407VET6 Mini](Board-VCC-GND-STM32F407VET6-Mini.md) — board profile notes.
- [Board: HY-STM32F4xxCore144](HY-STM32F4xxCore144.md) — board profile notes.

### Other Boards and hardware (historical)

- [Board: FreeSOC](Board---FreeSOC.md) — board profile notes.
- [Board: Arduino Due](Board-Arduino-Due.md) — board profile notes.
- [Board: Crazyflie 2](Board-Crazyflie2.md) — board profile notes.
- [Board: Espruino Pico](Board-Espruino-Pico.md) — board profile notes.
- [Board: FEZ Cerb40 II](Board-FEZ-Cerb40-II.md) — board profile notes.
- [Board: FEZ Cerb40](Board-FEZ-Cerb40.md) — board profile notes.
- [Board: FEZ Lemur](Board-FEZ-Lemur.md) — board profile notes.
- [Board: G30HDR](Board-G30HDR.md) — board profile notes.
- [Board: HydraBus V1.0](Board-HydraBus-V1.0.md) — board profile notes.
- [Board: Netduino Plus 2](Board-NetduinoPlus2.md) — board profile notes.
- [Board: OpenMV](Board-OpenMV.md) — board profile notes.
- [Board: Teensy 3.1/3.5/3.6](Board-Teensy-3.1-3.5-3.6.md) — board profile notes.
- [Board: Tiva TM4C123G Launchpad](Board-Tiva-TM4C123G-Launchpad.md) — board profile notes.

## Board resources


## Outdated / legacy pages
- [Servos](Servos.md) — controlling hobby servos.
- [LCD Driver](LCD-driver.md) — notes on an LCD driver API.
- [STM32F405 Pinouts](STM32F405-pinouts.md) — pinout references.
- [Building st-flash](Building-st-flash.md) — flashing tool setup.
- [MicroPython vs eLua](MicroPythonVsELua.md) — comparative notes.
- [Cross Branch](CrossBranch.md) — cross branch overview.
- [Performance](Performance.md) — performance notes and benchmarks.
- [Projects Using MicroPython](ProjectsUsingMicroPython.md) — community project list.

## Timers and timebases (STM32 specific)
- [Timer Implementation](Timer-Implementation.md) — internal timer design notes.
- [Timer Capture Mode](Timer-capture-mode.md) — capture and compare setup.
- [Timer One Shot](Timer-one-shot.md) — one-shot configuration.
- [STM32 PWM Timers](PWM-Timers.md) — PWM timer usage.
- [STM32F405 Timer Triggering](STM32F405-Timer-Triggering.md) — trigger examples.
- [Timebase and Clock Sources](Timebase-calculation-and-Clock-sources.md) — clock source notes.