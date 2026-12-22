Passive Authentication checks that the data was signed by the state that issued the document. It needs nothing from the chip beyond the files already read. There are three steps, and all three are needed:

1. the hash of each data group is the one in EF.SOD;
2. the signature of EF.SOD is valid, with the Document Signer certificate inside it;
3. that certificate was issued by the country (CSCA), and you trust the CSCA certificate.

`nMRTD.Verification` runs them. The certificates to trust belong to the application: none is included. `files` is the dictionary of [Reading files](Reading-files), with the bytes of each data group by number:

```csharp
using nMRTD.Verification;

CscaTrustStore trusted = CscaTrustStore.Load("csca"); // a folder of certificates, master lists and CRLs
PassiveAuthenticationResult result = PassiveAuthentication.Verify(sod, files, trusted);
Console.WriteLine(result.IsAuthentic ? "The data is authentic." : "The data is NOT authentic.");
```

`IsAuthentic` is `true` only if every data group given has the hash in EF.SOD, the signature is valid, and the certificate was issued by a trusted CSCA and is not revoked, and that CSCA is of the state that DG1 says issued the document. Without trusted certificates it is always `false`. The result says how each step went:

| Member | Description |
|--------|-------------|
| `DataGroups` | For each data group: `Match`, `Mismatch`, `NotInSod` or `NotVerifiable`. |
| `DataGroupsNotGiven` | Those with a hash in EF.SOD that were not given. Only DG3 and DG4 are expected here. If DG14 or DG15 is, the chip may be a copy that hides them. |
| `Signature`, `SignatureAlgorithm`, `SignatureDetail` | The signature of EF.SOD. |
| `DocumentSigner`, `DocumentSignerStatus`, `Csca` | The certificate that signed, and the one that issued it. |
| `Revocation`, `RevocationDetail` | `NoCrl` and `CrlInvalid` don't make `IsAuthentic` false: decide if you accept them. |
| `IssuingState`, `IssuingStateStatus` | The state in DG1, and whether it is the country of the CSCA: otherwise a trusted country could sign documents of another one. `NotVerifiable` if the code is not a known one. Give DG1, or it is not checked. |
| `IsDataGroupSigned(int number)` | Whether the signature covers a data group: see [Chip and Active Authentication](Chip-and-Active-Authentication). |

A false document gives a result, not an exception. `Warnings` of `CscaTrustStore` has the files that could not be read.

The rest of this page shows the same steps one by one, with Bouncy Castle, which comes with the package. They are useful to understand them, or with the versions up to 0.10.1, which don't have `nMRTD.Verification`.

## 1. The hashes

```csharp
using System.Security.Cryptography;
using Org.BouncyCastle.Security;

static bool HashesMatch(SODFile sod, IReadOnlyDictionary<int, byte[]> files)
{
    var expected = sod.GetDataGroupHashes();
    foreach (var (number, bytes) in files)
    {
        byte[] actual = DigestUtilities.CalculateDigest(sod.GetDigestAlgorithm(), bytes);
        if (!expected.TryGetValue(number, out byte[]? hash) || !CryptographicOperations.FixedTimeEquals(actual, hash))
        {
            return false;
        }
    }
    return true;
}
```

A data group without a hash in EF.SOD is not signed: here it fails the check. Some genuine documents have one; if you accept them, don't use the content of that data group.

The check covers the files that were read. If a data group has a hash in EF.SOD and could not be read, find out why: only DG3 and DG4 are expected to be protected.

The bytes must be those read from the chip. Parsing a file and encoding it again can give different bytes, and another hash.

## 2. The signature

```csharp
using Org.BouncyCastle.Asn1.Pkcs;
using Org.BouncyCastle.Crypto;
using Org.BouncyCastle.Crypto.Engines;
using Org.BouncyCastle.Crypto.Signers;

static bool IsSignatureValid(SODFile sod)
{
    var certificate = sod.GetDocSigningCertificate();
    if (certificate == null)
    {
        return false;
    }

    byte[] signedContent;
    try
    {
        signedContent = sod.GetEContent();
    }
    catch (IOException)
    {
        return false;
    }

    ISigner signer;
    if (sod.GetDigestEncryptionAlgorithmParams() is { } pss)
    {
        IDigest content = DigestUtilities.GetDigest(pss.HashAlgorithm.Algorithm);
        var mask = Org.BouncyCastle.Asn1.X509.AlgorithmIdentifier.GetInstance(pss.MaskGenAlgorithm.Parameters);
        signer = new PssSigner(new RsaBlindedEngine(), content, DigestUtilities.GetDigest(mask.Algorithm),
            pss.SaltLength.IntValueExact, PssSigner.TrailerImplicit);
    }
    else
    {
        signer = SignerUtilities.GetSigner(sod.GetDigestEncryptionAlgorithm());
    }

    signer.Init(false, certificate.GetPublicKey());
    signer.BlockUpdate(signedContent, 0, signedContent.Length);
    return signer.VerifySignature(sod.GetEncryptedDigest());
}
```

`GetEContent` returns the bytes that were signed. It also checks that the hashes are the ones covered by the signature, and throws `IOException` if they are not: that is a failed check, not a read error.

RSASSA-PSS has its parameters apart, in `GetDigestEncryptionAlgorithmParams`; for the other algorithms it returns `null`.

## 3. The certificate of the country

Until here anybody could have made the document, with a certificate of their own. The last step looks for the CSCA that issued the Document Signer certificate, among those you trust:

```csharp
using Org.BouncyCastle.X509;

static bool IsIssuedByTrustedCsca(X509Certificate documentSigner, IEnumerable<X509Certificate> trustedCscas)
{
    foreach (X509Certificate csca in trustedCscas.Where(c => c.SubjectDN.Equivalent(documentSigner.IssuerDN)))
    {
        try
        {
            documentSigner.Verify(csca.GetPublicKey());
            return true;
        }
        catch (GeneralSecurityException)
        {
            // Another key of the same country: try the next certificate.
        }
    }
    return false;
}
```

A country has several CSCA certificates with the same name, one for each key it has used, so all of them are tried.

The CSCA certificates are published by the countries, or collected in master lists, such as the one of the ICAO. Nothing in the document can replace them. Get them from a source you trust, and keep them up to date.

Three more things to consider:

* **Country.** If you trust several countries, compare the one of the CSCA (`C=`) with the issuing state in DG1.
* **Dates.** A Document Signer certificate is used for some months, and the documents last for years. What matters is that it was valid when the document was issued, not today.
* **Revocation.** Countries also publish a list of revoked certificates (CRL). If the CSCA has changed name, the list issued under the new name also covers the certificates of the old one. The proof that it is the same CSCA is in the link certificates between the two names: put them in the folder too, with the CSCA certificate of the new name, or the result is `NoCrl`. The versions up to 0.11.0 always give `NoCrl` in this case.

`CscaTrustStore` loads certificates, master lists and CRLs, and checks all this.

## All together

```csharp
static bool IsAuthentic(SODFile sod, IReadOnlyDictionary<int, byte[]> files, IEnumerable<X509Certificate> trustedCscas) =>
    HashesMatch(sod, files)
    && IsSignatureValid(sod)
    && IsIssuedByTrustedCsca(sod.GetDocSigningCertificate()!, trustedCscas);
```

`true` means that the data is what the state signed. It doesn't mean that the chip is the original one: see [Chip and Active Authentication](Chip-and-Active-Authentication).
