# Issues you might run into, and how to fix them

> Note: Arranged as subheadings: H2: situation, H3: keywords to match output from your console

## When compiling micropython firmware for ESP8266

### Build Failure: firmware / region `irom0_0_seg` overflowed

    LINK build/firmware.elf
    xtensa-lx106-elf-ld: build/firmware.elf section `.irom0.text' will not fit in region `irom0_0_seg'
    xtensa-lx106-elf-ld: region `irom0_0_seg' overflowed by 8088 bytes
    make: *** [build/firmware.elf] Error 1
    Build failure

#### What does it mean

You might face this issue if the `micropython/esp8266/modules/` directory contains many/large python libraries that are being compiled into the firmware. The `irom` region has limited space allocated to it, and the extra modules are causing the compiled code to be larger than the limit, causing the build failure.

#### How to fix

  * Reduce the number of files in `modules/`
    * Move some files from `modules/` to `micropython/esp8266/scripts/`
    * Remove unused files (keep them as backup in another directory)
  * Reduce built-in modules, if you are not using them. 
    * Example: in `micropython/esp8266/Makefile`, change `MICROPY_PY_BTREE = 0`

#### Reference:

  * https://github.com/micropython/micropython/issues/2700
