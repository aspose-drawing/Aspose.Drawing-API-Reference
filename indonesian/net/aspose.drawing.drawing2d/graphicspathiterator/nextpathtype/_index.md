---
title: "GraphicsPathIterator.NextPathType"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPathIterator. Mendapatkan indeks awal dan indeks akhir dari grup titik data berikutnya yang semuanya memiliki tipe yang sama."
type: docs
weight: 90
url: /id/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Mengambil indeks mulai dan indeks akhir dari grup titik data berikutnya yang semuanya memiliki tipe yang sama.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| pathType | Byte& | [out] Menerima tipe titik yang dibagikan oleh semua titik dalam grup. Tipe yang mungkin dapat diambil dari enumerasi PathPointType. |
| startIndex | Int32& | [out] Menerima indeks awal dari grup titik. |
| endIndex | Int32& | [out] Menerima indeks akhir dari grup titik. |

### Nilai Kembalian

Metode ini mengembalikan jumlah titik data dalam grup. Jika tidak ada lagi grup dalam jalur, metode ini mengembalikan 0.

### Lihat Juga

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


