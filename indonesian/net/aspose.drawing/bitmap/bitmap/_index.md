---
title: "Bitmap.Bitmap"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Konstruktor Bitmap. Menginisialisasi instance baru dari kelas Bitmap dengan ukuran yang ditentukan"
type: docs
weight: 10
url: /id/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dengan ukuran yang ditentukan.

```csharp
public Bitmap(int width, int height)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| lebar | Int32 | Lebar, dalam piksel, dari Bitmap baru. |
| tinggi | Int32 | Tinggi, dalam piksel, dari Bitmap baru. |

## Catatan

Satu-satunya format bitmap internal yang didukung saat ini setara dengan `PixelFormat.Format32bppPArgb`.

### Lihat Juga

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari file yang ditentukan.

```csharp
public Bitmap(string filename)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| filename | String | Nama file bitmap. |

### Lihat Juga

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari file yang ditentukan.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| filename | String | Nama file bitmap. |
| useIcm | Boolean | true untuk menggunakan koreksi warna pada Bitmap ini; jika tidak, false. |

### Lihat Juga

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari aliran data yang ditentukan.

```csharp
public Bitmap(Stream stream)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Aliran data yang digunakan untuk memuat gambar. |

### Lihat Juga

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari aliran data yang ditentukan.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Aliran data yang digunakan untuk memuat gambar. |
| useIcm | Boolean | `true` untuk menggunakan koreksi warna pada Bitmap ini; jika tidak, `false`. |

### Lihat Juga

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dengan ukuran dan format yang ditentukan.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| lebar | Int32 | Lebar, dalam piksel, dari Bitmap baru. |
| tinggi | Int32 | Tinggi, dalam piksel, dari Bitmap baru. |
| format | PixelFormat | Enumerasi PixelFormat untuk Bitmap baru. |

### Lihat Juga

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dengan ukuran dan data piksel yang ditentukan.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| lebar | Int32 | Lebar, dalam piksel, dari Bitmap baru. |
| tinggi | Int32 | Tinggi, dalam piksel, dari Bitmap baru. |
| stride | Int32 | Offset byte antara awal satu baris pemindaian dan berikutnya, harus kelipatan empat. |
| format | PixelFormat | Enumerasi PixelFormat untuk Bitmap baru. |
| data | Int32[] | Data piksel. |

### Lihat Juga

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari gambar yang ada yang ditentukan.

```csharp
public Bitmap(Image original)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| original | Image | Gambar yang digunakan untuk membuat Bitmap baru. |

### Lihat Juga

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari gambar yang ada yang ditentukan, diubah ukurannya ke ukuran yang ditentukan.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| original | Image | Gambar yang digunakan untuk membuat Bitmap baru |
| newSize | Ukuran | Struktur Size yang mewakili ukuran Bitmap baru. |

### Lihat Juga

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Menginisialisasi instance baru dari kelas [`Bitmap`](../) dari gambar yang ada yang ditentukan, diubah ukurannya ke ukuran yang ditentukan.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| original | Image | Gambar yang digunakan untuk membuat Bitmap baru. |
| lebar | Int32 | Lebar, dalam piksel, dari Bitmap baru. |
| tinggi | Int32 | Tinggi, dalam piksel, dari Bitmap baru. |

### Lihat Juga

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


