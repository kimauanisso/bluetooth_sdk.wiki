# Architecture and logging

## Receive path

```text
UART or RFCOMM → command reader → dispatcher → application handler
```

The reader accumulates bytes through a terminator and discards oversized
messages. The dispatcher separates the name and parameter, finds the linker
section entry, and converts the parameter for the handler type.

Reader state and the log callback are global. The implementation is intended
for **one active transport at a time**: initializing another transport changes
the log destination and shares the reader state.

UART dispatch happens in `bt_kmn_uart_poll()`. Classic dispatch happens while
processing the RFCOMM packet. Handlers are synchronous; slow or blocking code
can delay data and event processing.

## Client-facing logs

When a complete message is received, the transport sends:

```text
[BT] Running command...
```

When a handler returns after successful dispatch:

```text
[BT] Command completed.
```

Malformed inputs, unknown commands, and rejected parameters produce `[ERROR]`
messages without a completion message. Logs share the channel with responses
sent by handlers; clients should handle them as separate lines.

The logger formats lines into a 128-byte buffer, including the NUL terminator.
Long messages may be truncated. On Classic, the queue may also discard an
entire message if there is no connection or insufficient space. Logs do not
confirm delivery.

The reader discards oversized commands without a specific error log.

## Classic output

The circular queue is static and holds 512 bytes. Bytes are sent in contiguous
segments limited by the MTU when BTstack emits `CAN_SEND_NOW`. The queue is
cleared on disconnect. For context and failure details, see
[[Pico W Bluetooth Classic|Pico-W-Bluetooth-Classic]].
