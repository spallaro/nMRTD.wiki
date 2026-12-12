There are two ways to follow what happens: messages to read, and the APDUs as objects. The library writes nothing on its own and depends on no logging package.

**Both have personal data in them**: the APDUs after access control contain the files in clear, and the keys can be worked out from the rest. Use them to find a problem, not in normal operation.

## Messages

```csharp
using nMRTD.Logging;

service.AddLogListener(new DelegateLogListener(entry =>
{
    if (entry.Level >= LogLevel.Information)
    {
        Console.Error.WriteLine(entry);
    }
}));
```

A `LogEvent` has `Timestamp`, `Level`, `Category` (`PACE`, `BAC`, `APDU`...), `Message` and `Exception`.

| Level | Content |
|-------|---------|
| `Trace` | Every APDU. |
| `Debug` | The details of the protocols. |
| `Information` | The steps of the protocols. |
| `Warning` | Something unexpected that doesn't stop the reading. |
| `Error` | An operation that failed, with the exception. |

To send them to `Microsoft.Extensions.Logging` or to another system, do it in the function. A class can implement `ILogListener` instead of using `DelegateLogListener`.

## APDUs

```csharp
static void FollowApdus(PassportService service) => service.AddApduListener(new ConsoleApduListener());

class ConsoleApduListener : IApduListener
{
    public void ExchangedApdu(ApduEvent e)
    {
        Console.Error.WriteLine($"{e.SequenceNumber} >> {Convert.ToHexString(e.CommandApdu.GetBytes())}");
        Console.Error.WriteLine($"{e.SequenceNumber} << {Convert.ToHexString(e.ResponseApdu.GetBytes())}");
        if (e is WrappedApduEvent wrapped)
        {
            Console.Error.WriteLine($"   plain >> {Convert.ToHexString(wrapped.PlainTextCommandApdu.GetBytes())}");
            Console.Error.WriteLine($"   plain << {Convert.ToHexString(wrapped.PlainTextResponseApdu?.GetBytes() ?? [])}");
        }
    }
}
```

Under secure messaging the event is a `WrappedApduEvent`, with the APDUs as they were before the encryption too. `PlainTextResponseApdu` is `null` when the response could not be decrypted.

The listeners are called in the thread that reads the document, and the reading waits for them. An exception in an APDU listener doesn't stop it; one in a log listener does, so handle it there.

`RemoveLogListener` and `RemoveApduListener` undo the subscription.

## Sharing a trace

To report a problem don't send a trace of a real document. The [command-line tool](Command-line-tool) has `--share`, which gives a result without personal data.
