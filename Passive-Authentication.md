Passive Authentication checks that the data was signed by the state that issued the document. It needs nothing from the chip beyond the files already read. There are three steps, and all three are needed:

1. the hash of each data group is the one in EF.SOD;
2. the signature of EF.SOD is valid, with the Document Signer certificate inside it;
3. that certificate was issued by the country (CSCA), and you trust the CSCA certificate.

The library gives the parts of EF.SOD; the decision, and the certificates to trust, belong to the application. The examples use Bouncy Castle, which comes with the package.

## 1. The hashes

`files` is the dictionary of [Reading files](Reading-files), with the bytes of each data group by number:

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

Two more things to consider:

* **Dates.** A Document Signer certificate is used for some months, and the documents last for years. What matters is that it was valid when the document was issued, not today.
* **Revocation.** Countries also publish a list of revoked certificates (CRL).

[`CscaTrustStore.cs`](https://github.com/spallaro/nMRTD/blob/main/nMRTD.Cli/CscaTrustStore.cs), in the command-line tool, loads certificates, master lists and CRLs, and checks all this.

## All together

```csharp
static bool IsAuthentic(SODFile sod, IReadOnlyDictionary<int, byte[]> files, IEnumerable<X509Certificate> trustedCscas) =>
    HashesMatch(sod, files)
    && IsSignatureValid(sod)
    && IsIssuedByTrustedCsca(sod.GetDocSigningCertificate()!, trustedCscas);
```

`true` means that the data is what the state signed. It doesn't mean that the chip is the original one: see [Chip and Active Authentication](Chip-and-Active-Authentication).
