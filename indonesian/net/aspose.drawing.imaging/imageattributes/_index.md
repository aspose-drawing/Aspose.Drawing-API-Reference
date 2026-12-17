---
title: "Kelas ImageAttributes"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Imaging.ImageAttributes. Berisi informasi tentang bagaimana warna bitmap dan metafile dimanipulasi selama proses rendering"
type: docs
weight: 710
url: /id/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

Berisi informasi tentang bagaimana warna bitmap dan metafile dimanipulasi selama proses rendering.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Menginisialisasi sebuah instance baru dari kelas `ImageAttributes`. |

## Metode

| Nama | Description |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | Menghapus tabel remap warna kuas dari objek ImageAttributes ini. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Menghapus kunci warna (rentang transparansi) untuk kategori default. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Menghapus kunci warna (rentang transparansi) untuk kategori yang ditentukan. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Menghapus matriks penyesuaian warna untuk kategori default. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Menghapus matriks penyesuaian warna untuk kategori yang ditentukan. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Menonaktifkan koreksi gamma untuk kategori default. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Menonaktifkan koreksi gamma untuk kategori yang ditentukan. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Menghapus pengaturan NoOp untuk kategori default. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Menghapus pengaturan NoOp untuk kategori yang ditentukan. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Menghapus pengaturan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori default. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Menghapus pengaturan saluran output (cyan-magenta-yellow-black) untuk kategori yang ditentukan. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Menghapus pengaturan profil warna saluran output untuk kategori default. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Menghapus pengaturan profil warna saluran output untuk kategori tertentu. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Menghapus tabel remap warna untuk kategori default. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Menghapus tabel remap warna untuk kategori tertentu. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Menghapus nilai ambang untuk kategori default. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Menghapus nilai ambang untuk kategori yang ditentukan. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | Membuat salinan persis dari objek ImageAttributes ini. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek ImageAttributes ini. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Menyesuaikan warna dalam palet sesuai dengan pengaturan penyesuaian untuk kategori tertentu. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Mengatur tabel remap warna untuk kategori kuas. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Menetapkan kunci warna untuk kategori default. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Menetapkan kunci warna (rentang transparansi) untuk kategori yang ditentukan. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori default. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori default. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori yang ditentukan. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Mengatur matriks penyesuaian warna untuk kategori default. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Mengatur matriks penyesuaian warna untuk kategori default. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Mengatur matriks penyesuaian warna untuk kategori yang ditentukan. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Menetapkan nilai gamma untuk kategori default. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Menetapkan nilai gamma untuk kategori yang ditentukan. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | Menonaktifkan penyesuaian warna untuk kategori default. Anda dapat memanggil metode [`ClearNoOp`](./clearnoop/) untuk mengembalikan pengaturan penyesuaian warna yang ada sebelum pemanggilan metode [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Menonaktifkan penyesuaian warna untuk kategori yang ditentukan. Anda dapat memanggil metode [`ClearNoOp`](./clearnoop/) untuk mengembalikan pengaturan penyesuaian warna yang ada sebelum pemanggilan metode [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Menetapkan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori default. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Menetapkan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori yang ditentukan. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Menetapkan file profil warna saluran output untuk kategori default. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Mengatur file profil warna saluran output untuk kategori tertentu. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Mengatur tabel remap warna untuk kategori default. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Mengatur tabel remap warna untuk kategori tertentu. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Menetapkan ambang (rentang transparansi) untuk kategori default. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Menetapkan ambang (rentang transparansi) untuk kategori yang ditentukan. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Mengatur mode pembungkus yang digunakan untuk menentukan cara menempelkan tekstur pada sebuah bentuk, atau pada batas bentuk. Tekstur ditempelkan pada bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |

### Lihat Juga

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


