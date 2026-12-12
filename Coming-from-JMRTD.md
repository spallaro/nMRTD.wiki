nMRTD follows the structure of JMRTD and of SCUBA, its smart card library, so what is written about them mostly holds here too. The [release notes](https://github.com/spallaro/nMRTD/blob/main/RELEASENOTES.md) say which version of both each release is based on. The version numbers of nMRTD are its own.

## Names

The methods have the same names, with a capital letter, and the getters are still methods: `getMRZInfo()` is `GetMRZInfo()`. The small classes for results and events have properties instead.

| Java | .NET |
|------|------|
| `org.jmrtd` | `nMRTD` |
| `org.jmrtd.lds`, `org.jmrtd.lds.icao` | `nMRTD.Lds`, `nMRTD.Lds.Icao` |
| `org.jmrtd.lds.iso19794`, `org.jmrtd.lds.iso39794` | `nMRTD.Lds.Iso19794`, `nMRTD.Lds.Iso39794` |
| `org.jmrtd.protocol` | `nMRTD.Protocol` |
| `org.jmrtd.cert` | `nMRTD.Cert` |
| `net.sf.scuba.smartcards` | `nMRTD.SmartCards` |
| `BACKey`, `BACKeySpec` | `BacKey`, `IBacKeySpec` |
| `PACEKeySpec` | `PaceKeySpec` |
| `doPACE` | `DoPace` |
| `CommandAPDU`, `ResponseAPDU` | `CommandApdu`, `ResponseApdu` |
| `APDUListener` | `IApduListener` |
| `TerminalCardService` | `PcscCardService` |

## Types

* `InputStream` is `Stream`.
* The keys, the parameters and the certificates are those of Bouncy Castle (`AsymmetricKeyParameter`, `ECDomainParameters`, `X509Certificate`), in place of the Java ones. There are no providers to register.
* `BigInteger` in the API is mostly the Bouncy Castle one, `Org.BouncyCastle.Math.BigInteger`.
* `CardServiceException` and `IOException` are not checked by the compiler: see [Errors and untrusted data](Errors-and-untrusted-data).

## Only in nMRTD

* `PcscReaders`, to list the readers and wait for a document.
* `PaceParameters.Resolve`, for the PACE parameters written in EF.CardAccess.
* The messages of `AddLogListener`.
* `nMRTD.Cli`, the [command-line tool](Command-line-tool).

## Licence

Like JMRTD, nMRTD is distributed under the GNU Lesser General Public License, version 3. It is not affiliated with the JMRTD project.
