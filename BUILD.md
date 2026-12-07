# Build and validation

Use the .NET 10 SDK from the repository root:

```sh
dotnet build src/Rinsen.IoT.OneWire/Rinsen.IoT.OneWire.csproj -c Debug -f net10.0
```

The current library targets net8.0, net9.0 and net10.0. Debug avoids automatic Release package generation; LocalNuGetPath sets the package output path. Build relevant targets directly rather than relying on historical UWP samples and the unaligned net7.0-windows10.0.17763.0 test project. Report any test project incompatibility rather than claiming a passing suite.

Validate ROM search, CRC, signed temperature conversion, address/channel selection and lifetime with controlled inputs where possible. Real hardware tests require a supported I²C backend, correct bridge/sensor wiring and permissions. Report bridge variant, sensors, OS/backend and actual results; do not claim universal platform or hardware support from compilation.
