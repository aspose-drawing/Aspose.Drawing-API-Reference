---
title: "Enum CopyPixelOperation"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.CopyPixelOperation enum. Menentukan bagaimana warna sumber dalam operasi penyalinan piksel digabungkan dengan warna tujuan untuk menghasilkan warna akhir"
type: docs
weight: 90
url: /id/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Menentukan bagaimana warna sumber dalam operasi menyalin piksel digabungkan dengan warna tujuan untuk menghasilkan warna akhir.

```csharp
public enum CopyPixelOperation
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Bitmap tidak dicerminkan. |
| Blackness | `66` | Area tujuan diisi dengan menggunakan warna yang terkait dengan indeks 0 dalam palet fisik. (Warna ini hitam untuk palet fisik default.) |
| NotSourceErase | `1114278` | Warna sumber dan tujuan digabungkan menggunakan operator Boolean `OR`, dan kemudian warna hasilnya dibalik. |
| NotSourceCopy | `3342344` | Area sumber yang dibalik disalin ke tujuan. |
| SourceErase | `4457256` | Warna yang dibalik dari area tujuan digabungkan dengan warna area sumber menggunakan operator Boolean `AND`. |
| DestinationInvert | `5570569` | Area tujuan dibalik. |
| PatInvert | `5898313` | Warna kuas yang saat ini dipilih dalam konteks perangkat tujuan digabungkan dengan warna tujuan menggunakan operator Boolean `XOR`. |
| SourceInvert | `6684742` | Warna area sumber dan tujuan digabungkan menggunakan operator Boolean `XOR`. |
| SourceAnd | `8913094` | Warna area sumber dan tujuan digabungkan menggunakan operator Boolean `AND`. |
| MergePaint | `12255782` | Warna area sumber yang dibalik digabungkan dengan warna area tujuan menggunakan operator Boolean `OR`. |
| MergeCopy | `12583114` | Warna area sumber digabungkan dengan warna kuas yang dipilih dalam konteks perangkat tujuan menggunakan operator Boolean `AND`. |
| SourceCopy | `13369376` | Area sumber disalin langsung ke area tujuan. |
| SourcePaint | `15597702` | Warna area sumber dan tujuan digabungkan menggunakan operator Boolean `OR`. |
| PatCopy | `15728673` | Kuas yang saat ini dipilih dalam konteks perangkat tujuan disalin ke bitmap tujuan. |
| PatPaint | `16452105` | Warna kuas yang saat ini dipilih dalam konteks perangkat tujuan digabungkan dengan warna area sumber yang dibalik menggunakan operator Boolean `OR`. Hasil operasi ini kemudian digabungkan dengan warna area tujuan menggunakan operator Boolean `OR`. |
| Whiteness | `16711778` | Area tujuan diisi dengan menggunakan warna yang terkait dengan indeks 1 dalam palet fisik. (Warna ini putih untuk palet fisik default.) |
| CaptureBlt | `1073741824` | Jendela yang ditumpuk di atas jendela Anda termasuk dalam gambar yang dihasilkan. Secara default, gambar hanya berisi jendela Anda. Perhatikan bahwa ini biasanya tidak dapat digunakan untuk konteks perangkat pencetakan. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


