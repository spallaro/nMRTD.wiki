The documents are contactless: they need a contactless (NFC) PC/SC reader. On Windows the PC/SC service is part of the system; on Linux and macOS see [Platforms, AOT and trimming](Platforms,-AOT-and-trimming).

## Waiting for a document

```csharp
string readerName = PcscReaders.WaitForCard(
    onStateChanged: state => Console.WriteLine(state == ReaderWaitState.NoReader
        ? "Connect a reader..."
        : "Place the document on the reader..."));
```

`WaitForCard` returns the name of the first reader with a card on it. It also finds a reader connected while it waits. Its parameters are all optional:

| Parameter | Description |
|-----------|-------------|
| `readerName` | Waits on this reader only; `null` for any. |
| `onStateChanged` | Called when the reason for waiting changes: `NoReader` or `WaitingForCard`. |
| `cancellationToken` | Stops the wait, with `OperationCanceledException`. |

With several readers, `WaitForCardMatching` takes a filter on the name:

```csharp
string contactless = PcscReaders.WaitForCardMatching(name => !name.Contains("SAM"));
```

`PcscReaders.List()` gives the names of the readers connected now.

These methods block the calling thread. In an application with a user interface:

```csharp
using var cancellation = new CancellationTokenSource(TimeSpan.FromMinutes(1));
string reader = await Task.Run(() => PcscReaders.WaitForCard(cancellationToken: cancellation.Token));
```

## Opening it

```csharp
using var service = new PassportService(new PcscCardService(readerName),
    PassportService.NormalMaxTransceiveLength,
    PassportService.DefaultMaxBlocksize,
    isSfiEnabled: true,
    shouldCheckMac: true);
service.Open();
```

`new PcscCardService()` without a name takes the first reader, and `Open` fails if there is no card on it. Disposing the service closes the connection.

| Parameter | Description |
|-----------|-------------|
| `maxTransceiveLengthForSecureMessaging` | The longest response to ask for under secure messaging: `NormalMaxTransceiveLength` (256), or `ExtendedMaxTransceiveLength` (65536) with a document and a reader that support extended length. |
| `maxBlockSize` | The bytes to ask for with each READ BINARY: `DefaultMaxBlocksize` (223) fits in a normal protected response. |
| `isSfiEnabled` | Selects the files with their short identifier, saving a command for each file. |
| `shouldCheckMac` | Checks the MAC of every protected response. Keep it `true`. |

The values above work with every document. Another constructor takes a separate length for the PACE commands.

A `PassportService` is one session with one document. For the next document, or to start again after an error, create another.

## One document after another

```csharp
while (true)
{
    string name = PcscReaders.WaitForCard();
    using (var next = new PassportService(new PcscCardService(name),
        PassportService.NormalMaxTransceiveLength, PassportService.DefaultMaxBlocksize, true, true))
    {
        next.Open();
        // Read the document.
    }
    PcscReaders.WaitForRemoval(name);
}
```

Without `WaitForRemoval` the same document would be read again at once.

## What the reader says about the card

```csharp
byte[] atr = service.GetAtr();
byte[]? uid = service.GetUid();
Iso14443Type? type = service.GetIso14443Type();
```

`GetUid` and `GetIso14443Type` (`A` or `B`) return `null` when the reader doesn't say. The UID doesn't identify a document: most chips give a random one each time.
