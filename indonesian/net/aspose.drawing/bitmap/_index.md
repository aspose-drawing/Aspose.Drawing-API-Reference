---
title: "Kelas Bitmap"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Bitmap. Mengenkapsulasi bitmap yang terdiri dari data piksel untuk gambar grafis dan atributnya. Bitmap adalah objek yang digunakan untuk bekerja dengan gambar yang didefinisikan oleh data piksel."
type: docs
weight: 10
url: /id/net/aspose.drawing/bitmap/
---
## Bitmap class

Mengkapsulasi sebuah bitmap, yang terdiri dari data piksel untuk gambar grafis dan atributnya. Sebuah `Bitmap` adalah objek yang digunakan untuk bekerja dengan gambar yang didefinisikan oleh data piksel.

```csharp
public class Bitmap : Image
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Menginisialisasi instance baru dari kelas `Bitmap` dari aliran data yang ditentukan. |
| [Bitmap](bitmap/#constructor_8)(string) | Menginisialisasi instance baru dari kelas `Bitmap` dari file yang ditentukan. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan, diubah skalanya ke ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Menginisialisasi instance baru dari kelas `Bitmap` dari aliran data yang ditentukan. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Menginisialisasi instance baru dari kelas `Bitmap` dari file yang ditentukan. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan, diubah skalanya ke ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran dan format yang ditentukan. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran dan data piksel yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Mendapatkan bilangan bulat yang mewakili kombinasi bitwise dari [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) untuk Image ini. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Mendapatkan array GUID yang mewakili dimensi frame dalam Image ini. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Mendapatkan tinggi, dalam piksel, dari Bitmap ini. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Mendapatkan resolusi horizontal, dalam piksel per inci, dari Image ini. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Mendapatkan atau mengatur palet warna yang digunakan untuk Image ini. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Mendapatkan lebar dan tinggi gambar ini. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Mendapatkan format piksel untuk Image ini. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Mendapatkan ID dari item properti yang disimpan dalam Image ini. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Mendapatkan semua item properti (potongan metadata) yang disimpan dalam Image ini. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Mendapatkan format file dari Image ini. |
| [Size](../../aspose.drawing/image/size/) { get; } | Mendapatkan lebar dan tinggi, dalam piksel, gambar ini. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Mendapatkan atau mengatur objek yang menyediakan data tambahan tentang gambar. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Mendapatkan resolusi vertikal, dalam piksel per inci, dari Image ini. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Mendapatkan lebar, dalam piksel, dari Bitmap ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Membuat salinan tepat dari Image ini. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Membuat salinan bagian dari Bitmap ini yang didefinisikan oleh struktur Rectangle dan dengan enumerasi PixelFormat yang ditentukan. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Membuat salinan bagian dari Bitmap ini yang didefinisikan dengan enumerasi PixelFormat yang ditentukan. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Image ini. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Mendapatkan batas gambar dalam satuan yang ditentukan. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Mengembalikan jumlah frame dari dimensi yang ditentukan. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Mendapatkan warna piksel yang ditentukan dalam Bitmap ini. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Mendapatkan item properti yang ditentukan dari Image ini. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Mengembalikan thumbnail untuk Image ini. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Mengunci Bitmap ke dalam memori sistem. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Membuat warna yang ditentukan menjadi transparan untuk Bitmap ini. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Membuat warna yang ditentukan menjadi transparan untuk Bitmap ini. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Membaca piksel bitmap dalam format ARGB32 ke dalam array yang diberikan. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Menghapus item properti yang ditentukan dari Image ini. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Metode ini memutar, membalik, atau memutar dan membalik Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Menyimpan Image ini ke file atau stream yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Menyimpan gambar ini ke stream yang ditentukan dalam format yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Menyimpan Image ini ke file yang ditentukan dalam format yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Menyimpan gambar ini ke stream yang ditentukan, dengan encoder dan parameter encoder gambar yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Menyimpan Image ini ke file yang ditentukan, dengan encoder dan parameter image-encoder yang ditentukan. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). Gunakan metode ini untuk menyimpan frame terpilih dari gambar multi-frame ke gambar multi-frame lainnya. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Memilih frame yang ditentukan oleh dimensi dan indeks. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Mengatur warna piksel yang ditentukan dalam Bitmap ini. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Menyimpan item properti (potongan metadata) dalam Image ini. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Mengatur resolusi untuk Bitmap ini. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Membuka kunci Bitmap ini dari memori sistem. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Menulis piksel ke bitmap. |

### Lihat Juga

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


