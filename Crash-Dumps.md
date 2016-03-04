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
| 1      | Syscall               | SYSCALL instruction encountered (esp-open-rtos does not use syscalls or have a syscall handler, so this is an error) |
| 2      | InstructionFetchError | Attempt to execute instructions from an illegal address, or read error when fetching instruction |
| 3      | LoadStoreError        | Attempt to read/write memory in a manner not supported by the hardware (for example, trying to read/write a byte to a memory area that only supports word accesses) |
| 4      | Level1Interrupt       | (This is normal and should never generate a crash dump)     |
| 5      | _(reserved/unused)_   | _(Not used by ESP8266 hardware.  Should never occur.)_      |
| 6      | IntegerDivideByZero   | CPU tried to divide by zero.                                |
| 7..8   | _(reserved/unused)_   | _(Not used by ESP8266 hardware.  Should never occur.)_      |
| 9      | LoadStoreAlignment    | Attempt to read/write memory with an unaligned address (for example, trying to read/write a 32-bit word at an address that is not a multiple of 4) |
| 10..19 | _(reserved/unused)_   | _(Not used by ESP8266 hardware.  Should never occur.)_      |
| 20     | InstFetchProhibited   | CPU tried to execute code from a memory region which is not valid for code |
| 21..27 | _(reserved/unused)_   | _(Not used by ESP8266 hardware.  Should never occur.)_      |
| 28     | LoadProhibited        | CPU tried to load memory from a region which is protected against reads |
| 29     | StoreProhibited       | CPU tried to store memory from a region which is protected against writes |


# EPCx

The program counter (PC) is the register in a CPU that points to the currently executing instruction.

EPCx gives the PC register address at different exception levels, which is the program addresses that were in use when the CPU encountered the exception:

```
epc1=0x40221970
epc2=0x00000000
epc3=0x00000000
```

EPC1 is the saved PC address that was in use when the exception occured, assuming it caused an exception at the normal level (level 1). This is *almost always* the PC address to use when debugging a crash dump.

EPC2 is used to save the current PC address when a debugger halted execution. If you're not using a debugger then you can expect it to be 0.

EPC3 is the saved PC from the last time the CPU jumped to the NMI (Non Maskable Interrupt) vector. If the crash occurred outside of the NMI exception handler (which is the usual case) then you can completely ignore this address. It can be informative sometimes as it shows you the place where the CPU was running, the last time an NMI occured.


# Finding source code

The `addrsource` tool in the `utils/` directory of esp-open-rtos will give you details about a crashing PC address.

If you are running `addrsource` from your app directory (i.e. the directory that has `build` and `firmware` subdirectories), you can just give it the EPC1 address as the only argument:

`addrsource 0x40221970`

If the current directory is somewhere else, you will need to also tell it where to find the ELF binary (.out file in the build directory) to use:

`addrsource 0x40221970 myprogram/build/myprogram.out`

The `addrsource` tool prints the line number, source function body, and disassembly for the exception address.

# Just line numbers

If all you need is the filename and line number, the `xtensa-lx106-elf-addr2line` tool (provided as part of the cross-compiler suite from esp-open-sdk) is a simpler tool that just prints the source code line numbers based on provided addresses.

Launch addr2line with the path to the ELF binary:

```
xtensa-lx106-elf-addr2line -e build/program.out
```

Then type/paste in the addresses:

```
$ xtensa-lx106-elf-addr2line -e build/program.out
0x40221970
/path/to/program.c:76
```


# excvaddr

EXCVADDR is the memory address the caused the exception, if there was one. If you get LoadStore, LoadProhibited or StoreProhibited exception cause then look at the excvaddr to see what load/store address caused the exception:

```
excvaddr=0x00000000
```

For example, reading from a NULL pointer causes a LoadProhibited exception (28) with EXCVADDR=0. Writing to a NULL pointer causes a StoreProhibited exception (29) with EXCVADDR=0 (writing to a NULL pointer is what caused the example fatal exception at the top of the page).

(Note that the entire region from 0x00000000 to 0x20000000 in the ESP8266 is protected against both reads and writes.  This means that reading/writing to anywhere in that address range will generate an exception (a handy side-effect of this is that, as mentioned, NULL pointer accesses fall in this range, and thus generate exceptions)

# Exceptions that get handled

Some regions (Instruction RAM & mapped SPI flash) in the ESP8266 address space require 4 byte aligned word reads and writes. Unaligned or short reads/writes will raise LoadStoreError exceptions.

esp-open-rtos includes a LoadStoreError handler (in core/exception_vectors.S) which will automatically "fix" unaligned or non-word reads by replacing them with the necessary aligned word reads. This lets you store string constants and other data in flash memory ("irom") and then read them character by character as if they were in RAM.

esp-open-rtos does not fix LoadStoreErrors caused by unaligned stores to these address spaces.
