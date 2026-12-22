The main classes, with the members used most. Every public member has its XML documentation, which the editor shows; `?` marks what can be `null`.

## nMRTD

### Class PassportService
A session with a document. It is a `CardService`, and wraps another one.

| Member | Type | Description |
|--------|------|-------------|
| `PassportService(CardService service, int maxTransceiveLengthForSecureMessaging, int maxBlockSize, bool isSfiEnabled, bool shouldCheckMac)` | | See [Readers and documents](Readers-and-documents). |
| `Open()`, `Close()`, `Dispose()` | | |
| `SendSelectApplet(bool shouldUseSecureMessaging)` | | Selects the passport application: `true` after PACE, `false` before BAC. |
| `DoBAC(IAccessKeySpec bacKey)` | `BACResult` | Basic Access Control. |
| `DoPace(IAccessKeySpec keySpec, string oid, object staticParameters, BigInteger? parameterId)` | `PACEResult` | PACE. |
| `DoEACCA(BigInteger? keyId, string? oid, string? publicKeyOID, AsymmetricKeyParameter publicKey)` | `EACCAResult` | Chip Authentication. |
| `DoEACTA(...)` | `EACTAResult` | Terminal Authentication. |
| `DoAA(AsymmetricKeyParameter publicKey, string? digestAlgorithm, string signatureAlgorithm, byte[] challenge)` | `AAResult` | Active Authentication: sends the challenge. The signature is to be verified. |
| `GetInputStream(short fid, int maxBlockSize)` | `CardFileInputStream` | A file of the application. |
| `ReadMasterFileBytes(short fid)` | `byte[]?` | A file of the master file. |
| `ReadATRInfo()`, `ReadEFDIR()` | `ATRInfoFile?`, `EFDIRFile?` | EF.ATR/INFO and EF.DIR. |
| `AddLogListener(ILogListener listener)`, `AddApduListener(IApduListener listener)` | | See [Logging](Logging). |
| `IsConnectionLost(Exception exception)` | `bool` | Whether the document was taken away. |

| Constant | Value |
|----------|-------|
| `NormalMaxTransceiveLength`, `ExtendedMaxTransceiveLength` | 256, 65536 |
| `DefaultMaxBlocksize` | 223 |
| `EF_COM`, `EF_SOD`, `EF_DG1`...`EF_DG16`, `EF_CVCA` | The files of the application. |
| `EF_CARD_ACCESS`, `EF_CARD_SECURITY`, `EF_ATR_INFO`, `EF_DIR` | The files of the master file. |

### Class BacKey
| Member | Description |
|--------|-------------|
| `BacKey(string documentNumber, string dateOfBirth, string dateOfExpiry)` | The dates are `yyMMdd`. |
| `BacKey(string documentNumber, DateTime dateOfBirth, DateTime dateOfExpiry)` | |

### Class PaceKeySpec
| Member | Description |
|--------|-------------|
| `CreateMrzKey(IBacKeySpec mrz)` | From the MRZ. |
| `CreateCanKey(string can)` | From the CAN. |
| `CreatePinKey(string pin)`, `CreatePukKey(string puk)` | From the PIN or the PUK. |

### Class CardServiceProtocolException
A `CardServiceException` with the `Step` at which a protocol (BAC, PACE, Chip, Terminal or Active Authentication) failed.

## nMRTD.SmartCards

### Static class PcscReaders
| Member | Type | Description |
|--------|------|-------------|
| `List()` | `IReadOnlyList<string>` | The names of the connected readers. |
| `WaitForCard(string? readerName = null, Action<ReaderWaitState>? onStateChanged = null, CancellationToken cancellationToken = default)` | `string` | Waits for a card, and returns the name of the reader. |
| `WaitForCardMatching(Func<string, bool>? readerFilter, ...)` | `string` | The same, on the readers that the filter accepts. |
| `WaitForRemoval(string readerName, CancellationToken cancellationToken = default)` | | Waits until the card is taken away. |

### Class PcscCardService
| Member | Type | Description |
|--------|------|-------------|
| `PcscCardService(string? readerName = null)` | | The card on a reader; `null` for the first one. |
| `GetReaderNames()` | `string[]` | The names of the readers. |

### Abstract class CardService
| Member | Type | Description |
|--------|------|-------------|
| `Open()`, `IsOpen`, `Close()` | | |
| `Transmit(CommandApdu commandApdu)` | `ResponseApdu` | Sends a command. |
| `GetAtr()` | `byte[]` | |
| `GetUid()`, `GetIso14443Type()`, `GetHistoricalBytes()` | `byte[]?`, `Iso14443Type?`, `byte[]?` | What the reader says of the card. |
| `IsConnectionLost(Exception exception)` | `bool` | |

See [Other channels and tests](Other-channels-and-tests).

### Class CardServiceException
| Member | Type | Description |
|--------|------|-------------|
| `Sw` | `int` | The status word, or `SwNotSet`. |

## nMRTD.Lds

### Static class LDSFileUtil
| Member | Type | Description |
|--------|------|-------------|
| `GetLDSFile(short fid, Stream inputStream)` | `AbstractLDSFile` | Parses a file with the class for its identifier. |
| `GetDataGroupNumbers(SODFile? sodFile)`, `GetDataGroupNumbers(COMFile? comFile)` | `List<int>` | The data groups listed. |
| `LookupFIDByDataGroupNumber(int number)` | `short` | `1` is `EF_DG1`, and so on. |

### Class SODFile
| Member | Type | Description |
|--------|------|-------------|
| `GetDataGroupHashes()` | `SortedDictionary<int, byte[]>` | The hashes, by data group number. |
| `GetDigestAlgorithm()` | `string?` | The algorithm of the hashes. |
| `GetEContent()` | `byte[]` | The bytes that are signed. |
| `GetEncryptedDigest()` | `byte[]` | The signature. |
| `GetDigestEncryptionAlgorithm()` | `string?` | The algorithm of the signature. |
| `GetDigestEncryptionAlgorithmParams()` | `RsassaPssParameters?` | Its parameters, for RSASSA-PSS. |
| `GetDocSigningCertificate()` | `X509Certificate?` | The Document Signer certificate. |

See [Passive Authentication](Passive-Authentication).

### Other files
| Class | Members |
|-------|---------|
| `CardAccessFile` | `GetSecurityInfos()` |
| `CardSecurityFile` | `GetSecurityInfos()`, `GetPACEInfos()`, `GetChipAuthenticationPublicKeyInfos()` |
| `ATRInfoFile` | `GetMaxCommandAPDULength()`, `GetMaxResponseAPDULength()`: `-1` if not stated |
| `EFDIRFile` | `GetApplicationIdentifiers()`, `HasApplication(byte[] aid)` |
| `CVCAFile` | `GetCAReference()`, `GetAltCAReference()` |

### Static class PaceParameters
| Member | Type | Description |
|--------|------|-------------|
| `Resolve(PACEInfo paceInfo, IEnumerable<SecurityInfo> securityInfos)` | `object` | The domain parameters for `DoPace`. |

### Interface ImageInfo
| Member | Type | Description |
|--------|------|-------------|
| `GetMimeType()` | `string?` | |
| `GetWidth()`, `GetHeight()` | `int` | 0 if not stated. |
| `GetImageLength()` | `int` | In bytes. |
| `GetImageInputStream()` | `Stream` | The image, as it is in the document. |

## nMRTD.Lds.Icao

Each class has a constructor that takes a `Stream`, and `GetEncoded()`.

| Class | Members |
|-------|---------|
| `COMFile` | `GetLDSVersion()`, `GetUnicodeVersion()`, `GetTagList()` |
| `DG1File` | `GetMRZInfo()` |
| `DG2File` | `GetSubRecords()`, `GetEncodingType()` |
| `DG3File` | `GetSubRecords()`, `GetEncodingType()` |
| `DG4File` | `GetSubRecords()`, `GetEncodingType()` |
| `DG5File`, `DG6File`, `DG7File` | `GetImages()` |
| `DG11File`, `DG12File` | See [Other data groups](Other-data-groups). |
| `DG13File` | `GetValue()` |
| `DG14File` | `GetSecurityInfos()` |
| `DG15File` | `GetPublicKey()` |
| `DG16File` | `GetPersons()` |
| `MRZInfo` | See [The MRZ](The-MRZ). |

## nMRTD.Protocol

| Class | Members |
|-------|---------|
| `PACEResult` | `MappingType`, `AgreementAlg`, `CipherAlg`, `DigestAlg`, `KeyLength`, `PiccPublicKey` |
| `EACCAResult` | `KeyId`, `PublicKey`, `GetKeyHash()` |
| `EACTAResult` | `CAReference`, `CVCertificates` |
| `AAResult` | `GetChallenge()`, `GetResponse()` |
| `TerminalKeySigner` | Delegate: signs for Terminal Authentication with a key held elsewhere. |

## nMRTD.Cert

| Class | Members |
|-------|---------|
| `CardVerifiableCertificate` | `Parse(byte[] data)`, `HolderReference`, `AuthorityReference`, `AuthorizationTemplate`, `NotBefore`, `NotAfter`, `PublicKey`, `Verify(AsymmetricKeyParameter issuerPublicKey)` |
| `CVCPrincipal` | `Name`, `CountryCode`, `Mnemonic`, `SeqNumber` |
| `CVCertificateBuilder` | `CreateCertificate(...)` |

## nMRTD.Logging

| Type | Members |
|------|---------|
| `ILogListener` | `Log(LogEvent logEvent)` |
| `DelegateLogListener` | `DelegateLogListener(Action<LogEvent> handler)` |
| `LogEvent` | `Timestamp`, `Level`, `Category`, `Message`, `Exception` |
| `LogLevel` | `Trace`, `Debug`, `Information`, `Warning`, `Error` |

## nMRTD.Verification

Not in the versions up to 0.10.1.

| Type | Members |
|------|---------|
| `PassiveAuthentication` | `Verify(SODFile sod, IReadOnlyDictionary<int, byte[]> dataGroups, CscaTrustStore? trustStore)` |
| `PassiveAuthenticationResult` | `IsAuthentic`, `DataGroups`, `DataGroupsNotGiven`, `Signature`, `DocumentSigner`, `DocumentSignerStatus`, `Csca`, `Revocation`, `IssuingState`, `IssuingStateStatus`, `IsDataGroupSigned(int number)` |
| `CscaTrustStore` | `Load(string path)`, `CscaTrustStore(IEnumerable<X509Certificate> certificates, IEnumerable<X509Crl>? crls)`, `Certificates`, `Crls`, `Warnings`, `ReadMasterList(...)`, `CheckDocumentSigner(...)`, `CheckRevocation(...)` |
| `ChipAuthentication` | `Perform(PassportService service, DG14File? dg14)`, `SelectKey(...)` |
| `ChipAuthenticationResult` | `Status`, `PublicKeyInfo`, `ProtocolInfo`, `Error`, `Agreement` |
| `PaceChipAuthentication` | `Verify(PACEResult pace, byte[]? cardSecurity, CscaTrustStore? trustStore)`; not in the versions up to 0.11.0 |
| `PaceChipAuthenticationResult` | `IsChipOf(PassiveAuthenticationResult document)`, `CompareCountry(...)`, `Status`, `PublicKeyInfo`, `Error`, `Signature`, `DocumentSigner`, `DocumentSignerStatus`, `Csca`, `Revocation` |
| `ActiveAuthentication` | `Perform(PassportService service, DG15File? dg15, DG14File? dg14)`, `Verify(...)` |
| `ActiveAuthenticationResult` | `Status`, `Algorithm`, `Error` |

See [Passive Authentication](Passive-Authentication) and [Chip and Active Authentication](Chip-and-Active-Authentication).
