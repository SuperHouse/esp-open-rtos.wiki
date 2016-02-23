# Crash Dumps

When the ESP8266 CPU encounters a fatal exception, esp-open-rtos outputs a crash dump like this:

```
Fatal exception (29):
epc1=0x40221970
epc2=0x00000000
epc3=0x00000000
excvaddr=0x00000000
depc=0x00000000
excsave1=0x40221968
```

The crash dump code is located in core/app_main.c

# Exception Cause

The number in parentheses (ie `(29)` in the example above) is an Xtensa exception cause number:

| Number | Cause                 | Reason                                                      |
| ------ | --------------------- | ----------------------------------------------------------- |
| 0      | IllegalInstruction    | Illegal instruction was executed.                           |
| 1      | Syscall               |                                                             |
| 2      | InstructionFetchError |                                                             |
| 3      | LoadStoreError        | CPU failed to load/store memory (unaligned operation, etc.) |
| 4      | Level1Interrupt       |                                                             |
| 6      | IntegerDivideByZero   | CPU tried to divide by zero.                                |
| 28     | LoadProhibited        | CPU tried to load memory outside of valid address space.    |
| 29     | StoreProhibited       | CPU tried to store memory outside of valid address space.   |


# EPCx

EPCx gives the program counter (PC) register address at different exception levels, which is the program addresses that were in use when the CPU encountered the exception:

```
epc1=0x40221970
epc2=0x00000000
epc3=0x00000000
```

EPC1 is the normal running exception level, and is usually the PC address to use when debugging the crash dump.

EPC2 is used when a debugger is in use, and otherwise you can expect it to be 0.

EPC3 is the NMI (Non Maskable Interrupt) exception level. If the exception occurred outside of the NMI exception handler, this address will be the return address from the NMI and you can ignore it.


# Finding source code

The `addr2line` tool allows you look up source code lines based on crash dump PC addresses. If you take the EPC1 register address and paste it into the addr2line tool, it will print the source code line corresponding to that PC address.

Launch addr2line and pass in the filename of the ELF binary for your program ('.out' file in the build directory):

```
xtensa-lx106-elf-addr2line -e build/program.out
```

Then type/paste in the addresses:

```
$ xtensa-lx106-elf-addr2line -e build/program.out 
0x40221970
/path/to/program.c:76
```

... to get even more details, you can use the `addrsource` tool in the `utils/` directory of esp-open-rtos:

`addrsource 0x40221970 build/program.out`

The `addrsource` tool prints the line number, source function body, and disassembly for the exception address.

# excvaddr

EXCVADDR is the memory address the caused the exception, if there was one. If you get LoadStore, LoadProhibited or StoreProhibited exception cause then look at the excvaddr to see what load/store address caused the exception:

```
excvaddr=0x00000000
```

For example, reading from a NULL pointer causes a LoadProhibited exception (28) with EXCVADDR=0. Writing to a NULL pointer causes a StoreProhibited exception (29) with EXCVADDR=0 (writing to a NULL pointer is what caused the example fatal exception at the top of the page).

# Exceptions that get handled

Some regions (Instruction RAM & mapped SPI flash) in the ESP8266 address space require 4 byte aligned word reads and writes. Unaligned or short reads/writes will raise LoadStoreError exceptions.

esp-open-rtos includes a LoadStoreError handler which will automatically "fix" unaligned or non-word reads by replacing them with the necessary aligned word reads. This lets you store string constants and other data in flash memory ("iram") and then read them character by character as if they were in RAM.

esp-open-rtos does not fix LoadStoreErrors caused by unaligned stores to these address spaces.

