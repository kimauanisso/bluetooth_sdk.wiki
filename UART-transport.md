# UART transport

The UART transport communicates with an **external Bluetooth module** that
provides a serial interface. Pairing is handled by the module, not by this SDK.

## Configuration

```c
#include "bt_kmn/uart.h"

static const bt_kmn_uart_config_t config = {
    .uart = uart0,
    .baudrate = 9600,
    .rx_pin = 13,
    .tx_pin = 12,
};

int main(void) {
    bt_kmn_uart_setup(config);

    while (true) {
        bt_kmn_uart_poll();
    }
}
```

Connect the module's TX to the configured Pico RX, and its RX to the Pico TX.
Check power, common ground, voltage levels, baud rate, and whether the selected
pins support the chosen UART instance.

`bt_kmn_uart_poll()` reads available bytes and dispatches complete messages.
Call it often enough for the incoming data rate: the SDK does not provide an
additional receive queue to compensate for slow handlers.

## Sending and AT commands

```c
bt_kmn_uart_send("message\n");
bt_kmn_uart_at_command("AT");
```

`bt_kmn_uart_send()` transmits the supplied string.
`bt_kmn_uart_at_command()` appends `\r\n`. AT syntax, speed, and configuration
mode depend on the module.

Setup registers UART as the SDK log destination. UART transmission and handlers
may block; avoid long-running handlers if other events need prompt attention.

The example in `examples/uart/` registers LED commands. See the configuration
type note in [[Installation and build|Installation-and-build]].
