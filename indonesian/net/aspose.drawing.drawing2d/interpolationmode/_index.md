---
title: "Enum InterpolationMode"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Enum Aspose.Drawing.Drawing2D.InterpolationMode. Enumerasi InterpolationMode menentukan algoritma yang digunakan saat gambar diskalakan atau diputar."
type: docs
weight: 280
url: /id/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

The InterpolationMode enumeration specifies the algorithm that is used when images are scaled or rotated.

```csharp
public enum InterpolationMode
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| Invalid | `-1` | Setara dengan elemen Invalid dari enumerasi QualityMode. |
| Default | `0` | Menentukan mode default. |
| Low | `1` | Menentukan interpolasi kualitas rendah. |
| High | `2` | Menentukan interpolasi kualitas tinggi. |
| Bilinear | `3` | Menentukan interpolasi bilinear. Tidak ada prefiltering yang dilakukan. Mode ini tidak cocok untuk memperkecil gambar di bawah 50 persen dari ukuran aslinya. |
| Bicubic | `4` | Menentukan interpolasi bikubik. Tidak ada prefiltering yang dilakukan. Mode ini tidak cocok untuk memperkecil gambar di bawah 25 persen dari ukuran aslinya. |
| NearestNeighbor | `5` | Menentukan interpolasi tetangga terdekat. |
| HighQualityBilinear | `6` | Menentukan interpolasi bilinear berkualitas tinggi. Prefiltering dilakukan untuk memastikan pengecilan berkualitas tinggi. |
| HighQualityBicubic | `7` | Menentukan interpolasi bikubik berkualitas tinggi. Prefiltering dilakukan untuk memastikan pengecilan berkualitas tinggi. Mode ini menghasilkan gambar yang diubah dengan kualitas tertinggi. |

### Lihat Juga

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


