---
title: "System.Drawing.Imaging"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Namespace Imaging menyediakan fungsionalitas imaging GDI tingkat lanjut. Fungsionalitas grafis dasar disediakan oleh namespace Drawing."
type: docs
weight: 40
url: /id/net/system.drawing.imaging/
---
Namespace Imaging menyediakan fungsionalitas pencitraan GDI+ lanjutan. Fungsionalitas grafis dasar disediakan oleh namespace Drawing.

## Kelas

| Kelas | Description |
| --- | --- |
| [BitmapData](./bitmapdata/) | Menentukan atribut gambar bitmap. Kelas BitmapData digunakan oleh metode LockBits dan UnlockBits dari kelas Bitmap. Tidak dapat diwarisi. |
| [ColorMap](./colormap/) | Mendefinisikan peta untuk mengonversi warna. Beberapa metode kelas ImageAttributes menyesuaikan warna gambar dengan menggunakan tabel pemetaan warna ulang, yang merupakan array struktur ColorMap. Tidak dapat diwarisi. |
| [ColorMatrix](./colormatrix/) | Mendefinisikan matriks 5 x 5 yang berisi koordinat untuk ruang RGBA. Beberapa metode kelas ImageAttributes menyesuaikan warna gambar dengan menggunakan matriks warna. Kelas ini tidak dapat diwarisi. |
| [ColorPalette](./colorpalette/) | Mendefinisikan array warna yang membentuk palet warna. Warnanya adalah warna ARGB 32-bit. Tidak dapat diwariskan. |
| [Encoder](./encoder/) | Objek Encoder membungkus pengidentifikasi unik global (GUID) yang mengidentifikasi kategori parameter encoder gambar. |
| [EncoderParameter](./encoderparameter/) | Digunakan untuk mengirimkan sebuah nilai, atau array nilai, ke encoder gambar. |
| [EncoderParameters](./encoderparameters/) | Membungkus array objek EncoderParameter. |
| [FrameDimension](./framedimension/) | Menyediakan properti yang mendapatkan dimensi frame dari sebuah gambar. Tidak dapat diwariskan. |
| [ImageAttributes](./imageattributes/) | Berisi informasi tentang bagaimana warna bitmap dan metafile dimanipulasi selama proses rendering. |
| [ImageCodecInfo](./imagecodecinfo/) | Kelas ImageCodecInfo menyediakan anggota penyimpanan dan metode yang diperlukan untuk mengambil semua informasi relevan tentang encoder dan decoder gambar yang terinstal (disebut codec). Tidak dapat diwarisi. |
| [ImageFormat](./imageformat/) | Menentukan format berkas gambar. Tidak dapat diwariskan. |
| [Metafile](./metafile/) | Mendefinisikan sebuah metafile grafis. Sebuah metafile berisi record yang menggambarkan urutan operasi grafis yang dapat direkam (dibuat) dan diputar kembali (ditampilkan). Kelas ini tidak dapat diwariskan. |
| [MetafileHeader](./metafileheader/) | Berisi atribut dari Metafile yang terkait. Tidak dapat diwarisi. |
| [MetaHeader](./metaheader/) | Berisi informasi tentang metafile berformat windows (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Delegate ini tidak digunakan. Untuk contoh enumerasi catatan metafile, lihat [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Mengkapsulkan properti metadata yang akan dimasukkan ke dalam file gambar. Tidak dapat diwariskan. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Mendefinisikan metafile yang dapat dipindahkan. Tidak dapat diwariskan. |
## Enumerasi

| Enumerasi | Description |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Specifies which GDI+ objects use color adjustment information. |
| [ColorChannelFlag](./colorchannelflag/) | Menentukan saluran individual dalam ruang warna CMYK (cyan, magenta, kuning, hitam). Enumerasi ini digunakan oleh metode [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Menentukan jenis gambar dan warna yang akan dipengaruhi oleh pengaturan penyesuaian warna dan skala abu-abu dari ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Menentukan metode yang tersedia untuk digunakan dengan metafile guna membaca dan menulis perintah grafis. |
| [EmfType](./emftype/) | Menentukan sifat catatan yang ditempatkan dalam file Enhanced Metafile (EMF). Enumerasi ini digunakan oleh beberapa konstruktor dalam kelas Metafile. |
| [EncoderValue](./encodervalue/) | Digunakan untuk menentukan nilai parameter yang diteruskan ke encoder gambar JPEG atau TIFF saat menggunakan metode EncoderParameters) atau EncoderParameters). |
| [ImageFlags](./imageflags/) | Menentukan atribut data piksel yang terdapat dalam objek [`Image`](../system.drawing/image/). Properti Flags mengembalikan anggota dari enumerasi ini. Enumerasi ini memiliki atribut FlagsAttribute yang memungkinkan kombinasi bitwise dari nilai anggotanya. |
| [ImageLockMode](./imagelockmode/) | Menentukan flag yang diteruskan ke parameter flags dari metode [`LockBits`](../system.drawing/bitmap/lockbits/). Metode [`LockBits`](../system.drawing/bitmap/lockbits/) mengunci sebagian gambar sehingga Anda dapat membaca atau menulis data piksel. |
| [MetafileFrameUnit](./metafileframeunit/) | Menentukan satuan ukuran untuk persegi panjang yang digunakan untuk mengatur ukuran dan posisi metafile. Ini ditentukan selama pembuatan objek Metafile. |
| [MetafileType](./metafiletype/) | Specifies types of metafiles. |
| [PixelFormat](./pixelformat/) | Specifies the format of the color data for each pixel in the image. |


