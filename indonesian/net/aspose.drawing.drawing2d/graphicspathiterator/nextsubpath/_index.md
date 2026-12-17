---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPathIterator. Memindahkan GraphicsPathIterator ke subpath berikutnya dalam path. Indeks mulai dan indeks akhir dari subpath berikutnya terdapat dalam parameter out."
type: docs
weight: 100
url: /id/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Memindahkan [`GraphicsPathIterator`](../) ke subpath berikutnya dalam path. Indeks mulai dan indeks akhir dari subpath berikutnya terdapat dalam parameter [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| startIndex | Int32& | [out] Menerima indeks mulai dari subpath berikutnya. |
| endIndex | Int32& | [out] Menerima indeks akhir dari subpath berikutnya. |
| isClosed | Boolean& | [out] Menunjukkan apakah subpath tertutup. |

### Nilai Kembalian

Jumlah titik data dalam gambar (subpath) yang diambil. Jika tidak ada lagi gambar yang dapat diambil, nilai nol dikembalikan.

### Lihat Juga

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Mendapatkan gambar (subpath) berikutnya dari path yang terkait dengan [`GraphicsPathIterator`](../) ini.

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| path | GraphicsPath | Sebuah [`GraphicsPath`](../../graphicspath/) yang akan memiliki titik datanya diatur agar cocok dengan titik data dari gambar (subpath) yang diambil untuk iterator ini. |
| isClosed | Boolean& | [out] Menunjukkan apakah subpath saat ini tertutup. Nilainya true jika gambar tertutup, jika tidak false. |

### Nilai Kembalian

Jumlah titik data dalam gambar (subpath) yang diambil. Jika tidak ada lagi gambar yang dapat diambil, nilai nol dikembalikan.

### Lihat Juga

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


