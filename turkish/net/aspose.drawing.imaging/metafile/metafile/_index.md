---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Metafile yapıcı. Belirtilen tutamadan Metafile sınıfının yeni bir örneğini başlatır."
type: docs
weight: 10
url: /tr/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Belirtilen tutamadan [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| henhmetafile | IntPtr | Gelişmiş bir metafile için bir tutamacı. |
| deleteEmf | Boolean | Metafile silindiğinde geliştirilmiş metafile tutamacını silmek için true; aksi takdirde false. |

### Ayrıca Bakınız

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Belirtilen tutamadan bir cihaz bağlamına ve Metafile formatını belirten bir EmfType enum'ına [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| referenceHdc | IntPtr | Cihaz bağlamına tutamaç. |
| emfType | EmfType | Metafile'ın formatını belirten bir EmfType. |

### Ayrıca Bakınız

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Belirtilen dosya adından [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(string filename)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Yeni Metafile'ı oluşturmak için kullanılacak dosya adını temsil eden bir String. |

### Ayrıca Bakınız

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Belirtilen dosya adından [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Yeni Metafile'ı oluşturmak için kullanılacak dosya adını temsil eden bir String. |
| referenceHdc | IntPtr | Bir cihaz bağlamına Windows tutamacı. |

### Ayrıca Bakınız

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Belirtilen veri akışından [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(Stream stream)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Yeni Metafile'i oluşturmak için kullanılacak Akış. |

### Ayrıca Bakınız

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Belirtilen veri akışından ve bir cihaz bağlamına Windows tutamacından [`Metafile`](../) sınıfının yeni bir örneğini başlatır. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Bu Metafile için verileri içeren bir Akış. |
| referenceHdc | IntPtr | Metafile nesnesinin bir cihaz bağlamına Windows tutamacı. |

### Ayrıca Bakınız

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Belirtilen veri akışından, bir cihaz bağlamına Windows tutamacından ve Metafile biçimini belirten bir EmfType sayımından [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Bu Metafile için verileri içeren bir Akış. |
| referenceHdc | IntPtr | Bir cihaz bağlamına Windows tutamacı. |
| tip | EmfType | Metafile'ın formatını belirten bir EmfType. |

### Ayrıca Bakınız

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Belirtilen veri akışından, bir cihaz bağlamına Windows tutamacından ve Metafile biçimini belirten bir EmfType sayımından [`Metafile`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Bu Metafile için verileri içeren bir Akış. |
| referenceHdc | IntPtr | Bir cihaz bağlamına Windows tutamacı. |
| frameRect | RectangleF | Yeni Metafile'i sınırlayan dikdörtgeni temsil eden bir Rectangle. |
| frameUnit | MetafileFrameUnit | frameRect için ölçü birimini belirten bir MetafileFrameUnit. |
| tip | EmfType | Metafile'ın formatını belirten bir EmfType. |

### Ayrıca Bakınız

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


