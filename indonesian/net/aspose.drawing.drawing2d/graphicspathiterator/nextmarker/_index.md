---
title: "GraphicsPathIterator.NextMarker"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPathIterator. Meningkatkan GraphicsPathIterator ke penanda berikutnya dalam path dan mengembalikan indeks mulai dan berhenti melalui parameter out."
type: docs
weight: 80
url: /id/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Meningkatkan [`GraphicsPathIterator`](../) ke penanda berikutnya dalam path dan mengembalikan indeks mulai dan berhenti melalui parameter [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| startIndex | Int32& | [out] Referensi integer yang diberikan ke parameter ini menerima indeks titik yang memulai sebuah subpath. |
| endIndex | Int32& | [out] Referensi integer yang diberikan ke parameter ini menerima indeks titik yang mengakhiri subpath yang ditunjuk oleh startIndex. |

### Nilai Kembalian

Jumlah titik antara penanda ini dan penanda berikutnya.

### Lihat Juga

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Objek [`GraphicsPathIterator`](../) ini memiliki objek [`GraphicsPath`](../../graphicspath/) yang terkait dengannya. Metode ini meningkatkan [`GraphicsPath`](../../graphicspath/) yang terkait ke penanda berikutnya dalam path-nya dan menyalin semua titik yang berada di antara penanda saat ini dan penanda berikutnya (atau akhir path) ke objek [`GraphicsPath`](../../graphicspath/) kedua yang diberikan sebagai parameter.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| path | GraphicsPath | Objek [`GraphicsPath`](../../graphicspath/) yang akan menjadi tujuan penyalinan titik. |

### Nilai Kembalian

Jumlah titik antara penanda ini dan penanda berikutnya.

### Lihat Juga

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


