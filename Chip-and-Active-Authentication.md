The files of a document can be copied to another chip, together with their signature, and [Passive Authentication](Passive-Authentication) would still succeed. A private key that never leaves the chip can't be copied. These two protocols prove that the chip has it; a document can have one of them, both or neither.

The public key is in DG14 or DG15. It proves something only if Passive Authentication succeeded and covered that data group: otherwise a copy could bring a key of its own.

## With nMRTD.Verification

`passive` is the result of [Passive Authentication](Passive-Authentication):

```csharp
using nMRTD.Verification;

DG14File? dg14 = files.TryGetValue(14, out byte[]? bytes14) ? new DG14File(new MemoryStream(bytes14)) : null;
DG15File? dg15 = files.TryGetValue(15, out byte[]? bytes15) ? new DG15File(new MemoryStream(bytes15)) : null;

ChipAuthenticationResult chip = ChipAuthentication.Perform(service, dg14);
Console.WriteLine($"Chip Authentication: {chip.Status}, with a signed key: {passive.IsDataGroupSigned(14)}");

if (chip.Status != ChipProofStatus.Failed)
{
    ActiveAuthenticationResult active = ActiveAuthentication.Perform(service, dg15, dg14);
    Console.WriteLine($"Active Authentication: {active.Status}, with a signed key: {passive.IsDataGroupSigned(15)}");
}
```

| Status | Meaning |
|--------|---------|
| `Succeeded` | The chip has the private key. It is the original only if the key is signed and the document is authentic. |
| `Failed` | It didn't prove it: it may be a copy. `Error` has the reason, if there is one; a bad contact can be the cause too, so try again. |
| `NotAvailable` | The document doesn't have the protocol. |
| `NotVerifiable` | The answer can't be checked. For Chip Authentication, `shouldCheckMac` was `false`. |

If the document is taken away, a `CardServiceException` is thrown. After a failed Chip Authentication nothing more can be read. `Agreement` is for [Terminal Authentication](Terminal-Authentication), if it follows.

### PACE with Chip Authentication Mapping

With this mapping the proof comes during PACE, and the public key is in EF.CardSecurity, a signed file outside the passport application. Not in the versions up to 0.11.0. Read the file after PACE and before `SendSelectApplet`:

```csharp
static PaceChipAuthenticationResult AuthenticateWithPace(PassportService service, IAccessKeySpec key, PACEInfo info, object parameters, CscaTrustStore trusted)
{
    PACEResult pace = service.DoPace(key, info.GetObjectIdentifier(), parameters, info.GetParameterId());
    byte[]? cardSecurity = pace is PACECAMResult ? service.ReadMasterFileBytes(PassportService.EF_CARD_SECURITY) : null;
    service.SendSelectApplet(true);
    return PaceChipAuthentication.Verify(pace, cardSecurity, trusted);
}
```

`Status` has the same values as above; it is `NotAvailable` with another mapping. `Succeeded` alone proves nothing, because anybody can write an EF.CardSecurity with a key of their own. When Passive Authentication is done, `IsChipOf(passive)` is the answer: the document is authentic, the chip has the key, and who signed EF.CardSecurity is trusted, not revoked and of the same country.

The rest of this page shows how it is done, also for the versions up to 0.10.1, which don't have `nMRTD.Verification`.

## Chip Authentication

```csharp
using nMRTD.Protocol;

static EACCAResult? DoChipAuthentication(PassportService service, byte[] dg14Bytes)
{
    var infos = new DG14File(new MemoryStream(dg14Bytes)).GetSecurityInfos();
    ChipAuthenticationPublicKeyInfo? key = infos.OfType<ChipAuthenticationPublicKeyInfo>().FirstOrDefault();
    if (key == null)
    {
        return null;
    }

    ChipAuthenticationInfo? info = infos.OfType<ChipAuthenticationInfo>()
        .FirstOrDefault(i => Equals(i.GetKeyId(), key.GetKeyId()));

    return service.DoEACCA(key.GetKeyId(), info?.GetObjectIdentifier(), key.GetObjectIdentifier(), key.GetSubjectPublicKey());
}
```

`DoEACCA` agrees on new session keys with the chip, but its return is not yet the proof. A chip without the private key has other session keys, and that shows with the next command. So read afterwards a file that has not been read yet; EF.COM is kept for this:

```csharp
if (ReadFile(service, PassportService.EF_DG14) is { } dg14Bytes
    && DoChipAuthentication(service, dg14Bytes) != null)
{
    using Stream proof = service.GetInputStream(PassportService.EF_COM, PassportService.DefaultMaxBlocksize);
    var com = new COMFile(proof);
    Console.WriteLine($"The chip is genuine. LDS {com.GetLDSVersion()}");
}
```

If the keys are different, a `CardServiceException` is thrown. **A file already read proves nothing**: `PassportService` keeps what it has read, so no command would be sent, and a copy would pass. `shouldCheckMac` must be `true`.

Keep the `EACCAResult` if [Terminal Authentication](Terminal-Authentication) follows.

## Active Authentication

The chip signs 8 random bytes with the private key of DG15. `DoAA` carries the challenge and the response; the signature is to be verified:

```csharp
using System.Security.Cryptography;
using Org.BouncyCastle.Crypto;

static bool DoActiveAuthentication(PassportService service, AsymmetricKeyParameter publicKey, string? algorithm)
{
    byte[] challenge = RandomNumberGenerator.GetBytes(8);
    byte[]? response = service.DoAA(publicKey, null, algorithm ?? "", challenge).GetResponse();
    return response != null && IsResponseValid(publicKey, algorithm, challenge, response);
}
```

With an RSA key the signature follows ISO/IEC 9796-2, and the hash is found by trying; with an elliptic curve key it is ECDSA, with the two numbers one after the other, and the hash is named in DG14:

```csharp
using nMRTD;
using Org.BouncyCastle.Crypto.Digests;
using Org.BouncyCastle.Crypto.Engines;
using Org.BouncyCastle.Crypto.Parameters;
using Org.BouncyCastle.Crypto.Signers;
using Org.BouncyCastle.Security;

static bool IsResponseValid(AsymmetricKeyParameter publicKey, string? algorithm, byte[] challenge, byte[] response)
{
    if (publicKey is ECPublicKeyParameters && algorithm != null)
    {
        string mnemonic = ActiveAuthenticationInfo.LookupMnemonicByOID(algorithm);
        byte[] hash = DigestUtilities.CalculateDigest(Util.InferDigestAlgorithmFromSignatureAlgorithm(mnemonic), challenge);
        int half = response.Length / 2;
        var ecdsa = new ECDsaSigner();
        ecdsa.Init(false, publicKey);
        return ecdsa.VerifySignature(hash,
            new Org.BouncyCastle.Math.BigInteger(1, response[..half]),
            new Org.BouncyCastle.Math.BigInteger(1, response[half..]));
    }

    if (publicKey is RsaKeyParameters)
    {
        (IDigest Digest, bool IsImplicit)[] candidates =
        [
            (new Sha1Digest(), true), (new Sha1Digest(), false), (new Sha224Digest(), false),
            (new Sha256Digest(), false), (new Sha384Digest(), false), (new Sha512Digest(), false),
        ];
        foreach (var (digest, isImplicit) in candidates)
        {
            try
            {
                var signer = new Iso9796d2Signer(new RsaEngine(), digest, isImplicit);
                signer.Init(false, publicKey);
                signer.UpdateWithRecoveredMessage(response);
                signer.BlockUpdate(challenge, 0, challenge.Length);
                if (signer.VerifySignature(response))
                {
                    return true;
                }
            }
            catch (Exception e) when (e is InvalidCipherTextException or InvalidOperationException)
            {
                // Not this hash: try the next one.
            }
        }
    }

    return false;
}
```

The algorithm for ECDSA comes from `ActiveAuthenticationInfo`:

```csharp
if (ReadFile(service, PassportService.EF_DG15) is { } dg15Bytes)
{
    AsymmetricKeyParameter publicKey = new DG15File(new MemoryStream(dg15Bytes)).GetPublicKey()!;
    string? algorithm = ReadFile(service, PassportService.EF_DG14) is { } security
        ? new DG14File(new MemoryStream(security)).GetSecurityInfos()
            .OfType<ActiveAuthenticationInfo>().FirstOrDefault()?.GetSignatureAlgorithmOID()
        : null;
    Console.WriteLine(DoActiveAuthentication(service, publicKey, algorithm) ? "The chip is genuine." : "The check failed.");
}
```

An elliptic curve key without an `ActiveAuthenticationInfo` doesn't say which hash it uses. Here that gives `false`, but the meaning is "can't be verified", not "copied".

Do it last, after everything else has been read: a chip can end the session when it refuses the command.

## Neither

Many documents, above all the older ones, have neither DG14 with a key nor DG15. Then a copy can't be told from the original by the chip alone. To know that the files are missing, and have not been removed, look at the list in EF.SOD, which is signed.
