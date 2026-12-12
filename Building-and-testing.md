| Project | Content |
|---------|---------|
| `nMRTD` | The library, and the package. |
| `nMRTD.Cli` | The [command-line tool](Command-line-tool). |
| `nMRTD.Tests` | The tests of both. |

```
dotnet build nMRTD.sln
dotnet test nMRTD.sln
```

The .NET 10 SDK is needed. The tests run on all five targets, .NET Framework included, so they need Windows; elsewhere, choose one target: `dotnet test nMRTD.Tests -f net10.0`.

## The tests

No reader and no document are needed. The tests are of three kinds:

* those of JMRTD, ported with their names and their files (`Jmrtd`, `fixtures`);
* unit tests of the classes and of the protocols, also with malformed data;
* complete readings of a simulated chip (`EndToEnd`, `Cli`): access control, data groups, and Passive, Chip, Terminal and Active Authentication, with keys made at each run.

`PcscCardService` needs a real reader, so it is tried by hand with the command-line tool. The documents read so far are in the [README](https://github.com/spallaro/nMRTD#tested-documents), with the way to add another.

With `--collect:"XPlat Code Coverage"` the coverage is written in `nMRTD.Tests/TestResults`.

## Contributing

* Keep the code free of reflection, for [Native AOT](Platforms,-AOT-and-trimming).
* A new behaviour needs a test, and a bug the test that shows it.
* No real personal data, in the tests or in an [issue](https://github.com/spallaro/nMRTD/issues): use an invented document.
* Security problems are not for the issues: see [SECURITY.md](https://github.com/spallaro/nMRTD/blob/main/SECURITY.md).
