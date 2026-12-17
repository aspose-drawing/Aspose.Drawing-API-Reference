---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Menyediakan metode callback untuk menentukan kapan metode DrawImage harus membatalkan eksekusi secara prematur dan menghentikan proses menggambar gambar."
type: docs
weight: 510
url: /id/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Menyediakan metode callback untuk menentukan kapan metode [`DrawImage`](../graphics/drawimage/) harus membatalkan eksekusi secara prematur dan menghentikan proses menggambar gambar.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| callbackdata | IntPtr | Penunjuk internal yang menentukan data untuk metode callback. Parameter ini tidak diberikan oleh semua overload [`DrawImage`](../graphics/drawimage/). Anda dapat menguji ketidakhadirannya dengan memeriksa nilai Zero. |

### Nilai Kembalian

Metode ini mengembalikan true jika memutuskan bahwa metode [`DrawImage`](../graphics/drawimage/) harus menghentikan eksekusi secara prematur. Jika tidak, mengembalikan false untuk menunjukkan bahwa metode [`DrawImage`](../graphics/drawimage/) harus melanjutkan eksekusi.

### Lihat Juga

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


