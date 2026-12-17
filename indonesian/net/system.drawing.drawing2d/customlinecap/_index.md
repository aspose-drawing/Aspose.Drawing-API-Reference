---
title: "Kelas CustomLineCap"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Drawing2D.CustomLineCap. Mengenkapsulasi penutup garis khusus yang didefinisikan pengguna."
type: docs
weight: 200
url: /id/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Mengkapsulkan penutup garis khusus yang didefinisikan pengguna.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Menginisialisasi sebuah instance baru dari kelas `CustomLineCap` dengan garis luar dan isi yang ditentukan. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Menginisialisasi sebuah instance baru dari kelas `CustomLineCap` dari enumerasi LineCap yang ada dengan garis luar dan isi yang ditentukan. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Menginisialisasi sebuah instance baru dari kelas `CustomLineCap` dari enumerasi LineCap yang ada dengan garis luar, isi, dan inset yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Mendapatkan atau mengatur enumerasi LineCap yang menjadi dasar CustomLineCap ini. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Mendapatkan atau mengatur jarak antara tutup dan garis. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Mendapatkan atau mengatur enumerasi LineJoin yang menentukan bagaimana garis-garis yang menyusun objek CustomLineCap ini digabungkan. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Mendapatkan atau mengatur jumlah skala objek CustomLineCap Class ini relatif terhadap lebar objek Pen. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Membuat salinan persis dari CustomLineCap ini. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek CustomLineCap ini. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Mendapatkan caps yang digunakan untuk memulai dan mengakhiri garis yang membentuk custom cap ini. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Mengatur caps yang digunakan untuk memulai dan mengakhiri garis yang membentuk custom cap ini. |

### Lihat Juga

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


