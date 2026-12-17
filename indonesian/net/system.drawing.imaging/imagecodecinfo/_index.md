---
title: "Kelas ImageCodecInfo"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Imaging.ImageCodecInfo. Kelas ImageCodecInfo menyediakan anggota penyimpanan dan metode yang diperlukan untuk mengambil semua informasi relevan tentang enkoder dan dekoder gambar yang terpasang yang disebut codec. Tidak dapat diwariskan."
type: docs
weight: 740
url: /id/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Kelas ImageCodecInfo menyediakan anggota penyimpanan dan metode yang diperlukan untuk mengambil semua informasi relevan tentang encoder dan decoder gambar yang terinstal (disebut codec). Tidak dapat diwarisi.

```csharp
public sealed class ImageCodecInfo
```

## Properti

| Nama | Description |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Mendapatkan atau mengatur struktur Guid yang berisi GUID yang mengidentifikasi codec tertentu. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Mendapatkan atau mengatur string yang berisi nama codec. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Mendapatkan atau mengatur string yang berisi ekstensi nama file yang digunakan dalam codec. Ekstensi dipisahkan dengan titik koma. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Mendapatkan atau mengatur string yang menjelaskan format file codec. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Mendapatkan atau mengatur struktur Guid yang berisi GUID yang mengidentifikasi format codec. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Mendapatkan atau mengatur string yang berisi tipe Multipurpose Internet Mail Extensions (MIME) codec. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Mendapatkan atau mengatur array dua dimensi byte yang dapat digunakan sebagai filter. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Mendapatkan atau mengatur array dua dimensi byte yang mewakili tanda tangan codec. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Mendapatkan atau mengatur nomor versi codec. |

## Metode

| Nama | Description |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Mengembalikan array objek ImageCodecInfo yang berisi informasi tentang decoder gambar yang dibangun dalam GDI+. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | Mengembalikan array objek ImageCodecInfo yang berisi informasi tentang encoder gambar yang dibangun dalam GDI+. |

### Lihat Juga

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


