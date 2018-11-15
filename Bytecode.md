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



### Opcodes

Opcodes are the main bricks of the bytecode. They represent a command for the interpreter, and are usually bundled with additional data right after them (but not always).

Endianness of additional data is stored in little-endian.

#### Stack & environment management


| name | opcode  | additional data | effect | category |
| --- | --- | --- | --- | --- |
| MEM | 0x01 | ∅ | Copies the token from the top of the stack in memory  | Memory management |
| DUPL  | 0x02 | ∅  | Duplicate the token in memory and push it on the stack | Memory management |
| Deepen Scope  | 0x03 | ∅ | Deepens the scope. The variables declared after this statement will be only accessible in this scope level block | Stack management |
| Raise Scope  | 0x04 | ∅ | Raises the scope. The variables declared at the previous scope level will be destroyed | Stack management |

#### Control flow

| name | opcode  | additional data | effect |
|---|---|---|---|
| Skip if not | 0x10 | n=**int64** (8 bytes) | Pulls a token from the stack. If this is a boolean valued at `false`, skip *n* bytes of program |
| Skip | 0x11 | n=**int64** (8 bytes) | Skips *n* bytes of program |

#### Instructions

| name | opcode  | additional data | effect |
|---|---|---|---|
| Set | 0x20 | ∅ | Pulls an identifier, and a value from the stack, and bind the value to the identifier in the environment |
| Ifnset | 0x21 | ∅ | Pulls an identifier, and a value from the stack, and bind the value to the identifier in the environment if and only if the variable was never bound |
| Init | 0x22 | ∅ | Pulls an identifier, and a value from the stack, and bind the value to the identifier in the environment if and only if the variable was never bound. Fail if identifier was already bound |
| Message | 0x23 | f=**msg_flags** (1 byte) | Pulls a string value from the stack and display it |
| Wait | 0x24 | ∅ |  |
| Speed | 0x25 | ∅ |  |
| Invoke | 0x26 | n=**int32** the number of arguments |  |
| Send | 0x27 | ∅ |  |
| Choice | 0x28 | ∅ | Pulls an integer n from the stack representing the number of choices, pull n string values, and waits for user to push on the stack an integer value 0<=i<n representing the choice taken |
| Goto | 0x29 | n=**int32** (4 bytes) | Checks the jump table entry `n`, sets the scope to the associated depth and jump to the associated label position |
| Nop | 0x80 | ∅ | Does nothing |

When an instruction is reached, the data in the stack will be used as the parameters for it.
For instance, with the *set* instruction :

```
                  PROGBUF                                  STACK
_______________________________________________   __________________________
[0x90 0x06 0x00 0x00 0x00] 0x62 0x6E 0x00 0x20  ⊢  ∅
[0x62 0x6E 0x00] 0x20                           ⊢  Int(6)
[0x20]                                          ⊢  Id(local x) Int(6)
```

When `0x20` is reached, two tokens are pulled from the stack. If they are respectively an identifier and an int, they're used as parameters for the *set* instruction evaluated by the interpreter.

#### Identifiers

| name | opcode  | additional data | effect |
|---|---|---|---|
| Extern identifier | 0x60 | Null-terminated string representing identifier's name | An extern identifier |
| Global identifier | 0x61 | Null-terminated string representing identifier's name | A global identifier |
| Local identifier | 0x62 | Null-terminated string representing identifier's name | A local identifier |

When an identifier is reached, the bytes in the progbuf must be read until a 0x00 is encountered in order to have a string representing its name.
For instance, with a local identifier :

```
                  PROGBUF                                  STACK
_______________________________________________   __________________________
[0x62] 0x6E 0x00                                ⊢  ∅
[0x62] [0x6E 0x00]                              ⊢  ∅
∅                                               ⊢  Id(local {0x68})
∅                                               ⊢  Id(local "x")
```

#### Expressions

| name | opcode  | additional data | effect |
|---|---|---|---|
| Variable access | 0x8F | ∅ | Pulls an identifier from the stack, fetches the value from the variable environment and pushes it on the stack |
|---|---|---|---|---|---|
| Int literal | 0x90 | n=**int32** (4 bytes) | An int value |
| Float literal | 0x91 | f=**float** (4 bytes, IEEE-754 floating-point) | An float value |
| Bool literal | 0x92 | 0x00 if *false*, 0xFF if *true* | A boolean value |
| String literal | 0x93 | Null-terminated string | A string value |
| Enum literal | 0x94 | ∅ | ? |
| 2D vector literal | 0x95 | ∅ | Pulls two float x,y values from the stack, and build a 2D vector from them |
| 3D vector literal | 0x96 | ∅ | Pulls three float values x,y,z from the stack, and build a 3D vector from them |
|---|---|---|---|---|---|
| Inline  | 0x9F | ∅ | Pulls a value from the stack, turns it into a string, and pushes the result in the stack |
| Operator + | 0xA0 | 0x00 | Pulls two values from the stack, add them, and pushes the result in the stack |
| Operator - | 0xA0 | 0x01 | Pulls two values from the stack, subtract them, and pushes the result in the stack |
| Operator * | 0xA0 | 0x02 | Pulls two values from the stack, multiply them, and pushes the result in the stack |
| Operator / | 0xA0 | 0x03 | Pulls two values from the stack, divide them, and pushes the result in the stack |
| Operator && | 0xA0 | 0x04 | Pulls two boolean values from the stack, and them, and pushes the result in the stack |
| Operator \|\| | 0xA0 | 0x05 | Pulls two boolean values from the stack, or them, and pushes the result in the stack |
| Operator == | 0xA0 | 0x06 | Pulls two values from the stack, check for their equality, and pushes the boolean result in the stack |
| Operator != | 0xA0 | 0x07 | Pulls two values from the stack, check for their non-equality, and pushes the boolean result in the stack |
| Operator <= | 0xA0 | 0x08 | Pulls two numbers from the stack, compare them, and pushes the boolean result in the stack |
| Operator >= | 0xA0 | 0x09 | Pulls two numbers from the stack, compare them, and pushes the boolean result in the stack |
| Operator < | 0xA0 | 0x0A | Pulls two numbers from the stack, compare them, and pushes the boolean result in the stack |
| Operator > | 0xA0 | 0x0B | Pulls two numbers from the stack, compare them, and pushes the boolean result in the stack |
| Ternary condition | 0xA1 | ∅ | Pulls a boolean and two values of the same type from the stack, checks the boolean value, pushes the first one on the stack if true, else the second one  |
| Function call | 0xA2 | n=**int32** the number of arguments | For a function with n arguments, pull an external identifier, n values from the stack, and pushes the result value |
| Cast | 0xA3 | 1 byte representing the type to cast to (equal to the corresponding literal instruction between 0x90 and 0x96) | Pulls a value from the stack, converts it to type, and pushes it on the stack |
| Access | 0xA4 | ∅ | Pulls a value from the stack, and try to access one of its properties (usually x, y or z in case of vectors) |

#### Flags

There are different flags used in the additional data for some opcodes (for instance, in Message). Here is the list of the flags available.

##### Message options

| name | bit value  | flag value | effect |
|---|---|---|---|
| norush | 0 | 0x01 | Indicates that the user cannot fast-forward to end of message by pressing a key
| noack | 1 | 0x02 | Indicates that once displayed, the message will not wait for a keypress in order to read the next instruction
