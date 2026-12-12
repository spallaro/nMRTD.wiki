After [access control](Access-control) the files are read by identifier. `GetInputStream` gives a stream that sends the commands to the chip as it is read:

```csharp
using Stream stream = service.GetInputStream(PassportService.EF_DG1, PassportService.DefaultMaxBlocksize);
var dg1 = new DG1File(stream);
```

The constants are `EF_COM`, `EF_SOD` and `EF_DG1` to `EF_DG16`.

## Keeping the bytes

[Passive Authentication](Passive-Authentication) needs the exact bytes of each data group, so it is better to read them into an array and to parse that. This is the method used in the other pages:

```csharp
static byte[]? ReadFile(PassportService service, short fid)
{
    try
    {
        using Stream stream = service.GetInputStream(fid, PassportService.DefaultMaxBlocksize);
        using var buffer = new MemoryStream();
        stream.CopyTo(buffer);
        return buffer.ToArray();
    }
    catch (CardServiceException e) when (e.Sw is 0x6A82 or 0x6982)
    {
        return null;
    }
}
```

It returns `null` for a file that the document doesn't have (`6A82`) or that can't be read without other rights (`6982`, for example DG3). Every other error must not be taken for an absent file: the document may have been moved, or somebody may be altering the exchange. If a document answers another status word for a file it doesn't have, add it to the list. An error in the middle of a file is an `IOException`, with the `CardServiceException` inside.

Reading is slow compared with the rest: the face takes from one to several seconds.

## Which data groups there are

EF.SOD has a hash for each data group of the document, so it is also the list of them:

```csharp
var files = new Dictionary<int, byte[]>();
var sod = new SODFile(new MemoryStream(ReadFile(service, PassportService.EF_SOD)!));
foreach (int number in LDSFileUtil.GetDataGroupNumbers(sod))
{
    if (ReadFile(service, LDSFileUtil.LookupFIDByDataGroupNumber(number)) is { } bytes)
    {
        files[number] = bytes;
    }
}
```

EF.COM has a list too, but it is not signed. Leave it for later: reading it is the proof of [Chip Authentication](Chip-and-Active-Authentication), and for that it must not have been read before.

## Parsing

Each file has its class, with a constructor that takes a `Stream`. When the identifier is known only at run time, `LDSFileUtil.GetLDSFile` picks the class:

```csharp
var file = LDSFileUtil.GetLDSFile(PassportService.EF_DG1, new MemoryStream(files[1]));
if (file is DG1File first)
{
    Console.WriteLine(first.GetMRZInfo().GetDocumentNumber());
}
```

There is no class for DG8, DG9 and DG10: `GetLDSFile` throws `NotSupportedException`, and their bytes can be read all the same.

Every class can also be built from its values, and `GetEncoded()` gives the bytes: useful for [tests](Other-channels-and-tests).

## Files outside the application

The files of the master file have their own methods, to be called before the application is selected:

```csharp
static void ReadMasterFile(PassportService service)
{
    ATRInfoFile? atrInfo = service.ReadATRInfo();
    Console.WriteLine($"Longest command: {atrInfo?.GetMaxCommandAPDULength()}");

    EFDIRFile? dir = service.ReadEFDIR();
    foreach (byte[] aid in dir?.GetApplicationIdentifiers() ?? [])
    {
        Console.WriteLine(Convert.ToHexString(aid));
    }

    byte[]? cardSecurity = service.ReadMasterFileBytes(PassportService.EF_CARD_SECURITY);
    if (cardSecurity != null)
    {
        var infos = new CardSecurityFile(new MemoryStream(cardSecurity)).GetSecurityInfos();
        Console.WriteLine($"EF.CardSecurity: {infos.Count} security infos");
    }
}
```

They return `null` if the file is absent or can't be read, which is common: most documents have only EF.CardAccess. EF.CardSecurity can be read after PACE and before `SendSelectApplet`. Once the application is selected these methods throw `InvalidOperationException`, because the same identifiers name other files there: `011D` is EF.CardSecurity in the master file and EF.SOD in the application.

## Limits

A file longer than 16 MiB is refused with a `CardServiceException`. Real documents are far below: the largest file is the face, some tens of kilobytes.
