---
title: "Kelas TextureBrush"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.TextureBrush. Setiap properti dari kelas TextureBrush adalah objek Brush yang menggunakan gambar untuk mengisi interior sebuah bentuk. Kelas ini tidak dapat diwarisi."
type: docs
weight: 1210
url: /id/net/system.drawing/texturebrush/
---
## TextureBrush class

Setiap properti dari kelas TextureBrush adalah objek Brush yang menggunakan gambar untuk mengisi interior sebuah bentuk. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class TextureBrush : Brush
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Menginisialisasi instance baru dari kelas `TextureBrush` yang menggunakan gambar yang ditentukan. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Menginisialisasi instance baru dari kelas `TextureBrush` yang menggunakan gambar yang ditentukan, dan persegi panjang pembatas. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Menginisialisasi instance baru dari kelas `TextureBrush` yang menggunakan gambar yang ditentukan dan mode pembungkus. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Menginisialisasi instance baru dari kelas `TextureBrush` yang menggunakan gambar yang ditentukan, persegi panjang pembatas, dan atribut gambar. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Menginisialisasi instance baru dari kelas `TextureBrush` yang menggunakan gambar yang ditentukan, mode pembungkus, dan persegi panjang pembatas. |

## Properti

| Nama | Description |
| --- | --- |
| [Image](../../system.drawing/texturebrush/image/) { get; } | Mendapatkan objek Image yang terkait dengan objek TextureBrush ini. |
| [Transform](../../system.drawing/texturebrush/transform/) { get; set; } | Mendapatkan atau mengatur salinan objek Matrix yang mendefinisikan transformasi geometris lokal untuk gambar yang terkait dengan objek TextureBrush ini. |
| [WrapMode](../../system.drawing/texturebrush/wrapmode/) { get; set; } | Mendapatkan atau mengatur enumerasi WrapMode yang menunjukkan mode pembungkus untuk objek TextureBrush ini. |

## Metode

| Nama | Description |
| --- | --- |
| override [Clone](../../system.drawing/texturebrush/clone/)() | Membuat salinan persis dari objek TextureBrush ini. |
| [Dispose](../../system.drawing/brush/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek Brush ini. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Mengalikan objek Matrix yang mewakili transformasi geometris lokal dari objek TextureBrush ini dengan objek Matrix yang ditentukan dengan menambahkan objek Matrix yang ditentukan di depan. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Mengalikan objek Matrix yang mewakili transformasi geometris lokal dari objek TextureBrush ini dengan objek Matrix yang ditentukan dalam urutan yang ditentukan. |
| [ResetTransform](../../system.drawing/texturebrush/resettransform/)() | Mengatur ulang properti Transform dari objek TextureBrush ini ke identitas. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Memutar transformasi geometrik lokal dari objek TextureBrush ini sebesar jumlah yang ditentukan. Metode ini menambahkan rotasi ke transformasi di awal. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Memutar transformasi geometrik lokal dari objek TextureBrush ini sebesar jumlah yang ditentukan dalam urutan yang ditentukan. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Menskalakan transformasi geometrik lokal dari objek TextureBrush ini dengan nilai yang ditentukan. Metode ini menambahkan matriks skala ke transformasi di awal. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Menskalakan transformasi geometrik lokal dari objek TextureBrush ini dengan nilai yang ditentukan dalam urutan yang ditentukan. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Mentranslasi transformasi geometrik lokal dari objek TextureBrush ini dengan dimensi yang ditentukan. Metode ini menambahkan translasi ke transformasi di awal. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Mentranslasi transformasi geometrik lokal dari objek TextureBrush ini dengan dimensi yang ditentukan dalam urutan yang ditentukan. |

### Lihat Juga

* class [Brush](../brush/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


