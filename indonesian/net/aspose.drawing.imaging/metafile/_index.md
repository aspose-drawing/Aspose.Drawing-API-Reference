---
title: "Kelas Metafile"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Imaging.Metafile. Mendefinisikan metafile grafis. Sebuah metafile berisi catatan yang menggambarkan urutan operasi grafis yang dapat direkam, dibangun, dan diputar kembali untuk ditampilkan. Kelas ini tidak dapat diwariskan"
type: docs
weight: 770
url: /id/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Mendefinisikan sebuah metafile grafis. Sebuah metafile berisi record yang menggambarkan urutan operasi grafis yang dapat direkam (dibuat) dan diputar kembali (ditampilkan). Kelas ini tidak dapat diwariskan.

```csharp
public sealed class Metafile : Image
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Menginisialisasi instance baru dari kelas `Metafile` dari aliran data yang ditentukan. |
| [Metafile](metafile/#constructor_6)(string) | Menginisialisasi instance baru dari kelas `Metafile` dari nama file yang ditentukan. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Menginisialisasi instance baru dari kelas `Metafile` dari handle yang ditentukan. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Menginisialisasi instance baru dari kelas `Metafile` dari handle yang ditentukan ke konteks perangkat dan enumerasi EmfType yang menentukan format Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Menginisialisasi instance baru dari kelas `Metafile` dari aliran data yang ditentukan dan Windows handle ke konteks perangkat. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Menginisialisasi instance baru dari kelas `Metafile` dari nama file yang ditentukan. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Menginisialisasi instance baru dari kelas `Metafile` dari aliran data yang ditentukan, Windows handle ke konteks perangkat, dan enumerasi EmfType yang menentukan format Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Menginisialisasi instance baru dari kelas `Metafile` dari aliran data yang ditentukan, Windows handle ke konteks perangkat, dan enumerasi EmfType yang menentukan format Metafile. |

## Properti

| Nama | Description |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Mendapatkan integer yang mewakili kombinasi bitwise dari [`ImageFlags`](../imageflags/) untuk gambar ini. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Mendapatkan array GUID yang mewakili dimensi frame dalam Image ini. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Mendapatkan tinggi, dalam piksel, dari Metafile ini. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Mendapatkan resolusi horizontal, dalam piksel per inci, dari Image ini. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Mendapatkan atau mengatur palet warna yang digunakan untuk Image ini. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Mendapatkan lebar dan tinggi gambar ini. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Mendapatkan format piksel untuk Image ini. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Mendapatkan ID dari item properti yang disimpan dalam Image ini. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Mendapatkan semua item properti (potongan metadata) yang disimpan dalam Image ini. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Mendapatkan format file dari Image ini. |
| [Size](../../aspose.drawing/image/size/) { get; } | Mendapatkan lebar dan tinggi, dalam piksel, gambar ini. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Mendapatkan atau mengatur objek yang menyediakan data tambahan tentang gambar. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Mendapatkan resolusi vertikal, dalam piksel per inci, dari Image ini. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Mendapatkan lebar, dalam piksel, dari Metafile ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Membuat salinan tepat dari Image ini. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Image ini. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Mendapatkan batas gambar dalam satuan yang ditentukan. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Mengembalikan jumlah frame dari dimensi yang ditentukan. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Mengembalikan Windows handle ke Metafile yang ditingkatkan. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Mengembalikan MetafileHeader yang terkait dengan Metafile ini. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Mendapatkan item properti yang ditentukan dari Image ini. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Mengembalikan thumbnail untuk Image ini. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Memutar sebuah rekaman metafile individu. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Menghapus item properti yang ditentukan dari Image ini. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Metode ini memutar, membalik, atau memutar dan membalik Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Menyimpan Image ini ke file atau stream yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Menyimpan gambar ini ke stream yang ditentukan dalam format yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Menyimpan Image ini ke file yang ditentukan dalam format yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Menyimpan gambar ini ke stream yang ditentukan, dengan encoder dan parameter encoder gambar yang ditentukan. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Menyimpan Image ini ke file yang ditentukan, dengan encoder dan parameter image-encoder yang ditentukan. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). Gunakan metode ini untuk menyimpan frame terpilih dari gambar multi-frame ke gambar multi-frame lainnya. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Menambahkan sebuah frame ke file atau stream yang ditentukan dalam pemanggilan sebelumnya ke salah satu metode Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Memilih frame yang ditentukan oleh dimensi dan indeks. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Menyimpan item properti (potongan metadata) dalam Image ini. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Mengembalikan MetafileHeader yang terkait dengan Metafile yang ditentukan. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Mengembalikan MetafileHeader yang terkait dengan Metafile yang ditentukan. |

### Lihat Juga

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


