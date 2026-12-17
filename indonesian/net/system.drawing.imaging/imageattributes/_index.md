---
title: "Kelas ImageAttributes"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Imaging.ImageAttributes. Berisi informasi tentang bagaimana warna bitmap dan metafile dimanipulasi selama proses rendering."
type: docs
weight: 730
url: /id/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Berisi informasi tentang bagaimana warna bitmap dan metafile dimanipulasi selama proses rendering.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Konstruktor default. |

## Metode

| Nama | Description |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Menghapus tabel remap warna kuas dari objek ImageAttributes ini. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Menghapus kunci warna (rentang transparansi) untuk kategori default. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Menghapus kunci warna (rentang transparansi) untuk kategori yang ditentukan. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Menghapus matriks penyesuaian warna untuk kategori default. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Menghapus matriks penyesuaian warna untuk kategori yang ditentukan. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Menonaktifkan koreksi gamma untuk kategori default. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Menonaktifkan koreksi gamma untuk kategori yang ditentukan. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Menghapus pengaturan NoOp untuk kategori default. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Menghapus pengaturan NoOp untuk kategori yang ditentukan. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Menghapus pengaturan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori default. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Menghapus pengaturan saluran output (cyan-magenta-yellow-black) untuk kategori yang ditentukan. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Menghapus pengaturan profil warna saluran output untuk kategori default. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Menghapus pengaturan profil warna saluran output untuk kategori tertentu. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Menghapus tabel remap warna untuk kategori default. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Menghapus tabel remap warna untuk kategori tertentu. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Menghapus nilai ambang untuk kategori default. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Menghapus nilai ambang untuk kategori yang ditentukan. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Membuat salinan persis dari objek ImageAttributes ini. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek ImageAttributes ini. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Menyesuaikan warna dalam palet sesuai dengan pengaturan penyesuaian untuk kategori tertentu. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Mengatur tabel remap warna untuk kategori kuas. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Menetapkan kunci warna untuk kategori default. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Menetapkan kunci warna (rentang transparansi) untuk kategori yang ditentukan. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori default. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori default. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Menetapkan matriks penyesuaian warna dan matriks penyesuaian skala abu-abu untuk kategori yang ditentukan. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Mengatur matriks penyesuaian warna untuk kategori default. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Mengatur matriks penyesuaian warna untuk kategori default. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Mengatur matriks penyesuaian warna untuk kategori yang ditentukan. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Menetapkan nilai gamma untuk kategori default. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Menetapkan nilai gamma untuk kategori yang ditentukan. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Menonaktifkan penyesuaian warna untuk kategori default. Anda dapat memanggil metode [`ClearNoOp`](./clearnoop/) untuk mengembalikan pengaturan penyesuaian warna yang ada sebelum pemanggilan metode [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Menonaktifkan penyesuaian warna untuk kategori yang ditentukan. Anda dapat memanggil metode [`ClearNoOp`](./clearnoop/) untuk mengembalikan pengaturan penyesuaian warna yang ada sebelum pemanggilan metode [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Menetapkan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori default. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Menetapkan saluran output CMYK (cyan-magenta-yellow-black) untuk kategori yang ditentukan. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Menetapkan file profil warna saluran output untuk kategori default. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Mengatur file profil warna saluran output untuk kategori tertentu. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Mengatur tabel remap warna untuk kategori default. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Mengatur tabel remap warna untuk kategori tertentu. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Menetapkan ambang (rentang transparansi) untuk kategori default. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Menetapkan ambang (rentang transparansi) untuk kategori yang ditentukan. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Mengatur mode pembungkus yang digunakan untuk menentukan cara menempelkan tekstur pada sebuah bentuk, atau pada batas bentuk. Tekstur ditempelkan pada bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi. |

### Lihat Juga

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


