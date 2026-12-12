An electronic travel document has a contactless chip with the data printed on it, the photo, and a signature of the state that issued it. ICAO Doc 9303 defines the files, the protocols and the signature, so the same code reads the passport of any country, and the identity cards that follow it.

## The files

The passport application holds the Logical Data Structure (LDS):

| File | Content | Class |
|------|---------|-------|
| EF.COM | The versions and the list of the data groups present | `COMFile` |
| EF.SOD | The hash of every data group, signed by the issuer | `SODFile` |
| DG1 | The MRZ | `DG1File` |
| DG2 | The face | `DG2File` |
| DG3, DG4 | Fingerprints, irises: protected by Terminal Authentication | `DG3File`, `DG4File` |
| DG5, DG6, DG7 | Displayed portrait, reserved, displayed signature | `DG5File`, `DG6File`, `DG7File` |
| DG8, DG9, DG10 | Machine-assisted security features | none |
| DG11, DG12 | Additional details of the person and of the document | `DG11File`, `DG12File` |
| DG13 | Data defined by the issuer | `DG13File` |
| DG14 | Security information: Chip and Terminal Authentication | `DG14File` |
| DG15 | The Active Authentication public key | `DG15File` |
| DG16 | Persons to notify | `DG16File` |

DG1, DG2, EF.COM and EF.SOD are in every document; the others depend on the country and on the year.

Outside the application, in the master file, there are EF.CardAccess (the PACE parameters, readable without a key) and in some documents EF.CardSecurity, EF.ATR/INFO and EF.DIR.

## The access key

The chip does not give its data to whoever passes nearby: the reader must first show that it has seen the document. The key comes from what is printed on it:

* the **MRZ**: the document number, the date of birth and the date of expiry;
* the **CAN**, the 6 digits on the front of many identity cards and of some passports. It works only with PACE.

## What each check proves

Having read the data says nothing about it: a chip with invented data can be read like a real one. Each check answers a different question.

| Check | What it proves | What it doesn't |
|-------|----------------|-----------------|
| [BAC or PACE](Access-control) | The reader knows the key; the exchange is encrypted | That the document is genuine |
| [Passive Authentication](Passive-Authentication) | The data was signed by the issuing state, and has not changed | That the chip is the original one: the files can be copied with their signature |
| [Chip Authentication](Chip-and-Active-Authentication) | The chip holds the private key of DG14: it is not a copy | That DG14 is genuine, without Passive Authentication |
| [Active Authentication](Chip-and-Active-Authentication) | The same, with the key of DG15 | The same, for DG15 |
| [Terminal Authentication](Terminal-Authentication) | To the chip, that the reader may read the fingerprints | Anything about the document |

So a verification needs both Passive Authentication, up to the certificate of the country, and Chip or Active Authentication where the document has them. That the person in front of you is the holder is a further question, answered by comparing the face.

## The order

1. Open the document, and read EF.CardAccess.
2. PACE, then select the application; or select it, then BAC.
3. Read the data groups and EF.SOD.
4. Passive Authentication, on the bytes read.
5. Chip Authentication, then read a file not read before, such as EF.COM, with the new keys.
6. Terminal Authentication, with the certificates of an inspection system, and then DG3 and DG4.
7. Active Authentication, last: if it fails, some chips end the session.

`PassportService` does the exchanges with the chip and the LDS classes parse the files. Whether the result is good enough is for the application to say: which CSCA certificates to trust, and what to do with a document that offers fewer checks.

The data of a document is personal data, and the face and the fingerprints are biometric data: keep only what is needed, and not in the logs (see [Logging](Logging)).
