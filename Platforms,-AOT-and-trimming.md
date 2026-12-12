The package targets .NET 10, 8 and 6, and .NET Framework 4.7.2 and 4.6.2. It depends on [BouncyCastle.Cryptography](https://www.nuget.org/packages/BouncyCastle.Cryptography) for the cryptography and on [PCSC](https://www.nuget.org/packages/PCSC) and [PCSC.Iso7816](https://www.nuget.org/packages/PCSC.Iso7816) for the readers.

## Operating systems

| System | PC/SC |
|--------|-------|
| Windows | Part of the system. |
| Linux | [PC/SC-lite](https://pcsclite.apdu.fr/), with the `pcscd` service running and the driver of the reader. |
| macOS | Part of the system. |

The documents in the [README](https://github.com/spallaro/nMRTD#tested-documents) were read on Windows. If you read one on Linux or macOS, an [issue](https://github.com/spallaro/nMRTD/issues) that says so is welcome.

PC/SC is not available on phones: there, a `CardService` of your own can use the NFC of the system (see [Other channels and tests](Other-channels-and-tests)).

## Native AOT and trimming

The library doesn't use reflection to find its types, and is marked as compatible with trimming and, for .NET 8 and 10, with Native AOT.

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
</PropertyGroup>
```

```
dotnet publish -c Release -f net10.0 -r win-x64
```

Publishing gives the warning IL2104 for the `PCSC` assembly, which is not marked for trimming; it works all the same. The [command-line tool](Command-line-tool) published this way has read real documents.

On Windows, Native AOT needs the C++ build tools of Visual Studio. If `vswhere.exe` is not found, use a Developer PowerShell.

## .NET Framework

The API is the same, with these differences:

* The package also depends on `System.Memory`, `Microsoft.Bcl.HashCode` and `Portable.System.DateTimeOnly`, which brings `DateOnly`.
* The constants and the static methods that on .NET are also on some interfaces, as obsolete members, are only on the classes `LDSFileTags`, `ImageInfoTypes`, `CBEFFBiometricTypes` and `FaceImageLandmarkCoordinatesCodec`.

Some examples in this guide use members of the base library that .NET Framework doesn't have, such as `Convert.ToHexString`, `CryptographicOperations` and `RandomNumberGenerator.GetBytes(int)`.

## Threads

Use a `PassportService` from one thread at a time: the chip answers one command at a time, and the order counts. Different documents on different readers can be read in parallel, each with its own service.

The methods are synchronous, and a complete reading takes several seconds. In an application with a user interface, run it in `Task.Run`.
