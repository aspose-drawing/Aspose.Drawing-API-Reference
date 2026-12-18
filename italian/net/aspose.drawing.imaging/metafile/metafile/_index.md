---
title: "Metafile.Metafile"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Costruttore Metafile. Inizializza una nuova istanza della classe Metafile dal handle specificato."
type: docs
weight: 10
url: /it/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Inizializza una nuova istanza della classe [`Metafile`](../) dal handle specificato.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| henhmetafile | IntPtr | Un handle a un metafile avanzato. |
| deleteEmf | Boolean | true per eliminare il handle del metafile avanzato quando il Metafile viene eliminato; altrimenti, false. |

### Vedi anche

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Inizializza una nuova istanza della classe [`Metafile`](../) dal handle specificato a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| referenceHdc | IntPtr | Il handle a un contesto dispositivo. |
| emfType | EmfType | Un EmfType che specifica il formato del Metafile. |

### Vedi anche

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Inizializza una nuova istanza della classe [`Metafile`](../) dal nome file specificato.

```csharp
public Metafile(string filename)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filename | String | Una Stringa che rappresenta il nome file da cui creare il nuovo Metafile. |

### Vedi anche

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Inizializza una nuova istanza della classe [`Metafile`](../) dal nome file specificato.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filename | String | Una Stringa che rappresenta il nome file da cui creare il nuovo Metafile. |
| referenceHdc | IntPtr | Un handle Windows a un contesto dispositivo. |

### Vedi anche

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Inizializza una nuova istanza della classe [`Metafile`](../) dallo stream di dati specificato.

```csharp
public Metafile(Stream stream)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Lo Stream da cui creare il nuovo Metafile. |

### Vedi anche

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Inizializza una nuova istanza della classe [`Metafile`](../) dal flusso di dati specificato e da un handle Windows a un contesto dispositivo. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Uno Stream che contiene i dati per questo Metafile. |
| referenceHdc | IntPtr | Un handle Windows a un contesto dispositivo dell'oggetto Metafile. |

### Vedi anche

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Inizializza una nuova istanza della classe [`Metafile`](../) dal flusso di dati specificato, un handle Windows a un contesto dispositivo e un'enumerazione EmfType che specifica il formato del Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Uno Stream che contiene i dati per questo Metafile. |
| referenceHdc | IntPtr | Un handle Windows a un contesto dispositivo. |
| tipo | EmfType | Un EmfType che specifica il formato del Metafile. |

### Vedi anche

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Inizializza una nuova istanza della classe [`Metafile`](../) dal flusso di dati specificato, un handle Windows a un contesto dispositivo e un'enumerazione EmfType che specifica il formato del Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Uno Stream che contiene i dati per questo Metafile. |
| referenceHdc | IntPtr | Un handle Windows a un contesto dispositivo. |
| frameRect | RectangleF | Un Rectangle che rappresenta il rettangolo che delimita il nuovo Metafile. |
| frameUnit | MetafileFrameUnit | Un MetafileFrameUnit che specifica l'unità di misura per frameRect. |
| tipo | EmfType | Un EmfType che specifica il formato del Metafile. |

### Vedi anche

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


