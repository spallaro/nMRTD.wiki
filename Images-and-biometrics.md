DG2 has the photo of the holder; DG3 and DG4 have fingerprints and irises, where they exist. The images are given as they are in the document, not decoded:

| `GetMimeType()` | Format |
|-----------------|--------|
| `image/jpeg` | JPEG |
| `image/jp2` | JPEG 2000, common in DG2 |
| `image/x-wsq` | WSQ, for fingerprints |

.NET has no decoder for JPEG 2000 and WSQ: to show those images, use a library that has one.

## The face

Two standards describe the images: ISO/IEC 19794, in most documents, and ISO/IEC 39794, in the newer ones. `GetSubRecords` gives the records of either:

```csharp
using nMRTD.Lds.Iso19794;
using nMRTD.Lds.Iso39794;

static IEnumerable<ImageInfo> GetFaceImages(DG2File dg2)
{
    foreach (var record in dg2.GetSubRecords())
    {
        if (record is FaceInfo face)
        {
            foreach (FaceImageInfo image in face.GetFaceImageInfos())
            {
                yield return image;
            }
        }
        else if (record is FaceImageDataBlock block)
        {
            foreach (FaceImageRepresentationBlock image in block.GetRepresentationBlocks())
            {
                yield return image;
            }
        }
    }
}
```

```csharp
var dg2 = new DG2File(new MemoryStream(ReadFile(service, PassportService.EF_DG2)!));
foreach (ImageInfo image in GetFaceImages(dg2))
{
    Console.WriteLine($"{image.GetMimeType()}, {image.GetImageLength()} bytes");

    using Stream content = image.GetImageInputStream();
    using var copy = new MemoryStream();
    content.CopyTo(copy);
    byte[] bytes = copy.ToArray();
}
```

`GetEncodingType` says which standard the file uses. `GetFaceInfos` is obsolete: it returns only the ISO/IEC 19794 records, so with the other standard the list is empty.

`FaceImageInfo` also has what the document says of the photo: `GetWidth`, `GetHeight`, `GetEyeColor`, `GetHairColor`, `GetFeaturePoints`, `GetQuality`. Most of these are left unspecified by the issuers.

## Fingerprints and irises

They can be read only after [Terminal Authentication](Terminal-Authentication). The classes work the same way:

```csharp
static void ListFingerprints(byte[] dg3Bytes)
{
    foreach (var record in new DG3File(new MemoryStream(dg3Bytes)).GetSubRecords())
    {
        if (record is FingerInfo finger)
        {
            foreach (FingerImageInfo image in finger.GetFingerImageInfos())
            {
                Console.WriteLine($"Position {image.GetPosition()}: {image.GetMimeType()}");
            }
        }
        else if (record is FingerImageDataBlock block)
        {
            foreach (FingerImageRepresentationBlock image in block.GetRepresentationBlocks())
            {
                Console.WriteLine($"Position {image.GetPosition()}: {image.GetMimeType()}");
            }
        }
    }
}
```

For the irises of DG4 the records are `IrisInfo`, with the images in `GetIrisBiometricSubtypeInfos()` and then `GetIrisImageInfos()`, or `IrisImageDataBlock`.

A document without fingerprints can have a DG3 with no records.

## Displayed images

DG5 (the displayed portrait) and DG7 (the displayed signature) hold images without any other data:

```csharp
if (ReadFile(service, PassportService.EF_DG7) is { } dg7Bytes)
{
    foreach (DisplayedImageInfo signature in new DG7File(new MemoryStream(dg7Bytes)).GetImages())
    {
        Console.WriteLine($"{signature.GetMimeType()}, {signature.GetImageLength()} bytes");
    }
}
```
