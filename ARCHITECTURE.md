# Architecture

The maintained library lives in [src/Rinsen.IoT.OneWire](src/Rinsen.IoT.OneWire), packaged as LTRData.Rinsen.IoT.OneWire. See [README.md](README.md) for the public API.

The DS2482 factory creates a bridge using System.Device.I2c.I2cDevice. DS2482-100 has one 1-Wire channel; DS2482-800 has eight. Boolean factory overloads select bus 1 and derive the I²C address from AD pins; explicit overloads accept bus and address. The bridge coordinates channel operations and discovery and caches devices after the initial search.

IOneWireDevice implementations receive their channel and ROM address during initialization. Family-code registrations are shared across bridges and must occur before discovery. DS18B20 and DS18S20 use DS18X20Base for common operations and differ in temperature decoding. Invalid scratchpad data or CRC returns no valid temperature; transport failures can throw.

The factory owns and disposes internally created I2cDevice instances through the bridge; callers retain ownership of supplied I2cDevice objects. Await and serialize operations on each bridge, including conversion waits. The retained sample and test projects reflect earlier Windows IoT APIs and framework choices.
