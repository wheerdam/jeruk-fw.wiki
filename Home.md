![JERUK Board](http://wmulia.org/plp/jeruk/jeruk-photo-1.jpg)

Refer to http://wmulia.org/plp/jeruk for general overview of the board, principles of operations, I/O organization, and program loading routines.

This document describes the organization of the JERUK board default bootloader. The bootloader provides the following functions for users / programmers of the board:
  * A terminal interface through UART1 to support interactive commands
  * Terminal I/O routines (ASCII conversions, UART1 functions)
  * Other I/O interface, built-in and expansion I/O (switches, LEDs, UART2, SPI, I2C, analog inputs, edge interrupt)
  * Program loading (RAM and Flash)
  * Program execution / hand-off routines
  * PLP CPU on-chip emulation

## Development Environment

The firmware can be compiled with the Microchip [xc32 compiler](http://www.microchip.com/pagehandler/en_us/devtools/mplabxc/ ). Efforts to support completely open source toolchain will be greatly appreciated! (e.g. pure GCC compiler). Something to do: port jeruk-fw so it will compile with something like [this](http://wise-ware.org/wiki/index.php?n=Pic32.GccPic32).

[MPLAB X](http://www.microchip.com/pagehandler/en-us/family/mplabx/home.html) can be used as an IDE to develop the firmware.

PIC32MX270F256B requires at least MPLAB X 2.20 and XC32 1.32

## Firmware Functions and Code Organization

### main.c ###
`main.c` is the main source code and it contains calls to initialization routines and [the command input processor](Terminal Input Processor). All board-specific initialization should be placed inside the `jeruk_init()` routine. `main.c` will call I/O-specific init routines from an external source code as more I/O functions are added. `main.c` currently only calls UART1 and UART2 initialization routines that reside in `wio.c`. Check out [the input processor page](Terminal Input Processor) to see how to support new terminal commands.

### wio.c ###
`wio.c` contains [terminal I/O routines](Terminal IO) such as reading/writing from/to the UART ports, some string routines, and parsing ASCII inputs into their literal values and vice versa. This file also contains [routines for UART2](UART2 Routines).

### proccfg.h ###
`proccfg.h` header contains processor-specific configuration such as fuse bits (DEVCFGx bits) and other constants pertinent to the board.

### wloader.c ###
`wloader.c` contains the [wload RAM loader](http://wmulia.org/plp/jeruk/#wload) routine.

### plpemu.c ###
`plpemu.c` contains the PLP CPU emulator code and the fload loader routine.

### envy.c ###
`envy.c` contains the non-volatile memory loader ([envy](NVLoader)).

### misc.c ###
Miscellaneous functions.

### Adding Functions ###
To add routines to support a new I/O module or expansion board, please create new source code and header and keep `main.c` clean of I/O code. For example, if we ever decide to finally add USB support, we may want to create `jusb.c` or `jusb.h` for this purpose.