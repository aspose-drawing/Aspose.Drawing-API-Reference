---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Metafile-Konstruktor. Initialisiert eine neue Instanz der Metafile‑Klasse aus dem angegebenen Handle."
type: docs
weight: 10
url: /de/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Handle.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| henhmetafile | IntPtr | Ein Handle zu einer erweiterten Metafile. |
| deleteEmf | Boolean | true, um das Handle der erweiterten Metafile zu löschen, wenn das Metafile gelöscht wird; andernfalls false. |

### Siehe auch

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Handle zu einem Geräte‑Context und einer EmfType‑Aufzählung, die das Format des Metafile angibt.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| referenceHdc | IntPtr | Das Handle zu einem Geräte‑Context. |
| emfType | EmfType | Ein EmfType, der das Format des Metafile angibt. |

### Siehe auch

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Dateinamen.

```csharp
public Metafile(string filename)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dateiname | String | Eine Zeichenkette, die den Dateinamen darstellt, aus dem das neue Metafile erstellt wird. |

### Siehe auch

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Dateinamen.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dateiname | String | Eine Zeichenkette, die den Dateinamen darstellt, aus dem das neue Metafile erstellt wird. |
| referenceHdc | IntPtr | Ein Windows-Handle zu einem Geräte-Kontext. |

### Siehe auch

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Datenstrom.

```csharp
public Metafile(Stream stream)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Der Stream, aus dem das neue Metafile erstellt wird. |

### Siehe auch

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Datenstrom und einem Windows-Handle zu einem Geräte-Kontext. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Ein Stream, der die Daten für dieses Metafile enthält. |
| referenceHdc | IntPtr | Ein Windows-Handle zu einem Geräte-Kontext des Metafile-Objekts. |

### Siehe auch

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Datenstrom, einem Windows-Handle zu einem Geräte-Kontext und einer EmfType‑Aufzählung, die das Format des Metafile angibt.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Ein Stream, der die Daten für dieses Metafile enthält. |
| referenceHdc | IntPtr | Ein Windows-Handle zu einem Geräte-Kontext. |
| Typ | EmfType | Ein EmfType, der das Format des Metafile angibt. |

### Siehe auch

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Initialisiert eine neue Instanz der [`Metafile`](../)-Klasse aus dem angegebenen Datenstrom, einem Windows-Handle zu einem Geräte-Kontext und einer EmfType‑Aufzählung, die das Format des Metafile angibt.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Ein Stream, der die Daten für dieses Metafile enthält. |
| referenceHdc | IntPtr | Ein Windows-Handle zu einem Geräte-Kontext. |
| frameRect | RectangleF | Ein Rechteck, das das Rechteck darstellt, das das neue Metafile umschließt. |
| frameUnit | MetafileFrameUnit | Ein MetafileFrameUnit, das die Maßeinheit für frameRect angibt. |
| Typ | EmfType | Ein EmfType, der das Format des Metafile angibt. |

### Siehe auch

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


