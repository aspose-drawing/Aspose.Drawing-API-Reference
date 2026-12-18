---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Metafile-constructeur. Initialiseert een nieuw exemplaar van de Metafile-klasse vanaf de opgegeven handle."
type: docs
weight: 10
url: /nl/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven handle.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| henhmetafile | IntPtr | Een handle naar een verbeterde metafile. |
| deleteEmf | Boolean | true om de enhanced metafile-handle te verwijderen wanneer de Metafile wordt verwijderd; anders false. |

### Zie ook

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven handle naar een device context en een EmfType-enumeratie die het formaat van de Metafile specificeert.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| referenceHdc | IntPtr | De handle naar een apparaatcontext. |
| emfType | EmfType | Een EmfType die het formaat van de Metafile specificeert. |

### Zie ook

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven bestandsnaam.

```csharp
public Metafile(string filename)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| bestandsnaam | String | Een String die de bestandsnaam weergeeft waaruit de nieuwe Metafile moet worden gemaakt. |

### Zie ook

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven bestandsnaam.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| bestandsnaam | String | Een String die de bestandsnaam weergeeft waaruit de nieuwe Metafile moet worden gemaakt. |
| referenceHdc | IntPtr | Een Windows‑handle naar een apparaatcontext. |

### Zie ook

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven datastroom.

```csharp
public Metafile(Stream stream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | De Stream waarvan de nieuwe Metafile moet worden gemaakt. |

### Zie ook

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Initialiseert een nieuw exemplaar van de [`Metafile`](../)-klasse vanaf de opgegeven datastroom en een Windows-handle naar een device context. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | Een Stream die de gegevens voor deze Metafile bevat. |
| referenceHdc | IntPtr | Een Windows-handle naar een device context van het Metafile-object. |

### Zie ook

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Initialiseert een nieuw exemplaar van de [`Metafile`](../) klasse vanuit de opgegeven gegevensstroom, een Windows‑handle naar een apparaatcontext, en een EmfType‑enumeratie die het formaat van de Metafile specificeert.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | Een Stream die de gegevens voor deze Metafile bevat. |
| referenceHdc | IntPtr | Een Windows‑handle naar een apparaatcontext. |
| type | EmfType | Een EmfType die het formaat van de Metafile specificeert. |

### Zie ook

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Initialiseert een nieuw exemplaar van de [`Metafile`](../) klasse vanuit de opgegeven gegevensstroom, een Windows‑handle naar een apparaatcontext, en een EmfType‑enumeratie die het formaat van de Metafile specificeert.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | Een Stream die de gegevens voor deze Metafile bevat. |
| referenceHdc | IntPtr | Een Windows‑handle naar een apparaatcontext. |
| frameRect | RectangleF | Een Rectangle die de rechthoek weergeeft die de nieuwe Metafile begrenst. |
| frameUnit | MetafileFrameUnit | Een MetafileFrameUnit die de meeteenheid voor frameRect specificeert. |
| type | EmfType | Een EmfType die het formaat van de Metafile specificeert. |

### Zie ook

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


