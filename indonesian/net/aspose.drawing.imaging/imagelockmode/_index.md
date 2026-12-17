---
title: "Enum ImageLockMode"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Menentukan flag yang diteruskan ke parameter flags dari metode LockBits. Metode LockBits mengunci sebagian gambar sehingga Anda dapat membaca atau menulis data piksel"
type: docs
weight: 750
url: /id/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Menentukan flag yang diteruskan ke parameter flags dari metode [`LockBits`](../../aspose.drawing/bitmap/lockbits/). Metode [`LockBits`](../../aspose.drawing/bitmap/lockbits/) mengunci sebagian gambar sehingga Anda dapat membaca atau menulis data piksel.

```csharp
public enum ImageLockMode
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| ReadOnly | `1` | Menentukan bahwa sebagian gambar dikunci untuk pembacaan. |
| WriteOnly | `2` | Menentukan bahwa sebagian gambar dikunci untuk penulisan. |
| ReadWrite | `3` | Menentukan bahwa sebagian gambar dikunci untuk pembacaan atau penulisan. |
| UserInputBuffer | `4` | Menentukan bahwa buffer yang digunakan untuk membaca atau menulis data piksel dialokasikan oleh pengguna. Jika flag ini diatur, parameter *flags* dari metode [`LockBits`](../../aspose.drawing/bitmap/lockbits/) berfungsi sebagai parameter input (dan mungkin juga sebagai parameter output). Jika flag ini dibersihkan, maka parameter *flags* hanya berfungsi sebagai parameter output. |

### Lihat Juga

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


