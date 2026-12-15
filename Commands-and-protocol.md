# Commands and protocol

The transport receives characters; the command reader dispatches a complete
message when it encounters `\n`, `\r`, or `\0`. Empty terminators are ignored,
so `\r\n` does not dispatch a command twice.

```text
LED_ON\n
SPEED=100\n
NAME=robot\n
```

- Names are case-sensitive.
- The first `=` separates the name and parameter; additional ones are preserved.
- Messages can contain up to 127 characters, excluding the terminator.
- Longer messages are discarded through the next terminator without dispatch.
- Partial messages may arrive across separate blocks.

## Register handlers

Include `bt_kmn/commands.h` and declare commands at file scope:

```c
#include "bt_kmn/commands.h"

static void start(void) { /* start */ }
static void speed(int value) { /* use value */ }
static void enabled(bool value) { /* use value */ }
static void name(const char *value) { /* use value */ }

BT_COMMAND_VOID(START, start)
BT_COMMAND_INT(SPEED, speed)
BT_COMMAND_BOOL(ENABLE, enabled)
BT_COMMAND_STRING(NAME, name)
```

| Macro | Signature | Example input |
|---|---|---|
| `BT_COMMAND_VOID` | `void handler(void)` | `START` |
| `BT_COMMAND_INT` | `void handler(int)` | `SPEED=-10` |
| `BT_COMMAND_FLOAT` | `void handler(float)` | `GAIN=1.5` |
| `BT_COMMAND_BOOL` | `void handler(bool)` | `ENABLE=true` |
| `BT_COMMAND_STRING` | `void handler(const char *)` | `NAME=robot` |

`BT_COMMAND` aliases `BT_COMMAND_STRING`. String parameters point into the
receive buffer and must be copied if needed after the handler returns.

## Parameter rules

- Void commands reject any `=`, including `START=`.
- Other types require `=`; string handlers accept an empty value (`NAME=`).
- Boolean handlers accept only lowercase `true` and `false`.
- Integers and floats reject empty input, failed conversions, and trailing
  characters. Complete numeric range validation is not implemented; handlers
  must also check limits appropriate to the device.

## Static registration

The macros place records in a linker section. Commands can be declared in
different modules without a central list; dispatch performs a linear search at
runtime. Registration does not use dynamic allocation.

Source files containing registrations must be included in the firmware. When
they are in static libraries, the linker may not extract objects containing only
registrations. The mechanism depends on toolchain support for section attributes
and boundary symbols; see [[Limitations and troubleshooting|Limitations-and-troubleshooting]].
