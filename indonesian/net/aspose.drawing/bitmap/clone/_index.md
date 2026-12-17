---
title: "Bitmap.Clone"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode Bitmap. Membuat salinan bagian Bitmap ini yang didefinisikan oleh struktur Rectangle dan dengan enumerasi PixelFormat yang ditentukan"
type: docs
weight: 100
url: /id/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Membuat salinan bagian dari Bitmap ini yang didefinisikan oleh struktur Rectangle dan dengan enumerasi PixelFormat yang ditentukan.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| rect | Rectangle | Mendefinisikan bagian Bitmap ini yang akan disalin. Koordinat relatif terhadap Bitmap ini. |
| format | PixelFormat | Menentukan enumerasi PixelFormat untuk Bitmap tujuan. |

### Nilai Kembalian

Bitmap baru yang dibuat oleh metode ini.

### Lihat Juga

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Membuat salinan bagian dari Bitmap ini yang didefinisikan dengan enumerasi PixelFormat yang ditentukan.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| rect | RectangleF | Mendefinisikan bagian Bitmap ini yang akan disalin. |
| format | PixelFormat | Menentukan enumerasi PixelFormat untuk Bitmap tujuan. |

### Nilai Kembalian

Bitmap yang dibuat oleh metode ini.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| OutOfMemoryException | *rect* berada di luar batas bitmap sumber. |
| ArgumentException | Tinggi atau lebar *rect* adalah 0. |

### Lihat Juga

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


