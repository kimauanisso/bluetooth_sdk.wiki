# bt_kmn

bt_kmn is a C SDK for Raspberry Pi Pico projects that receives commands over a
serial Bluetooth stream and dispatches them to application handlers.

It provides a transport for **external UART Bluetooth modules** and a
**Bluetooth Classic RFCOMM/SPP transport for Pico W**. BLE is not implemented.

## Contents

- [[Installation and build|Installation-and-build]]
- [[Commands and protocol|Commands-and-protocol]]
- [[UART transport|UART-transport]]
- [[Pico W Bluetooth Classic|Pico-W-Bluetooth-Classic]]
- [[Architecture and logging|Architecture-and-logging]]
- [[Development and testing|Development-and-testing]]
- [[Limitations and troubleshooting|Limitations-and-troubleshooting]]

These pages describe the current implementation. See the
[SDK repository](https://github.com/kimauanisso/bluetooth_sdk) for the latest
source and examples.
