---
title: "Kelas ImageCodecInfo"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Imaging.ImageCodecInfo. Kelas ImageCodecInfo menyediakan anggota penyimpanan dan metode yang diperlukan untuk mengambil semua informasi relevan tentang enkoder dan dekoder gambar yang terpasang yang disebut codec. Tidak dapat diwarisi."
type: docs
weight: 720
url: /id/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Kelas ImageCodecInfo menyediakan anggota penyimpanan dan metode yang diperlukan untuk mengambil semua informasi relevan tentang encoder dan decoder gambar yang terinstal (disebut codec). Tidak dapat diwarisi.

```csharp
public sealed class ImageCodecInfo
```

## Properti

| Nama | Description |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Mendapatkan atau mengatur struktur Guid yang berisi GUID yang mengidentifikasi codec tertentu. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Mendapatkan atau mengatur string yang berisi nama codec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Mendapatkan atau mengatur string yang berisi ekstensi nama file yang digunakan dalam codec. Ekstensi dipisahkan dengan titik koma. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Mendapatkan atau mengatur string yang menjelaskan format file codec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Mendapatkan atau mengatur struktur Guid yang berisi GUID yang mengidentifikasi format codec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Mendapatkan atau mengatur string yang berisi tipe Multipurpose Internet Mail Extensions (MIME) codec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Mendapatkan atau mengatur array dua dimensi byte yang dapat digunakan sebagai filter. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Mendapatkan atau mengatur array dua dimensi byte yang mewakili tanda tangan codec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Mendapatkan atau mengatur nomor versi codec. |

## Metode

| Nama | Description |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Mengembalikan array objek ImageCodecInfo yang berisi informasi tentang decoder gambar yang dibangun dalam GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Mengembalikan array objek ImageCodecInfo yang berisi informasi tentang encoder gambar yang dibangun dalam GDI+. |

### Lihat Juga

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


