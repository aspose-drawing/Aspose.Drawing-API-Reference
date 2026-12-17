---
title: "Kelas Bitmap"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Bitmap. Mengkapsulasi bitmap yang terdiri dari data piksel untuk gambar grafis dan atributnya. Bitmap adalah objek yang digunakan untuk bekerja dengan gambar yang didefinisikan oleh data piksel."
type: docs
weight: 40
url: /id/net/system.drawing/bitmap/
---
## Bitmap class

Mengkapsulasi sebuah bitmap, yang terdiri dari data piksel untuk gambar grafis dan atributnya. Sebuah `Bitmap` adalah objek yang digunakan untuk bekerja dengan gambar yang didefinisikan oleh data piksel.

```csharp
public class Bitmap : Image
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Menginisialisasi instance baru dari kelas `Bitmap` dari aliran data yang ditentukan. |
| [Bitmap](bitmap/#constructor_8)(string) | Menginisialisasi instance baru dari kelas `Bitmap` dari file yang ditentukan. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan, diubah skalanya ke ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor)(int, int) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Menginisialisasi instance baru dari kelas `Bitmap` dari aliran data yang ditentukan. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Menginisialisasi instance baru dari kelas `Bitmap` dari file yang ditentukan. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Menginisialisasi instance baru dari kelas `Bitmap` dari gambar yang sudah ada yang ditentukan, diubah skalanya ke ukuran yang ditentukan. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran dan format yang ditentukan. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Menginisialisasi instance baru dari kelas `Bitmap` dengan ukuran dan data piksel yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Mendapatkan integer yang mewakili kombinasi bitwise dari [`ImageFlags`](../../system.drawing.imaging/imageflags/) untuk Image ini. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Mendapatkan array GUID yang mewakili dimensi frame dalam Image ini. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Mendapatkan tinggi, dalam piksel, dari Bitmap ini. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Mendapatkan resolusi horizontal, dalam piksel per inci, dari Image ini. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Mendapatkan atau mengatur palet warna yang digunakan untuk Image ini. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Mendapatkan lebar dan tinggi gambar ini. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Mendapatkan format piksel untuk Image ini. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Mendapatkan ID dari item properti yang disimpan dalam Image ini. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Mendapatkan semua item properti (potongan metadata) yang disimpan dalam Image ini. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Mendapatkan format file dari Image ini. |
| [Size](../../system.drawing/image/size/) { get; } | Mendapatkan lebar dan tinggi, dalam piksel, gambar ini. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Mendapatkan atau mengatur objek yang menyediakan data tambahan tentang gambar. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Mendapatkan resolusi vertikal, dalam piksel per inci, dari Image ini. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Mendapatkan lebar, dalam piksel, dari Bitmap ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Membuat salinan tepat dari Image ini. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Membuat salinan bagian dari Bitmap ini yang didefinisikan oleh struktur Rectangle dan dengan enumerasi PixelFormat yang ditentukan. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Membuat salinan bagian dari Bitmap ini yang didefinisikan dengan enumerasi PixelFormat yang ditentukan. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Image ini. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Mendapatkan batas gambar dalam satuan yang ditentukan. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Mengembalikan jumlah frame dari dimensi yang ditentukan. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Mendapatkan warna piksel yang ditentukan dalam Bitmap ini. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Mendapatkan item properti yang ditentukan dari Image ini. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Mengembalikan thumbnail untuk Image ini. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Mengunci Bitmap ke dalam memori sistem. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Membuat warna yang ditentukan menjadi transparan untuk Bitmap ini. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Membuat warna yang ditentukan menjadi transparan untuk Bitmap ini. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Membaca piksel bitmap dalam format ARGB32 ke dalam array yang diberikan. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Menghapus item properti yang ditentukan dari Image ini. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Metode ini memutar, membalik, atau memutar dan membalik Image. |
| [Save](../../system.drawing/image/save/)(string) | Menyimpan Image ini ke file atau stream yang ditentukan. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Menyimpan gambar ini ke stream yang ditentukan dalam format yang ditentukan. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Menyimpan Image ini ke file yang ditentukan dalam format yang ditentukan. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Menyimpan gambar ini ke stream yang ditentukan, dengan encoder dan parameter encoder gambar yang ditentukan. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Menyimpan Image ini ke file yang ditentukan, dengan encoder dan parameter image-encoder yang ditentukan. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). Gunakan metode ini untuk menyimpan frame terpilih dari gambar multi-frame ke gambar multi-frame lainnya. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Memilih frame yang ditentukan oleh dimensi dan indeks. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Mengatur warna piksel yang ditentukan dalam Bitmap ini. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Menyimpan item properti (potongan metadata) dalam Image ini. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Mengatur resolusi untuk Bitmap ini. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Membuka kunci Bitmap ini dari memori sistem. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Menulis piksel ke bitmap. |

### Lihat Juga

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


