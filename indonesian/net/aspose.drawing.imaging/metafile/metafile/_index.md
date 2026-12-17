---
title: "Metafile.Metafile"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metafile konstruktor. Menginisialisasi instance baru dari kelas Metafile dari handle yang ditentukan."
type: docs
weight: 10
url: /id/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Menginisialisasi instance baru dari kelas [`Metafile`](../) dari handle yang ditentukan.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| henhmetafile | IntPtr | Sebuah handle ke metafile yang ditingkatkan. |
| deleteEmf | Boolean | true untuk menghapus handle enhanced metafile ketika Metafile dihapus; jika tidak, false. |

### Lihat Juga

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Menginisialisasi instance baru dari kelas [`Metafile`](../) dari handle yang ditentukan ke konteks perangkat dan enumerasi EmfType yang menentukan format Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| referenceHdc | IntPtr | Handle ke konteks perangkat. |
| emfType | EmfType | EmfType yang menentukan format Metafile. |

### Lihat Juga

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Menginisialisasi instance baru dari kelas [`Metafile`](../) dari nama file yang ditentukan.

```csharp
public Metafile(string filename)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| filename | String | Sebuah String yang mewakili nama file dari mana Metafile baru dibuat. |

### Lihat Juga

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Menginisialisasi instance baru dari kelas [`Metafile`](../) dari nama file yang ditentukan.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| filename | String | Sebuah String yang mewakili nama file dari mana Metafile baru dibuat. |
| referenceHdc | IntPtr | Sebuah handle Windows ke konteks perangkat. |

### Lihat Juga

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Menginisialisasi instance baru dari kelas [`Metafile`](../) dari aliran data yang ditentukan.

```csharp
public Metafile(Stream stream)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Stream yang digunakan untuk membuat Metafile baru. |

### Lihat Juga

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Menginisialisasi instance baru dari kelas [`Metafile`](../) menggunakan aliran data yang ditentukan dan handle Windows ke konteks perangkat. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Stream yang berisi data untuk Metafile ini. |
| referenceHdc | IntPtr | Handle Windows ke konteks perangkat dari objek Metafile. |

### Lihat Juga

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Menginisialisasi instance baru dari kelas [`Metafile`](../) menggunakan aliran data yang ditentukan, handle Windows ke konteks perangkat, dan enumerasi EmfType yang menentukan format Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Stream yang berisi data untuk Metafile ini. |
| referenceHdc | IntPtr | Sebuah handle Windows ke konteks perangkat. |
| tipe | EmfType | EmfType yang menentukan format Metafile. |

### Lihat Juga

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Menginisialisasi instance baru dari kelas [`Metafile`](../) menggunakan aliran data yang ditentukan, handle Windows ke konteks perangkat, dan enumerasi EmfType yang menentukan format Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| aliran | Aliran | Stream yang berisi data untuk Metafile ini. |
| referenceHdc | IntPtr | Sebuah handle Windows ke konteks perangkat. |
| frameRect | RectangleF | Rectangle yang merepresentasikan persegi panjang yang membatasi Metafile baru. |
| frameUnit | MetafileFrameUnit | MetafileFrameUnit yang menentukan satuan ukuran untuk frameRect. |
| tipe | EmfType | EmfType yang menentukan format Metafile. |

### Lihat Juga

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


