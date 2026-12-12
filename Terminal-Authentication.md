Fingerprints (DG3) and irises (DG4) are readable only by terminals authorized by the country. The terminal shows the chip a chain of card verifiable (CV) certificates and signs a challenge with its private key.

Those certificates are issued by the states to their own inspection systems, and to those of other states by agreement. Without them DG3 and DG4 can't be read, and no library can change that. Everything else in a document can be read without Terminal Authentication.

## The certificates

The chain goes from the country to the terminal:

* **CVCA**, the authority of the country; the chip knows its public key;
* **DV**, the document verifier, signed by the CVCA;
* **IS**, the inspection system, signed by the DV.

```csharp
using nMRTD.Cert;

static CardVerifiableCertificate Load(string path)
{
    CardVerifiableCertificate certificate = CardVerifiableCertificate.Parse(File.ReadAllBytes(path));
    Console.WriteLine($"{certificate.HolderReference.Name}, issued by {certificate.AuthorityReference.Name}");
    Console.WriteLine($"{certificate.AuthorizationTemplate.AuthorizationRole}, {certificate.AuthorizationTemplate.AccessRight}");
    Console.WriteLine($"{certificate.NotBefore} - {certificate.NotAfter}");
    return certificate;
}
```

The access right says what the terminal may read: DG3, DG4 or both.

`Verify` checks the signature with the public key of the issuer, and throws if it is wrong. The chip checks it too, so it is useful to find a wrong chain before the document is there.

## The protocol

Terminal Authentication comes after [Chip Authentication](Chip-and-Active-Authentication), and uses its result and that of PACE:

```csharp
using nMRTD.Cert;
using nMRTD.Protocol;
using Org.BouncyCastle.Crypto;

static byte[]? ReadFingerprints(PassportService service, PACEResult pace, EACCAResult chipAuthentication,
    IReadOnlyList<CardVerifiableCertificate> chain, AsymmetricKeyParameter terminalKey)
{
    var cvca = new CVCAFile(new MemoryStream(ReadFile(service, PassportService.EF_CVCA)!));
    service.DoEACTA(cvca.GetCAReference(), chain, terminalKey, null, chipAuthentication, pace);
    return ReadFile(service, PassportService.EF_DG3);
}
```

| Parameter | Description |
|-----------|-------------|
| `caReference` | The CVCA key that the chip knows, from EF.CVCA. |
| `terminalCertificates` | The chain, from the DV to the IS. |
| `terminalKey` | The private key of the IS certificate. |
| `taAlg` | Not used: the algorithm is the one of the certificate. |
| `chipAuthenticationResult` | What `DoEACCA` returned. |
| `paceResult` or `documentNumber` | After PACE, what `DoPace` returned; after BAC, the document number. |

EF.CVCA can have two references, when the country has changed its key: `GetCAReference` and `GetAltCAReference`. Choose the one that issued your DV certificate. If the chip knows only an older key, the chain starts with the link certificates of the CVCA.

A certificate or a signature that the chip refuses is a `CardServiceException`.

## A key that can't be exported

The key of a terminal usually stays in an HSM or in a smart card. Pass `null` as the key, and a function that signs:

```csharp
using Org.BouncyCastle.Crypto.Parameters;

static void AuthenticateTerminal(PassportService service, CVCPrincipal caReference, IReadOnlyList<CardVerifiableCertificate> chain,
    EACCAResult chipAuthentication, PACEResult pace, TerminalKeySigner sign, ECDomainParameters? curve)
{
    service.DoEACTA(caReference, chain, null, null, chipAuthentication, pace, sign, curve);
}
```

`TerminalKeySigner` receives the name of the algorithm and the data, and returns the signature: for ECDSA, in DER. The last argument has the parameters of the curve of the key, and is `null` for an RSA key. They may not be in the IS certificate: the one of the CVCA has them.

## Certificates for tests

`CVCertificateBuilder` makes CV certificates, to be used with a [simulated chip](Other-channels-and-tests):

```csharp
static CardVerifiableCertificate CreateTerminalCertificate(AsymmetricKeyParameter terminalPublicKey, AsymmetricKeyParameter verifierPrivateKey) =>
    CVCertificateBuilder.CreateCertificate(terminalPublicKey, verifierPrivateKey, "SHA256withECDSA",
        new CVCPrincipal("UT", "DVTEST", "00001"), new CVCPrincipal("UT", "ISTEST", "00001"),
        new CVCAuthorizationTemplate(CVCAuthorizationTemplate.Role.Is, CVCAuthorizationTemplate.Permission.ReadAccessDg3),
        new DateOnly(2026, 1, 1), new DateOnly(2027, 1, 1));
```
