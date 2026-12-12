Everything that a chip sends can be wrong, by accident or on purpose: a document moved off the reader, a chip with a defect, or a fake made to find errors in the program that reads it.

## The exceptions

| Exception | When |
|-----------|------|
| `CardServiceException` | The reader or the chip: no reader, no card, the card removed, a command refused, a wrong MAC in a response, a wrong access key. |
| `CardServiceProtocolException` | Derived from it: a protocol, such as BAC or PACE, failed at the step in `Step`. |
| `IOException` | An error in the middle of a file, with the `CardServiceException` in `InnerException`; or a file that can't be parsed. |
| `ArgumentException` | A value that is not valid: a date that isn't 6 characters, a text that isn't an MRZ, PACE parameters that can't be found. |
| `InvalidOperationException` | A call out of order, such as the master file after the application has been selected. |
| `NotSupportedException` | A file that the library has no class for (DG8, DG9, DG10). |
| `OperationCanceledException` | A wait stopped by its `CancellationToken`. |

## The status word

When the chip refused a command, `Sw` has its status word; otherwise it is `CardServiceException.SwNotSet`.

| `Sw` | Meaning |
|------|---------|
| `6A82` | The file doesn't exist. |
| `6982` | Access denied: no access control yet, or a file that needs Terminal Authentication. |
| `6300` | Authentication failed: usually the access key. |
| `6987`, `6988` | The chip didn't accept the secure messaging of a command; the session is over. |

```csharp
static string Describe(CardServiceException e) => e.Sw switch
{
    CardServiceException.SwNotSet => e.Message,
    0x6A82 => "The document doesn't have this file.",
    0x6982 => "The document doesn't allow this.",
    int sw => $"The document answered {sw & 0xFFFF:X4}.",
};
```

`service.IsConnectionLost(e)` says whether the document was taken away: ask to put it back, and start again.

## Starting again

After an error under secure messaging the session can't continue: the counters of the reader and of the chip are no longer the same. Dispose the `PassportService`, open another one and repeat from [access control](Access-control). An absent file is not an error of this kind, and the reading goes on.

## Files that can't be parsed

```csharp
static DG2File? ParseFace(byte[] bytes)
{
    try
    {
        return new DG2File(new MemoryStream(bytes));
    }
    catch (Exception e) when (e is IOException or ArgumentException or FormatException or InvalidOperationException)
    {
        return null;
    }
}
```

The LDS classes usually report a malformed file as `IOException`, but some values are rejected by the code under them, or by Bouncy Castle, with other exceptions. A program that reads documents from anybody should not trust the exact type.

Better still, do [Passive Authentication](Passive-Authentication) first: the hashes are computed on the bytes, without parsing the data groups, and a file that the state signed is rarely malformed. Only EF.SOD must be parsed before its signature can be checked.

## Treating the data with care

* Nothing is proved until Passive Authentication has succeeded: don't show the data as verified before then.
* A missing file can be an attack. If DG14 or DG15 is in EF.SOD and can't be read, a check has been removed: refuse the document, or treat it as not verified.
* The texts and the images come from the document: treat them like any input, also when they go into a page, a query or an image decoder.
* A file longer than 16 MiB is refused.

To report a security problem in the library, see [SECURITY.md](https://github.com/spallaro/nMRTD/blob/main/SECURITY.md).
