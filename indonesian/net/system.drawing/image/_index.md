---
title: "Class Image"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Image. Kelas dasar abstrak yang menyediakan fungsionalitas untuk kelas turunan Bitmap dan Metafile."
type: docs
weight: 570
url: /id/net/system.drawing/image/
---
## Image class

Kelas dasar abstrak yang menyediakan fungsionalitas untuk kelas turunan Bitmap dan Metafile.

```csharp
public abstract class Image : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Image](image/)() | Menginisialisasi instance baru dari kelas `Image`. |

## Properti

| Nama | Description |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Mendapatkan integer yang mewakili kombinasi bitwise dari [`ImageFlags`](../../system.drawing.imaging/imageflags/) untuk Image ini. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | Mendapatkan array GUID yang mewakili dimensi frame dalam Image ini. |
| abstract [Height](../../system.drawing/image/height/) { get; } | Mendapatkan tinggi, dalam piksel, dari Image ini. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Mendapatkan resolusi horizontal, dalam piksel per inci, dari Image ini. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | Mendapatkan atau mengatur palet warna yang digunakan untuk Image ini. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Mendapatkan lebar dan tinggi gambar ini. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | Mendapatkan format piksel untuk Image ini. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | Mendapatkan ID dari item properti yang disimpan dalam Image ini. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | Mendapatkan semua item properti (potongan metadata) yang disimpan dalam Image ini. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | Mendapatkan format file dari Image ini. |
| [Size](../../system.drawing/image/size/) { get; } | Mendapatkan lebar dan tinggi, dalam piksel, gambar ini. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Mendapatkan atau mengatur objek yang menyediakan data tambahan tentang gambar. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Mendapatkan resolusi vertikal, dalam piksel per inci, dari Image ini. |
| abstract [Width](../../system.drawing/image/width/) { get; } | Mendapatkan lebar, dalam piksel, dari Image ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | Membuat Image dari file yang ditentukan. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | Membuat Image dari aliran data yang ditentukan. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Membuat Image dari aliran data yang ditentukan, secara opsional menggunakan informasi manajemen warna tersemat dalam aliran tersebut. |
| [Clone](../../system.drawing/image/clone/)() | Membuat salinan tepat dari Image ini. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Image ini. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Mendapatkan batas gambar dalam satuan yang ditentukan. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Mengembalikan jumlah frame dari dimensi yang ditentukan. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | Mendapatkan item properti yang ditentukan dari Image ini. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Mengembalikan thumbnail untuk Image ini. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | Menghapus item properti yang ditentukan dari Image ini. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | Metode ini memutar, membalik, atau memutar dan membalik Image. |
| [Save](../../system.drawing/image/save/#save_2)(string) | Menyimpan Image ini ke file atau stream yang ditentukan. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | Menyimpan gambar ini ke stream yang ditentukan dalam format yang ditentukan. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | Menyimpan Image ini ke file yang ditentukan dalam format yang ditentukan. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Menyimpan gambar ini ke stream yang ditentukan, dengan encoder dan parameter encoder gambar yang ditentukan. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Menyimpan Image ini ke file yang ditentukan, dengan encoder dan parameter image-encoder yang ditentukan. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). Gunakan metode ini untuk menyimpan frame terpilih dari gambar multi-frame ke gambar multi-frame lainnya. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Memilih frame yang ditentukan oleh dimensi dan indeks. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | Menyimpan item properti (potongan metadata) dalam Image ini. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | Membuat Bitmap dari handle ke bitmap GDI. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | Mengembalikan kedalaman warna, dalam jumlah bit per piksel, dari format piksel yang ditentukan. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | Mengembalikan nilai yang menunjukkan apakah format piksel untuk Image ini mengandung informasi alfa. |

## Anggota Lain

| Nama | Description |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | Memberikan metode callback untuk menentukan kapan metode [`GetThumbnailImage`](./getthumbnailimage/) harus membatalkan eksekusi secara prematur. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


