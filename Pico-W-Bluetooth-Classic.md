# Pico W Bluetooth Classic

The Classic transport uses the Pico W's integrated Bluetooth, BTstack, and an
RFCOMM/SPP service. It does not implement BLE/GATT. The current build adds this
transport when `PICO_BOARD` is exactly `pico_w`.

## Initialization

```c
#include "bt_kmn/picow_classic.h"
#include "pico/stdlib.h"

static const bt_kmn_picow_classic_config_t config = {
    .serviceName = "KMN bluetooth SDK",
    .pin = "1234",
};

int main(void) {
    stdio_init_all();
    bt_kmn_picow_classic_setup(config);

    while (true) {
        tight_loop_contents();
    }
}
```

Setup initializes CYW43 and configures the RFCOMM service. The name and PIN are
stored as pointers: their strings must remain valid while the transport is in
use. The current setup returns `void` and does not report `cyw43_arch_init()`
failures to the caller.

The complete example is in `examples/picow_classic/`. Its `LED_ON` and
`LED_OFF` commands control the Pico W LED through CYW43.

## Pairing

The transport configures legacy PIN pairing and BTstack security level
`LEVEL_2`. The example PIN `1234` is for demonstration only; choose credentials
appropriate to the environment. `LEVEL_2` requires encryption but does not
require man-in-the-middle (MITM) protection. Legacy pairing compatibility
depends on the client.

Provide a valid, NUL-terminated PIN string of no more than 16 bytes. The current
setup does not validate `NULL` or length; do not pass a null PIN. Already paired
devices may reuse keys without requesting the PIN again. When testing correct
and incorrect PINs, you may need to remove the previous pairing on both sides.

## Sending

```c
bt_kmn_picow_classic_send("Hello!\n");
```

Call the send function from the BTstack execution context. The message is copied
into a 512-byte queue and sent over RFCOMM in MTU-limited segments. If there is
no connection or the entire message does not fit, it is discarded. The function
returns `void`, so it does not confirm delivery to the client.

When the channel closes, the queue and command reader are reset. A request or
send failure leaves unsent bytes queued; there is no immediate automatic retry.
See [[Architecture and logging|Architecture-and-logging]].
