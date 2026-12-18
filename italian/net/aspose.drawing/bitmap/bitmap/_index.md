---
title: "Bitmap.Bitmap"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Costruttore Bitmap. Inizializza una nuova istanza della classe Bitmap con la dimensione specificata."
type: docs
weight: 10
url: /it/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Inizializza una nuova istanza della classe [`Bitmap`](../) con la dimensione specificata.

```csharp
public Bitmap(int width, int height)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| larghezza | Int32 | La larghezza, in pixel, del nuovo Bitmap. |
| altezza | Int32 | L'altezza, in pixel, del nuovo Bitmap. |

## Note

L'unico formato bitmap interno supportato al momento è equivalente a `PixelFormat.Format32bppPArgb`.

### Vedi anche

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Inizializza una nuova istanza della classe [`Bitmap`](../) dal file specificato.

```csharp
public Bitmap(string filename)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filename | String | Il nome del file bitmap. |

### Vedi anche

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Inizializza una nuova istanza della classe [`Bitmap`](../) dal file specificato.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filename | String | Il nome del file bitmap. |
| useIcm | Boolean | true per utilizzare la correzione colore per questo Bitmap; altrimenti, false. |

### Vedi anche

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Inizializza una nuova istanza della classe [`Bitmap`](../) dal flusso di dati specificato.

```csharp
public Bitmap(Stream stream)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Il flusso di dati usato per caricare l'immagine. |

### Vedi anche

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Inizializza una nuova istanza della classe [`Bitmap`](../) dal flusso di dati specificato.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Il flusso di dati usato per caricare l'immagine. |
| useIcm | Boolean | `true` per utilizzare la correzione del colore per questo Bitmap; altrimenti, `false`. |

### Vedi anche

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Inizializza una nuova istanza della classe [`Bitmap`](../) con la dimensione e il formato specificati.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| larghezza | Int32 | La larghezza, in pixel, del nuovo Bitmap. |
| altezza | Int32 | L'altezza, in pixel, del nuovo Bitmap. |
| formato | PixelFormat | L'enumerazione PixelFormat per il nuovo Bitmap. |

### Vedi anche

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Inizializza una nuova istanza della classe [`Bitmap`](../) con la dimensione e i dati pixel specificati.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| larghezza | Int32 | La larghezza, in pixel, del nuovo Bitmap. |
| altezza | Int32 | L'altezza, in pixel, del nuovo Bitmap. |
| stride | Int32 | L'offset in byte tra l'inizio di una riga di scansione e la successiva, deve essere un multiplo di quattro. |
| formato | PixelFormat | L'enumerazione PixelFormat per il nuovo Bitmap. |
| dati | Int32[] | I dati pixel. |

### Vedi anche

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Inizializza una nuova istanza della classe [`Bitmap`](../) dall'immagine esistente specificata.

```csharp
public Bitmap(Image original)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| original | Image | L'Image da cui creare il nuovo Bitmap. |

### Vedi anche

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Inizializza una nuova istanza della classe [`Bitmap`](../) dall'immagine esistente specificata, scalata alla dimensione specificata.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| original | Image | L'Image da cui creare il nuovo Bitmap |
| newSize | Size | La struttura Size che rappresenta la dimensione del nuovo Bitmap. |

### Vedi anche

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Inizializza una nuova istanza della classe [`Bitmap`](../) dall'immagine esistente specificata, scalata alla dimensione specificata.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| original | Image | L'Image da cui creare il nuovo Bitmap. |
| larghezza | Int32 | La larghezza, in pixel, del nuovo Bitmap. |
| altezza | Int32 | L'altezza, in pixel, del nuovo Bitmap. |

### Vedi anche

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


