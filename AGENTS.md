# OneWire agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This is a maintained LTRData modernization of Rinsen/OneWire.

- Preserve the DS2482 I²C bridge abstraction; this is not Linux w1 sysfs or direct GPIO bit-banging. Keep portable System.Device.Gpio/I2cDevice integration and existing API/package compatibility.
- Respect bridge variants, channel selection, ROM discovery, family-code registration, scratchpad CRC, temperature conversion and nullable failure semantics. Do not treat invalid readings as valid zero.
- Serialize operations on a bridge. Async conversion waits do not make concurrent bus access safe. Preserve I2cDevice ownership differences between factory overloads and disposal behavior.
- Historical UWP samples and outdated test targets are not proof of current build/runtime support. Prefer current library builds; do not silently modernize unrelated samples or tests.
- Preserve MIT and upstream attribution. Follow code style, document new public APIs and avoid compiler warnings/nullability inconsistencies. Use synthetic protocol cases and only authorized real hardware; report actual verification and limitations.
