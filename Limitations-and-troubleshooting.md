# Limitations and troubleshooting

## Current limitations

- Reader state and log destination are shared: use one active transport at a
  time.
- Classic setup does not report CYW43 initialization failures or validate the
  supplied PIN. Pairing uses a legacy PIN; the example PIN is not suitable for
  production.
- Numeric conversion rejects empty input and trailing characters but does not
  fully check `int` range or `ERANGE`, NaN, or infinity for floats. Validate
  safety-relevant ranges in handlers.
- The logger may truncate long messages; the Classic transport may discard
  messages when disconnected or when the queue lacks space.
- Handlers are synchronous. Blocking handlers can delay UART reception or
  Bluetooth Classic event processing.
- Classic transmission depends on BTstack events and execution context; host
  tests do not validate the real stack or hardware delivery.
- Public macro compatibility with C++ standards and toolchains must be
  validated before being assumed.

## Command not recognized

1. Check the name and capitalization.
2. Confirm that the command source file was compiled and linked into firmware.
3. For commands in static libraries, verify that objects containing only
   registrations were extracted by the linker.
4. Check that the transport received a message terminated by `\n`, `\r`, or
   `\0`.

A linker map or tools such as `nm` can help inspect `BT_COMMANDS` and its
boundaries. The project explicitly aligns its records, but validate the layout
when changing toolchain or linker script.

## Client cannot discover or connect to Pico W

Check that the firmware targets `pico_w`, has initialized, and that the client
supports Bluetooth Classic RFCOMM/SPP and legacy PIN pairing. A BLE-only client
is insufficient. To test another PIN, remove old pairings where necessary and
reconnect.

## USB serial port does not appear

USB serial diagnostics are separate from the Bluetooth connection. Verify USB
stdio is enabled and the cable supports data. On Linux:

```bash
sudo dmesg -w
ls /dev/ttyACM*
```

USB enumeration failures can have different causes, including cable, port,
power, or firmware. BOOTSEL mode and a minimal firmware can help isolate them.

## Editor cannot find SDK headers

Generate a compilation database for the configuration you are editing:

```bash
cmake -S examples/picow_classic -B build/picow \
  -DPICO_SDK_PATH=/absolute/path/to/pico-sdk \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

Configure the language server to read `build/picow/compile_commands.json` or
make it available at the repository root according to your editor setup. A
database for another board may not include the Pico W transport.
