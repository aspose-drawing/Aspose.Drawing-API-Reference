---
title: "Kelas GraphicsPathIterator"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Drawing2D.GraphicsPathIterator. Menyediakan kemampuan untuk mengiterasi subpath dalam GraphicsPath dan menguji jenis bentuk yang terdapat di setiap subpath. Kelas ini tidak dapat diwariskan."
type: docs
weight: 240
url: /id/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Memberikan kemampuan untuk mengiterasi subpath dalam GraphicsPath dan menguji jenis bentuk yang terdapat di setiap subpath. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Menginisialisasi instance baru dari kelas `GraphicsPathIterator`. |

## Properti

| Nama | Description |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Mengambil jumlah titik dalam path. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Mengambil jumlah subpath dalam path. |

## Metode

| Nama | Description |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Menyalin properti GraphicsPath.PathPoints dan array properti GraphicsPath.PathTypes dari [`GraphicsPath`](../graphicspath/) yang terkait ke dalam dua array yang ditentukan. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mereset sumber daya yang tidak dikelola. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Menyalin properti GraphicsPath.PathPoints dan array properti GraphicsPath.PathTypes dari [`GraphicsPath`](../graphicspath/) yang terkait ke dalam dua array yang ditentukan. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Menunjukkan apakah jalur yang terkait dengan `GraphicsPathIterator` ini mengandung kurva. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Objek `GraphicsPathIterator` ini memiliki objek [`GraphicsPath`](../graphicspath/) yang terkait dengannya. Metode ini meningkatkan [`GraphicsPath`](../graphicspath/) yang terkait ke penanda berikutnya dalam jalurnya dan menyalin semua titik yang berada di antara penanda saat ini dan penanda berikutnya (atau akhir jalur) ke objek [`GraphicsPath`](../graphicspath/) kedua yang diberikan sebagai parameter. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Meningkatkan `GraphicsPathIterator` ke penanda berikutnya dalam jalur dan mengembalikan indeks mulai dan berhenti melalui parameter [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Mengambil indeks mulai dan indeks akhir dari grup titik data berikutnya yang semuanya memiliki tipe yang sama. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Mendapatkan figur berikutnya (subpath) dari jalur yang terkait dengan `GraphicsPathIterator` ini. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Memindahkan `GraphicsPathIterator` ke subpath berikutnya dalam jalur. Indeks mulai dan indeks akhir dari subpath berikutnya terdapat dalam parameter [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Mengembalikan `GraphicsPathIterator` ini ke awal jalur yang terkait. |

### Lihat Juga

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


