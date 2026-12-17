---
title: "Kelas Icon"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Icon. Mewakili ikon Windows yang merupakan gambar bitmap kecil yang digunakan untuk mewakili sebuah objek. Ikon dapat dianggap sebagai bitmap transparan meskipun ukurannya ditentukan oleh sistem."
type: docs
weight: 560
url: /id/net/system.drawing/icon/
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
| [Icon](icon/#constructor_1)(Icon, Size) | Menginisialisasi instance baru dari kelas `Icon` dan mencoba menemukan versi ikon yang cocok dengan ukuran yang diminta. |
| [Icon](icon/#constructor_4)(Stream, Size) | Menginisialisasi instance baru dari kelas `Icon` dengan ukuran yang ditentukan dari aliran yang ditentukan. |
| [Icon](icon/#constructor_7)(string, Size) | Menginisialisasi instance baru dari kelas `Icon` dengan ukuran yang ditentukan dari file yang ditentukan. |
| [Icon](icon/#constructor_8)(Type, string) | Menginisialisasi instance baru dari kelas `Icon` dari sumber daya dalam assembly yang ditentukan. |
| [Icon](icon/#constructor)(Icon, int, int) | Menginisialisasi instance baru dari kelas `Icon` dan mencoba menemukan versi ikon yang cocok dengan ukuran yang diminta.. |
| [Icon](icon/#constructor_3)(Stream, int, int) | Menginisialisasi instance baru dari kelas `Icon` dari aliran data yang ditentukan dengan lebar dan tinggi yang ditentukan. |
| [Icon](icon/#constructor_6)(string, int, int) | Menginisialisasi instance baru dari kelas `Icon` dengan lebar dan tinggi yang ditentukan dari file yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Handle](../../system.drawing/icon/handle/) { get; } | Mendapatkan handle untuk Icon ini. Ini bukan salinan handle; jangan membebaskannya. |
| [Height](../../system.drawing/icon/height/) { get; } | Mendapatkan tinggi Icon ini. |
| [Size](../../system.drawing/icon/size/) { get; } | Mendapatkan ukuran Icon ini. |
| [Width](../../system.drawing/icon/width/) { get; } | Mendapatkan lebar Icon ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [ExtractAssociatedIcon](../../system.drawing/icon/extractassociatedicon/)(string) | Mengembalikan representasi ikon dari gambar yang terdapat dalam file yang ditentukan. |
| static [FromHandle](../../system.drawing/icon/fromhandle/)(IntPtr) | Membuat Icon GDI+ dari handle Windows ke ikon yang ditentukan (HICON). |
| [Clone](../../system.drawing/icon/clone/)() | Mengkloning Icon, membuat gambar duplikat. |
| [Dispose](../../system.drawing/icon/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mereset sumber daya yang tidak dikelola. |
| [Save](../../system.drawing/icon/save/)(Stream) | Menyimpan Icon ini ke Stream output yang ditentukan. |
| [ToBitmap](../../system.drawing/icon/tobitmap/)() | Mengonversi Icon ini menjadi Bitmap GDI+. |
| override [ToString](../../system.drawing/icon/tostring/)() | Mendapatkan string yang dapat dibaca manusia yang menggambarkan Icon. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


