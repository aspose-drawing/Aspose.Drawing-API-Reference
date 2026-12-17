---
title: "Kelas Icon"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Icon class. Mewakili ikon Windows yang merupakan gambar bitmap kecil yang digunakan untuk mewakili sebuah objek. Ikon dapat dianggap sebagai bitmap transparan meskipun ukurannya ditentukan oleh sistem"
type: docs
weight: 540
url: /id/net/aspose.drawing/icon/
---
## Icon class

Mewakili ikon Windows, yaitu gambar bitmap kecil yang digunakan untuk mewakili sebuah objek. Ikon dapat dianggap sebagai bitmap transparan, meskipun ukurannya ditentukan oleh sistem.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Menginisialisasi instance baru dari kelas `Icon` dari aliran data yang ditentukan. |
| [Icon](icon/#constructor_5)(string) | Menginisialisasi instance baru dari kelas `Icon` dari nama file yang ditentukan. |
| [Icon](icon/#constructor)(Icon, Size) | Menginisialisasi instance baru dari kelas `Icon` dan mencoba menemukan versi ikon yang cocok dengan ukuran yang diminta. |
| [Icon](icon/#constructor_3)(Stream, Size) | Menginisialisasi instance baru dari kelas `Icon` dengan ukuran yang ditentukan dari aliran yang ditentukan. |
| [Icon](icon/#constructor_6)(string, Size) | Menginisialisasi instance baru dari kelas `Icon` dengan ukuran yang ditentukan dari file yang ditentukan. |
| [Icon](icon/#constructor_8)(Type, string) | Menginisialisasi instance baru dari kelas `Icon` dari sumber daya dalam assembly yang ditentukan. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Menginisialisasi instance baru dari kelas `Icon` dan mencoba menemukan versi ikon yang cocok dengan ukuran yang diminta.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Menginisialisasi instance baru dari kelas `Icon` dari aliran data yang ditentukan dengan lebar dan tinggi yang ditentukan. |
| [Icon](icon/#constructor_7)(string, int, int) | Menginisialisasi instance baru dari kelas `Icon` dengan lebar dan tinggi yang ditentukan dari file yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Mendapatkan handle untuk Icon ini. Ini bukan salinan handle; jangan membebaskannya. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Mendapatkan tinggi Icon ini. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Mendapatkan ukuran Icon ini. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Mendapatkan lebar Icon ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Mengembalikan representasi ikon dari gambar yang terdapat dalam file yang ditentukan. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Membuat Icon GDI+ dari handle Windows ke ikon yang ditentukan (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Mengkloning Icon, membuat gambar duplikat. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mereset sumber daya yang tidak dikelola. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Menyimpan Icon ini ke Stream output yang ditentukan. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Mengonversi Icon ini menjadi Bitmap GDI+. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Mendapatkan string yang dapat dibaca manusia yang menggambarkan Icon. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


