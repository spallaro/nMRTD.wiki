DG1 holds the Machine Readable Zone, the same two or three lines printed on the document:

```csharp
MRZInfo mrz = new DG1File(new MemoryStream(ReadFile(service, PassportService.EF_DG1)!)).GetMRZInfo();

Console.WriteLine(mrz.GetDocumentCode());         // P
Console.WriteLine(mrz.GetIssuingState());         // UTO
Console.WriteLine(mrz.GetDocumentNumber());       // TST123456
Console.WriteLine(mrz.GetPrimaryIdentifier());    // SPECIMEN
Console.WriteLine(mrz.GetSecondaryIdentifier());  // TEST
Console.WriteLine(mrz.GetNationality());          // UTO
Console.WriteLine(mrz.GetGenderCode());           // Female
Console.WriteLine(mrz.GetDateOfBirth());          // 800101
Console.WriteLine(mrz.GetDateOfExpiry());         // 351231
```

| Method | Description |
|--------|-------------|
| `GetPrimaryIdentifier()` | The surname, usually. |
| `GetSecondaryIdentifier()` | The given names, separated by spaces. |
| `GetOptionalData1()`, `GetOptionalData2()` | The optional fields; their content depends on the country. The second one is only in three-line MRZs. |
| `GetPersonalNumber()` | The first optional field, where it holds a personal number. |
| `ToString()` | The MRZ as printed, one line after the other. |

The MRZ has only the letters `A` to `Z`, and truncates the names that are too long. The full name, with its own letters, is in [DG11](Other-data-groups) when the document has it.

## Dates

The dates have two digits for the year, and choosing the century is up to the application. A date of birth can't be in the future:

```csharp
static DateOnly ParseDateOfBirth(string yyMMdd, DateOnly today)
{
    var date = DateOnly.ParseExact("20" + yyMMdd, "yyyyMMdd", System.Globalization.CultureInfo.InvariantCulture);
    return date > today ? date.AddYears(-100) : date;
}
```

```csharp
DateOnly birth = ParseDateOfBirth(mrz.GetDateOfBirth(), DateOnly.FromDateTime(DateTime.Today));
```

Part of a date of birth can be unknown, and is then written with `<`, as in `80<<<<`: `ParseExact` throws `FormatException`, so check for it. DG11 can have the full date.

## From a text

An MRZ read by a camera or typed by hand can be parsed without a chip, to get the access key:

```csharp
var printed = new MRZInfo("""
    P<UTOERIKSSON<<ANNA<MARIA<<<<<<<<<<<<<<<<<<<
    L898902C36UTO7408122F1204159ZE184226B<<<<<10
    """);
var key = new BacKey(printed.GetDocumentNumber(), printed.GetDateOfBirth(), printed.GetDateOfExpiry());
```

Line breaks and spaces are ignored. The text must then have exactly 90 characters (three lines of 30), 72 (two of 36) or 88 (two of 44), all among `A-Z`, `0-9` and `<`; otherwise `ArgumentException` is thrown.

The check digits are not verified when parsing, and `ToString()` gives them back as they were. `MRZInfo.CheckDigit` computes the right one; this is the check of the access key in a passport, whose MRZ has two lines of 44:

```csharp
static bool HasValidAccessKey(string secondLine) =>
    secondLine.Length == 44
    && MRZInfo.CheckDigit(secondLine[..9]) == secondLine[9]
    && MRZInfo.CheckDigit(secondLine[13..19]) == secondLine[19]
    && MRZInfo.CheckDigit(secondLine[21..27]) == secondLine[27];
```

The three fields are the document number, the date of birth and the date of expiry. A character read wrongly is found here, instead of with a refusal by the chip.

## Building one

```csharp
MRZInfo specimen = MRZInfo.CreateTD3MRZInfo("P<", "UTO", "SPECIMEN", "TEST",
    "TST123456", "UTO", "800101", Gender.Female, "351231", "");
Console.Write(specimen);
```

There are methods of the same kind for the other formats, `CreateTD1MRZInfo` and `CreateTD2MRZInfo`.
