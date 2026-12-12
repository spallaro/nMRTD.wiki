All of these are optional: `ReadFile` returns `null` for the ones that a document doesn't have, and the properties inside can be `null` too.

## Details of the person: DG11

```csharp
if (ReadFile(service, PassportService.EF_DG11) is { } dg11Bytes)
{
    var dg11 = new DG11File(new MemoryStream(dg11Bytes));
    Console.WriteLine(dg11.GetNameOfHolder());
    Console.WriteLine(dg11.GetFullDateOfBirth());
    Console.WriteLine(string.Join(", ", dg11.GetPlaceOfBirth() ?? []));
}
```

| Method | Description |
|--------|-------------|
| `GetNameOfHolder()` | The full name, with national characters. |
| `GetOtherNames()` | Other names. |
| `GetPersonalNumber()` | The personal number; in Italian documents, the codice fiscale. |
| `GetFullDateOfBirth()` | `yyyyMMdd`. |
| `GetPlaceOfBirth()`, `GetPermanentAddress()` | Lists, one element for each component. |
| `GetTelephone()`, `GetProfession()`, `GetTitle()` | |
| `GetPersonalSummary()`, `GetCustodyInformation()` | |
| `GetProofOfCitizenship()` | An image. |
| `GetOtherValidTDNumbers()` | The numbers of other valid documents. |

The primary and the secondary identifier of a name are separated by `<<`, as in the MRZ.

## Details of the document: DG12

```csharp
if (ReadFile(service, PassportService.EF_DG12) is { } dg12Bytes)
{
    var dg12 = new DG12File(new MemoryStream(dg12Bytes));
    Console.WriteLine($"{dg12.GetIssuingAuthority()}, {dg12.GetDateOfIssue()}");
}
```

| Method | Description |
|--------|-------------|
| `GetIssuingAuthority()`, `GetDateOfIssue()` | Who issued the document, and when. |
| `GetNamesOfOtherPersons()` | Other persons on the document. |
| `GetEndorsementsAndObservations()`, `GetTaxOrExitRequirements()` | |
| `GetImageOfFront()`, `GetImageOfRear()` | Images of the document. |
| `GetDateAndTimeOfPersonalization()`, `GetPersonalizationSystemSerialNumber()` | |

## Data of the issuer: DG13

Doc 9303 doesn't define its content. `DG13File.GetValue()` returns it as bytes; if it is BER, as it often is, a library for that format can read it.

## Security information: DG14

```csharp
if (ReadFile(service, PassportService.EF_DG14) is { } dg14Bytes)
{
    foreach (SecurityInfo info in new DG14File(new MemoryStream(dg14Bytes)).GetSecurityInfos())
    {
        Console.WriteLine($"{info.GetType().Name}: {info.GetProtocolOIDString()}");
    }
}
```

The classes are `ChipAuthenticationInfo`, `ChipAuthenticationPublicKeyInfo`, `TerminalAuthenticationInfo`, `ActiveAuthenticationInfo`, `PACEInfo` and `EFDIRInfo`. The entries that the library doesn't know are skipped. They are used in [Chip and Active Authentication](Chip-and-Active-Authentication).

## The Active Authentication key: DG15

`DG15File.GetPublicKey()` returns a Bouncy Castle key, `RsaKeyParameters` or `ECPublicKeyParameters`.

## Persons to notify: DG16

```csharp
if (ReadFile(service, PassportService.EF_DG16) is { } dg16Bytes)
{
    foreach (DG16File.PersonToNotify person in new DG16File(new MemoryStream(dg16Bytes)).GetPersons())
    {
        Console.WriteLine($"{person.GetName()}, {person.GetTelephone()}");
    }
}
```
