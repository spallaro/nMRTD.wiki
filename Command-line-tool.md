`nMRTD.Cli` reads a document, runs every check and writes the result as text, JSON or XML. It is in the repository, not in the package, and runs on .NET 6, 8 and 10:

```
dotnet run --project nMRTD.Cli -f net10.0 -- --can 123456 --wait
dotnet run --project nMRTD.Cli -f net10.0 -- --doc TST123456 --dob 800101 --doe 351231 --csca ./csca
```

It is also an example of a complete use of the library: the reading is in [`DocumentReader.cs`](https://github.com/spallaro/nMRTD/blob/main/nMRTD.Cli/DocumentReader.cs).

## Options

| Option | Description |
|--------|-------------|
| `--can <CAN>` | The CAN, for PACE. |
| `--doc`, `--dob`, `--doe` | Document number, date of birth and date of expiry (`yyMMdd`), in place of the CAN. |
| `--pace`, `--bac` | Uses only that protocol. Without them: PACE, or BAC if the document has no PACE. |
| `--reader <name>` | The reader to use. `--list-readers` shows the names. |
| `--wait` | Waits for a reader and a document. |
| `--csca <path>` | The trusted CSCA certificates: a file, a master list or a folder. CRLs in it are used too. |
| `--skip-passive-authentication` | Doesn't read EF.SOD. |
| `--output-json`, `--output-xml` | The format of the result. |
| `--include-information` | Adds the content of the data groups, with the images in Base64. |
| `--include-raw` | Adds the bytes of the data groups, in Base64. |
| `--share` | Leaves out what identifies the holder and the document. |
| `--verbose` | Writes the steps and the APDUs to the standard error. |

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | The document was read and no check failed. |
| `-1` to `-3` | Wrong options, no access key, or CSCA certificates that can't be loaded. |
| `-10` to `-12` | No reader, no card, or the wait was stopped. |
| `-20` to `-22` | Access control: no PACE, PACE failed, BAC failed. |
| `-30`, `-31` | An error while reading. |
| `-40` to `-48` | The document was read, but a check failed: a hash, the signature, the CSCA, Chip (also with PACE) or Active Authentication, a revoked certificate, a CSCA of another country, or a check that could not be completed. |

On Linux and macOS the shell sees 256 plus the code: `-40` is `216`.

Without `--csca` the signature is checked, but not who made it: see [Passive Authentication](Passive-Authentication).

## Personal data

With `--include-information`, `--include-raw` and `--verbose` the output has the data and the photo of the holder. To send a result to somebody, for example in an issue, use `--share` without `--verbose`.

Every option, the fields of the result and what to do when something goes wrong are in [CLI.md](https://github.com/spallaro/nMRTD/blob/main/CLI.md).
