# Installation and build

## Prerequisites

- An installed and configured Pico SDK and ARM toolchain.
- CMake, Python, and the dependencies required by the Pico SDK.
- For Pico W Classic, BTstack and CYW43 dependencies available in the Pico SDK.

The consuming project selects the board and initializes the Pico SDK. bt_kmn
does not require its own copy of the Pico SDK.

## Project integration

After importing and initializing the Pico SDK in your firmware CMake project:

```cmake
add_subdirectory(bluetooth_sdk)
target_link_libraries(my_firmware PRIVATE bt_kmn)
```

Adjust the `add_subdirectory` path to match your project. Classic sources and
libraries are added when `PICO_BOARD=pico_w`.

## BTstack configuration

For Pico W, the default configuration is in
`include/bt_kmn/btstack_config.h`. To use a custom configuration, specify the
directory containing `btstack_config.h`:

```bash
cmake -S . -B build \
  -DBT_KMN_BTSTACK_CONFIG_DIR=/path/to/config
```

Use a consistent configuration across the firmware's BTstack components.
Configuration changes may require a rebuild and validation of the stack.

## Examples

Set an **absolute** path to the Pico SDK:

```bash
export PICO_SDK_PATH=/absolute/path/to/pico-sdk
```

Pico W Bluetooth Classic:

```bash
cmake -S examples/picow_classic -B build/picow_classic \
  -DPICO_SDK_PATH="$PICO_SDK_PATH"
cmake --build build/picow_classic
```

The firmware is `build/picow_classic/bt_kmn_picow_classic_example.uf2`.

UART:

```bash
cmake -S examples/uart -B build/uart -DPICO_SDK_PATH="$PICO_SDK_PATH"
cmake --build build/uart
```

**Current status:** `examples/uart/main.c` still uses the old
`bluetooth_config_t` name; the current header declares `bt_kmn_uart_config_t`.
The example needs to be updated to build against the current API.

## Flashing

With the board in BOOTSEL mode, copy the `.uf2` to the mounted volume or use
`picotool`:

```bash
picotool load -x build/picow_classic/bt_kmn_picow_classic_example.uf2
```

The filename depends on the example. USB permissions and loading procedures
depend on the operating system and Pico SDK installation.
