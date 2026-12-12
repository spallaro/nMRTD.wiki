`PassportService` doesn't know PC/SC: it works on a `CardService`, which sends a command and returns the response. `PcscCardService` is one; another can reach the document through a phone, a network, a reader with its own SDK, or no document at all.

## A channel of your own

```csharp
class MyCardService(Func<byte[], byte[]> transceive) : CardService
{
    private int sequenceNumber;
    private bool isOpen;

    public override void Open() => isOpen = true;

    public override bool IsOpen => isOpen;

    public override ResponseApdu Transmit(CommandApdu command)
    {
        byte[] response;
        try
        {
            response = transceive(command.GetBytes());
        }
        catch (Exception e)
        {
            throw new CardServiceException("The document doesn't answer.", e);
        }

        var responseApdu = new ResponseApdu(response);
        NotifyExchangedApdu(new ApduEvent(this, "RAW", sequenceNumber++, command, responseApdu));
        return responseApdu;
    }

    public override byte[] GetAtr() => [];

    public override bool IsConnectionLost(Exception e) => false;

    public override void Close() => isOpen = false;
}
```

`transceive` gets a command and returns the response, with SW1 SW2 at the end. With Android, for example, it is `IsoDep.Transceive`.

| Member | What it must do |
|--------|-----------------|
| `Transmit` | Send the command and return the response, whatever its status word. Throw `CardServiceException` only if there is no response. Call `NotifyExchangedApdu` at the end. |
| `IsConnectionLost` | Say whether the exception means that the document is gone. |
| `GetAtr` | The ATR, or an empty array if there is none. |
| `GetUid`, `GetIso14443Type`, `GetHistoricalBytes` | Optional: they return `null`, or what is in the ATR, if not overridden. A class that wraps another service should pass them on. |

It is then used like the other:

```csharp
static PassportService Connect(Func<byte[], byte[]> transceive) =>
    new(new MyCardService(transceive), PassportService.NormalMaxTransceiveLength, PassportService.DefaultMaxBlocksize, true, true);
```

## Tests without a document

The LDS classes need only the bytes, and can make them too. So the code that uses the data can be tested with files of your own:

```csharp
var written = new DG1File(MRZInfo.CreateTD3MRZInfo("P<", "UTO", "SPECIMEN", "TEST",
    "TST123456", "UTO", "800101", Gender.Female, "351231", ""));
byte[] encoded = written.GetEncoded()!;

var parsed = new DG1File(new MemoryStream(encoded));
Console.WriteLine(parsed.GetMRZInfo().GetPrimaryIdentifier());
```

`SODFile` has constructors that sign the hashes with a key of yours, to test Passive Authentication with both good and altered data.

For a whole reading, the tests of nMRTD have a simulated chip, [`SimulatedChip.cs`](https://github.com/spallaro/nMRTD/blob/main/nMRTD.Tests/Helpers/SimulatedChip.cs), which is a `CardService` with BAC, PACE, Chip, Terminal and Active Authentication. [`SimulatedDocument.cs`](https://github.com/spallaro/nMRTD/blob/main/nMRTD.Tests/Helpers/SimulatedDocument.cs) puts an invented document in it. They are not in the package, but can be copied, under the licence of the project.

Don't put the files of a real document among the tests, not even your own: they are personal data, and signed ones.
