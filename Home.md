# Welcome to the mame-pluton-zero wiki!

# HERE THERE BE DRAGONS!

## Target audience:
> Kernel developers with some familiarity with the hardware.
> You need to build MAME from source.
> You need to build your own kernel/monitor/whatever ROM image.

## Features:
* G65816 CPU
* MC6845 Video Controller (monochrome, 80x24)
* 6522 VIA (Port A is for main keyboard, Port B is free)
* MOS6551 ACIA (x2, with RS232 devices) (console, aux)
* AY-3-8910 sound chip

## Memory Map: (anticipates the Commander x16)
### Bank 00
* 0000 to 07FF: RAM Direct Page (Zero Page) etc
* 0800 to 0FFF: IO Area
* 1000 to EFFF: RAM
* F000 to FFFF: 4K Monitor ROM

### Bank 01
* 0000 to 7FFF: 32K NVRAM
* 8000 to 8FFF: 4K Video RAM
* 9000 to 9FFF: 4K CHARGEN RAM


