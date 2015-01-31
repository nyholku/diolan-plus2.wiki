## Compiling under a different OS or with different toolchain

Out of the box the build should work with MPLAB X under Mac OS X.

To change that you need edit the [Makefile](https://github.com/nyholku/diolan-plus2/blob/master/src/Makefile).

In the `Makefile` you'll find these definitions:

```
ASM      = /Applications/microchip/mplabx/mpasmx/mpasmx
LINK     = /Applications/microchip/mplabx/mpasmx/mplink
MP2HEX   = /Applications/microchip/mplabx/mpasmx/mp2hex
…
ASMFLAGS = -DPROCESSOR_HEADER="p$(PROCESSOR).inc"
```

To compile the code in Linux with `gputils` you need to change that to something like:
```
ASM      = gpasm
LINK     = gplink
ASMFLAGS = --mpasm-compatible 
```

Note that above is not complete (for compiling with gputils) and has not been tested.

Also note that `gputils-1.4.0-1` chokes on the source code as-it-is. This is because of an empty debug macro definitions (look for `UD_`) in file [boot.inc] (https://github.com/nyholku/diolan-plus2/blob/master/src/boot.inc). This has been since fixed in the `gputils`, see [#276 Empty macros cause segfaults with gputils-1.4.0-1](https://sourceforge.net/p/gputils/bugs/276/). You can either try the bug fixed version of `gputils` or remove those macros from the code.

## Porting to a different device/processor

To use different device you need to modify the processor definition in the `Makefile`

```
PROCESSOR	= 18f4550
```

## Using a different crystal frequency

You will need to change the CONFIG definitions in the bootloader because the bootloader and your application code (need to) share the same CONFIG settings and what ever CONFIG setting you have in your application code needs to be moved to the bootloader code and the bootloader compiled with those settings.

Obviously the most important settings are those related to the USB engine in the chip. Those need be set to be to generate the internal 48 MHz USB clock with the crystal you are using.

Also pay attention to the the 'code protection' settings in the CONFIG registers if you copy your settings from the application project to the bootloader, they need to be turned ON if you want to prevent anyone from reading back your application code from the device.

Refer to the datasheet of your chosen device.

The CONFIG register contents are defined in [boot.asm](https://github.com/nyholku/diolan-plus2/blob/master/src/boot.asm) -file.

