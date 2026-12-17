---
title: "Kelas Region"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Region. Menggambarkan interior bentuk grafis yang terdiri dari persegi panjang dan jalur. Kelas ini tidak dapat diwariskan."
type: docs
weight: 1020
url: /id/net/aspose.drawing/region/
---
## Region class

Menjelaskan interior bentuk grafik yang terdiri dari persegi panjang dan jalur. Kelas ini tidak dapat diwarisi.

```csharp
public sealed class Region : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Region](region/#constructor)() | Menginisialisasi instance baru dari kelas `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Menginisialisasi instance baru dari kelas `Region` dengan GraphicsPath yang ditentukan. |
| [Region](region/#constructor_3)(Rectangle) | Menginisialisasi instance baru dari kelas `Region` dari struktur Rectangle yang ditentukan. |
| [Region](region/#constructor_4)(RectangleF) | Menginisialisasi instance baru dari kelas `Region` dari struktur RectangleF yang ditentukan. |
| [Region](region/#constructor_2)(RegionData) | Menginisialisasi instance baru dari kelas `Region` dari data yang ditentukan. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Membuat salinan tepat dari Region ini. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Memperbarui Region ini untuk berisi bagian dari GraphicsPath yang ditentukan yang tidak berpotongan dengan Region ini. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Memperbarui Region ini untuk berisi bagian dari struktur Rectangle yang ditentukan yang tidak berpotongan dengan Region ini. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Memperbarui Region ini untuk berisi bagian dari struktur RectangleF yang ditentukan yang tidak berpotongan dengan Region ini. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Memperbarui Region ini untuk berisi bagian dari Region yang ditentukan yang tidak berpotongan dengan Region ini. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Region ini. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Menguji apakah Region yang ditentukan identik dengan Region ini pada permukaan gambar yang ditentukan. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Memperbarui Region ini untuk berisi hanya bagian interiornya yang tidak berpotongan dengan GraphicsPath yang ditentukan. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Memperbarui Region ini untuk berisi hanya bagian interiornya yang tidak berpotongan dengan struktur Rectangle yang ditentukan. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Memperbarui Region ini untuk berisi hanya bagian interiornya yang tidak berpotongan dengan struktur RectangleF yang ditentukan. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Memperbarui Region ini untuk berisi hanya bagian interiornya yang tidak berpotongan dengan Region yang ditentukan. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Mendapatkan struktur RectangleF yang mewakili persegi panjang yang membatasi Region ini pada permukaan gambar objek Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Mengembalikan RegionData yang mewakili informasi yang menggambarkan Region ini. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Mengembalikan array struktur RectangleF yang mendekati Region ini setelah transformasi matriks yang ditentukan diterapkan. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Memperbarui Region ini menjadi irisan dirinya dengan GraphicsPath yang ditentukan. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Memperbarui Region ini menjadi irisan dirinya dengan struktur Rectangle yang ditentukan. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Memperbarui Region ini menjadi irisan dirinya dengan struktur RectangleF yang ditentukan. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Memperbarui Region ini menjadi irisan dirinya dengan Region yang ditentukan. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Menguji apakah Region ini memiliki interior kosong pada permukaan gambar yang ditentukan. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Menguji apakah Region ini memiliki interior tak terbatas pada permukaan gambar yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Menguji apakah struktur Point yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Menguji apakah struktur PointF yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Menguji apakah bagian mana pun dari struktur Rectangle yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Menguji apakah bagian mana pun dari struktur RectangleF yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Menguji apakah titik yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Menguji apakah struktur Point yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Menguji apakah struktur PointF yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Menguji apakah bagian mana pun dari struktur Rectangle yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Menguji apakah bagian mana pun dari struktur RectangleF yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Menguji apakah titik yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Menguji apakah titik yang ditentukan berada di dalam objek Region ini ketika digambar menggunakan objek Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Menguji apakah bagian mana pun dari rectangle yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Menguji apakah bagian mana pun dari rectangle yang ditentukan berada di dalam Region ini. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Menguji apakah bagian mana pun dari rectangle yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Menguji apakah bagian mana pun dari rectangle yang ditentukan berada di dalam Region ini ketika digambar menggunakan Graphics yang ditentukan. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Menginisialisasi Region ini dengan interior kosong. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Menginisialisasi objek Region ini dengan interior tak terbatas. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Mentransformasikan Region ini dengan Matrix yang ditentukan. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Mengesampingkan koordinat Region ini sebesar jumlah yang ditentukan. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Mengesampingkan koordinat Region ini sebesar jumlah yang ditentukan. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Memperbarui Region ini menjadi gabungan dirinya dengan GraphicsPath yang ditentukan. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Memperbarui Region ini menjadi gabungan dirinya dengan struktur Rectangle yang ditentukan. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Memperbarui Region ini menjadi gabungan dirinya dengan struktur RectangleF yang ditentukan. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Memperbarui Region ini menjadi gabungan dirinya dengan Region yang ditentukan. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Memperbarui Region ini menjadi gabungan dikurangi irisan dirinya dengan GraphicsPath yang ditentukan. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Memperbarui Region ini menjadi gabungan dikurangi irisan dirinya dengan struktur Rectangle yang ditentukan. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Memperbarui Region ini menjadi gabungan dikurangi irisan dirinya dengan struktur RectangleF yang ditentukan. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Memperbarui Region ini menjadi gabungan dikurangi irisan dirinya dengan Region yang ditentukan. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


