nMRTD is a .NET library that reads electronic travel documents (ePassports, electronic identity cards and the others that follow ICAO Doc 9303) with a PC/SC reader, and checks that they are genuine. It is a C# port of [JMRTD](https://jmrtd.org/). The [README](https://github.com/spallaro/nMRTD#readme) has the overview; this wiki is the guide.

It describes the latest version. What changed from one version to another is in the [release notes](https://github.com/spallaro/nMRTD/blob/main/RELEASENOTES.md).

## Quick start

```
dotnet add package nMRTD
```

```csharp
using nMRTD;
using nMRTD.Lds.Icao;
using nMRTD.SmartCards;

string readerName = PcscReaders.WaitForCard();
using var service = new PassportService(new PcscCardService(readerName),
    PassportService.NormalMaxTransceiveLength, PassportService.DefaultMaxBlocksize,
    isSfiEnabled: true, shouldCheckMac: true);
service.Open();

service.SendSelectApplet(false);
service.DoBAC(new BacKey("L898902C3", "740812", "120415"));

using Stream stream = service.GetInputStream(PassportService.EF_DG1, PassportService.DefaultMaxBlocksize);
MRZInfo mrz = new DG1File(stream).GetMRZInfo();
Console.WriteLine($"{mrz.GetSecondaryIdentifier()} {mrz.GetPrimaryIdentifier()}, {mrz.GetNationality()}");
```

This reads the data with Basic Access Control and checks nothing. A complete reading uses PACE where the document has it ([Access control](Access-control)) and then runs [Passive Authentication](Passive-Authentication) and [Chip Authentication](Chip-and-Active-Authentication).

## Guide

The examples assume the implicit usings of the .NET SDK and these:

```csharp
using nMRTD;
using nMRTD.Lds;
using nMRTD.Lds.Icao;
using nMRTD.SmartCards;
```

The others are shown where they are needed. In the examples `service` is an open `PassportService`, and `ReadFile` is the method in [Reading files](Reading-files). The document data shown is made up, or is the specimen of ICAO Doc 9303.

1. [Electronic documents](Electronic-documents): what is in the chip, and what each check proves.
2. [Readers and documents](Readers-and-documents): listing the readers, waiting for a document, opening it.
3. [Access control](Access-control): PACE and BAC, with the MRZ or the CAN.
4. [Reading files](Reading-files): the data groups, the ones that are absent, the files outside the passport application.
5. [The MRZ](The-MRZ): DG1, names, dates, other ways to get an `MRZInfo`.
6. [Images and biometrics](Images-and-biometrics): the face in DG2, the displayed images, fingerprints and irises.
7. [Other data groups](Other-data-groups): additional details, security information, persons to notify.
8. [Passive Authentication](Passive-Authentication): the hashes, the signature of EF.SOD, the country's certificate.
9. [Chip and Active Authentication](Chip-and-Active-Authentication): proving that the chip is not a copy.
10. [Terminal Authentication](Terminal-Authentication): CV certificates, and reading the fingerprints.
11. [Errors and untrusted data](Errors-and-untrusted-data): the exceptions, and what to do with each.
12. [Logging](Logging): following the protocols and the APDUs.
13. [Other channels and tests](Other-channels-and-tests): a document reached without PC/SC, or a simulated one.
14. [Platforms, AOT and trimming](Platforms,-AOT-and-trimming): the frameworks, the operating systems, Native AOT.

## More

* [API Reference](API-Reference): the main classes and their members, in tables.
* [Coming from JMRTD](Coming-from-JMRTD): what has another name, and what is different.
* [Command-line tool](Command-line-tool): `nMRTD.Cli`, which reads and checks a document.
* [Building and testing](Building-and-testing): the projects and the tests.

To report a security problem, see [SECURITY.md](https://github.com/spallaro/nMRTD/blob/main/SECURITY.md).
