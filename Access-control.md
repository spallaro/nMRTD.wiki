Before its data can be read the chip wants a proof that the reader knows the access key. There are two protocols: PACE, the current one, and BAC, the older one. After either of them every exchange is encrypted and authenticated (secure messaging), without anything else to do.

## The key

```csharp
var mrzKey = new BacKey("TST123456", "800101", "351231");
```

The document number is without its check digit, and the dates are `yyMMdd`: date of birth, then date of expiry. Another constructor takes them as `DateTime`.

A `BacKey` is used for BAC as it is. PACE takes a `PaceKeySpec`:

```csharp
PaceKeySpec fromMrz = PaceKeySpec.CreateMrzKey(mrzKey);
PaceKeySpec fromCan = PaceKeySpec.CreateCanKey("123456");
```

| | BAC | PACE |
|---|-----|------|
| MRZ | yes | yes |
| CAN | no | yes, if the document accepts it |

There are also `CreatePinKey` and `CreatePukKey`, for the identity cards that use them.

## PACE, or BAC

Whether a document has PACE is in EF.CardAccess, which is read before everything else:

```csharp
static void Authenticate(PassportService service, BacKey? mrzKey, string? can)
{
    byte[]? cardAccess = service.ReadMasterFileBytes(PassportService.EF_CARD_ACCESS);
    if (cardAccess != null)
    {
        var infos = new CardAccessFile(new MemoryStream(cardAccess)).GetSecurityInfos();
        PACEInfo? pace = infos.OfType<PACEInfo>().FirstOrDefault();
        if (pace != null)
        {
            PaceKeySpec key = can != null ? PaceKeySpec.CreateCanKey(can) : PaceKeySpec.CreateMrzKey(mrzKey!);
            service.DoPace(key, pace.GetObjectIdentifier(), PaceParameters.Resolve(pace, infos), pace.GetParameterId());
            service.SendSelectApplet(true);
            return;
        }
    }

    if (mrzKey == null)
    {
        throw new InvalidOperationException("The document has no PACE: the MRZ is needed.");
    }
    service.SendSelectApplet(false);
    service.DoBAC(mrzKey);
}
```

```csharp
Authenticate(service, mrzKey, can: null);
```

The order is different in the two cases. PACE comes before the application is selected, and the selection is then protected (`SendSelectApplet(true)`); BAC comes after it (`SendSelectApplet(false)`).

`PaceParameters.Resolve` finds the domain parameters: the standardized ones, or those written in EF.CardAccess. It throws `ArgumentException` if they are missing or unknown.

## When it fails

A failed BAC or PACE is a `CardServiceProtocolException`, which derives from `CardServiceException`; its `Step` says where. With PACE:

```csharp
try
{
    Authenticate(service, mrzKey: null, can: "000000");
}
catch (CardServiceProtocolException e) when (e.Step == 0)
{
    Console.WriteLine("The document doesn't accept this kind of key: try the MRZ.");
}
catch (CardServiceException e)
{
    Console.WriteLine($"Check the key: {e.Message}");
}
```

Some passports have a CAN printed on them, or a number that looks like one, and accept only the MRZ: they refuse the first command, step 0. A wrong key is found at the last step: 4 with PACE, 2 with BAC.

Start again with a new `PassportService` after a failure. Chips slow down, or stop for a while, after several wrong keys.

## The result

`DoPace` returns a `PACEResult` and `DoBAC` a `BACResult`. The one to keep is the `PACEResult`, which [Terminal Authentication](Terminal-Authentication) needs. It also says what was used: `MappingType`, `AgreementAlg`, `CipherAlg`, `DigestAlg`, `KeyLength`.

With the PACE Chip Authentication Mapping the result is a `PACECAMResult`, whose `GetChipAuthenticationData` is the proof given by the chip. `PaceChipAuthentication` checks it against EF.CardSecurity, which must be read before `SendSelectApplet`: see [Chip and Active Authentication](Chip-and-Active-Authentication). A document with this mapping also offers another one, and can list it first: choose the `PACEInfo` you want.
