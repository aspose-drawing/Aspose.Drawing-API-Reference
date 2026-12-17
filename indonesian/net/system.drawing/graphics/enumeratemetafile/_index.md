---
title: "Graphics.EnumerateMetafile"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode Graphics. Mengirimkan catatan dalam Metafile yang ditentukan satu per satu ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan."
type: docs
weight: 460
url: /id/net/system.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_12}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_30}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_24}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_6}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_18}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_21}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_15}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah S[`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_27}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_33}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_3}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_9}

Mengirimkan catatan dalam persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | Struktur System.Drawing.RectangleF yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Mengirimkan catatan dalam [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Mengirimkan catatan dari persegi panjang yang dipilih dari sebuah [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian dari metafile yang dikandung oleh persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

Mengirimkan catatan dari [`Metafile`](../../../system.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang yang ditentukan menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) untuk enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


