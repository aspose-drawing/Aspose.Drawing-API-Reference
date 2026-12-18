---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Metafile konstruktor. Initierar en ny instans av Metafile‑klassen från den angivna handtaget."
type: docs
weight: 10
url: /sv/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Initierar en ny instans av klassen [`Metafile`](../) från det angivna handtaget.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| henhmetafile | IntPtr | Ett handtag till en förbättrad metafil. |
| deleteEmf | Boolean | true för att ta bort det förbättrade metafilhandtaget när Metafile tas bort; annars false. |

### Se även

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Initierar en ny instans av klassen [`Metafile`](../) från det angivna handtaget till en enhetskontext och en EmfType-enumeration som specificerar formatet för Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| referenceHdc | IntPtr | Handtaget till en enhetskontext. |
| emfType | EmfType | En EmfType som specificerar formatet för Metafile. |

### Se även

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Initierar en ny instans av klassen [`Metafile`](../) från det angivna filnamnet.

```csharp
public Metafile(string filename)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filnamn | String | En String som representerar filnamnet som ska användas för att skapa den nya Metafile. |

### Se även

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Initierar en ny instans av klassen [`Metafile`](../) från det angivna filnamnet.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filnamn | String | En String som representerar filnamnet som ska användas för att skapa den nya Metafile. |
| referenceHdc | IntPtr | Ett Windows-handtag till en enhetskontext. |

### Se även

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Initierar en ny instans av klassen [`Metafile`](../) från den angivna datastreamen.

```csharp
public Metafile(Stream stream)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | Strömmen som ska användas för att skapa den nya Metafile. |

### Se även

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Initierar en ny instans av klassen [`Metafile`](../) från den angivna datastreamen och ett Windows-handtag till en enhetskontext. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | En Ström som innehåller data för denna Metafile. |
| referenceHdc | IntPtr | Ett Windows-handtag till en enhetskontext för Metafile-objektet. |

### Se även

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Initierar en ny instans av klassen [`Metafile`](../) från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType-enumeration som specificerar formatet för Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | En Ström som innehåller data för denna Metafile. |
| referenceHdc | IntPtr | Ett Windows-handtag till en enhetskontext. |
| typ | EmfType | En EmfType som specificerar formatet för Metafile. |

### Se även

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Initierar en ny instans av klassen [`Metafile`](../) från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType-enumeration som specificerar formatet för Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | En Ström som innehåller data för denna Metafile. |
| referenceHdc | IntPtr | Ett Windows-handtag till en enhetskontext. |
| frameRect | RectangleF | En Rectangle som representerar rektangeln som avgränsar den nya Metafile. |
| frameUnit | MetafileFrameUnit | En MetafileFrameUnit som specificerar måttenheten för frameRect. |
| typ | EmfType | En EmfType som specificerar formatet för Metafile. |

### Se även

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


