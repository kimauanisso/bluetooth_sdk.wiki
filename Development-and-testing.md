# Development and testing

## Host tests

The CMake/CTest suite runs without a Pico SDK or hardware:

```bash
./scripts/run-tests.sh
```

The script configures `build/tests`, builds, and runs CTest. To filter a group or
scenario:

```bash
ctest --test-dir build/tests -R command_dispatcher --output-on-failure
```

Tests cover the command reader, dispatcher, and transmit buffer. Dispatcher
scenarios use handlers registered across different files. Host tests do not
replace board validation of UART, BTstack, timing, pairing, or RFCOMM delivery.

## Formatting

With `clang-format` installed:

```bash
./scripts/check-formatting.sh
./scripts/fix-formatting.sh
```

The first command reports formatting issues; the second modifies files. Both
include tracked and untracked C/C++ files that are not ignored by Git. Review
local changes before running the fixer.

GitHub Actions runs formatting checks and host tests. A Pico W example build is
not currently part of that CI.

## Hardware tests

For UART, test configuration, wiring, fragmented input, and consecutive
commands. For Pico W Classic, test pairing, reconnection, bursts of commands,
queue saturation, and messages larger than one RFCOMM packet. Check that logs
and responses arrive in the expected order.

## Wiki

The GitHub wiki is a separate Git repository. Wiki commits are not SDK commits;
review and publish pages from the wiki clone itself.
