---
title: "Graphics.EnumerateMetafile"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode Graphics. Mengirimkan catatan dalam Metafile yang ditentukan satu per satu ke metode callback untuk ditampilkan pada titik yang ditentukan menggunakan atribut gambar yang ditentukan."
type: docs
weight: 460
url: /id/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

Mengirimkan rekaman dalam persegi panjang terpilih dari S[`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | PointF[] | Array dari tiga struktur [`PointF`](../../pointf/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | Point | struktur [`Point`](../../point/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| unit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

Mengirimkan rekaman dalam persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan pada titik tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoint | PointF | struktur [`PointF`](../../pointf/) yang menentukan lokasi sudut kiri atas metafile yang digambar. |
| srcRect | RectangleF | Struktur System.Drawing.RectangleF yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian metafile yang terkandung dalam persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

Mengirimkan rekaman dalam [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam paralelogram tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destPoints | Point[] | Array dari tiga struktur [`Point`](../../point/) yang mendefinisikan sebuah paralelogram yang menentukan ukuran dan lokasi metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Mengirimkan rekaman dari persegi panjang terpilih dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| srcRect | RectangleF | struktur [`RectangleF`](../../rectanglef/) yang menentukan bagian dari metafile, relatif terhadap sudut kiri atasnya, untuk digambar. |
| srcUnit | GraphicsUnit | Anggota enumerasi [`GraphicsUnit`](../../graphicsunit/) yang menentukan satuan ukuran yang digunakan untuk menentukan bagian dari metafile yang dikandung oleh persegi panjang yang ditentukan oleh parameter *srcRect*. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Mengirimkan rekaman dari [`Metafile`](../../../aspose.drawing.imaging/metafile/), satu per satu, ke metode callback untuk ditampilkan dalam persegi panjang tertentu menggunakan atribut gambar yang ditentukan.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) untuk di-enumerasi. |
| destRect | Rectangle | struktur [`Rectangle`](../../rectangle/) yang menentukan lokasi dan ukuran metafile yang digambar. |
| callback | EnumerateMetafileProc | delegate [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) yang menentukan metode yang akan menerima catatan metafile. |
| callbackData | IntPtr | Pointer internal yang diperlukan, tetapi diabaikan. Anda dapat memberikan Zero untuk parameter ini. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) yang menentukan informasi atribut gambar untuk gambar yang digambar. |

### Lihat Juga

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


