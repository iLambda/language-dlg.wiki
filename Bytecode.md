This section explains the structure of the DLG language bytecode.

* Information on file structure can be found [[here|Bytecode#Structure]]
* The list of opcodes is found [[here|Bytecode#Structure]]

# Bytecode generation

# Structure

A DLG language bytecode file (\*.dlp) has two main parts :
* a [[jump table|Bytecode#Jump tables]], containing all the information needed for **gotos** and **labels**, always ended by a `0xFF` byte (even when the table is empty; which means a DLP file will always have a ̀`0xFF` near its start, even if the jump table is empty)
* a [[program|Bytecode#Program]], containing all the core of the program, that is, all the data needed so that the interpreter can run the script.

## Jump tables

The jump table of a DLGP file contains all the information needed for **labels**. A label is composed of :
* a 32-bit integer representing the **scope depth** of the label, which is the depth of the *label* instruction in the program
* a 64-bit integer representing the **jump position**, that is the byte to jump to in the bytecode. It is indexed from the start of the file, not the end of the jump table (that is, a jump position of `0x0000000000000000` will represent the start of the file, and not the start of the program).

This implies that each **jump entry** has a length of 12 bytes.

Each label is stripped of the name it has been given in the script, and is replaced by an ID representing the offset at which the jump data is found in the jump table; meaning that :
```
position of nth jump entry = 12 * n
```

The jump table is separated from the program by a `0xFF`. There must always be a multiple of 12 bytes before the closing `0xFF`, or the jump table is ill-formed. An example of a jump table could be :
```
scope depth | jump position
____________________________________

01 00 00 00  0A 1F 10 00 00 00 00 00
03 00 00 00  11 3D AA 01 00 00 00 00
FF
```

## Program

# Opcodes

# Semantics and implementation
