---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Bitmap-Konstruktor. Initialisiert eine neue Instanz der Bitmap-Klasse mit der angegebenen Größe"
type: docs
weight: 10
url: /de/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse mit der angegebenen Größe.

```csharp
public Bitmap(int width, int height)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| width | Int32 | Die Breite des neuen Bitmaps in Pixeln. |
| height | Int32 | Die Höhe des neuen Bitmaps in Pixeln. |

## Hinweise

Das momentan einzige unterstützte interne Bitmap-Format entspricht `PixelFormat.Format32bppPArgb`.

### Siehe auch

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus der angegebenen Datei.

```csharp
public Bitmap(string filename)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dateiname | String | Der Name der Bitmap-Datei. |

### Siehe auch

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus der angegebenen Datei.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dateiname | String | Der Name der Bitmap-Datei. |
| useIcm | Boolean | true, um Farbkorrektur für dieses Bitmap zu verwenden; andernfalls false. |

### Siehe auch

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus dem angegebenen Datenstrom.

```csharp
public Bitmap(Stream stream)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Der Datenstrom, der zum Laden des Bildes verwendet wird. |

### Siehe auch

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus dem angegebenen Datenstrom.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Der Datenstrom, der zum Laden des Bildes verwendet wird. |
| useIcm | Boolean | `true`, um Farbkorrektur für dieses Bitmap zu verwenden; andernfalls `false`. |

### Siehe auch

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse mit der angegebenen Größe und dem Format.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| width | Int32 | Die Breite des neuen Bitmaps in Pixeln. |
| height | Int32 | Die Höhe des neuen Bitmaps in Pixeln. |
| Format | PixelFormat | Die PixelFormat-Aufzählung für das neue Bitmap. |

### Siehe auch

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse mit der angegebenen Größe und den Pixeldaten.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| width | Int32 | Die Breite des neuen Bitmaps in Pixeln. |
| height | Int32 | Die Höhe des neuen Bitmaps in Pixeln. |
| stride | Int32 | Der Byte-Versatz zwischen dem Beginn einer Scan-Zeile und der nächsten, muss ein Vielfaches von vier sein. |
| Format | PixelFormat | Die PixelFormat-Aufzählung für das neue Bitmap. |
| Daten | Int32[] | Die Pixeldaten. |

### Siehe auch

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus dem angegebenen vorhandenen Bild.

```csharp
public Bitmap(Image original)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Original | Image | Das Bild, aus dem das neue Bitmap erstellt wird. |

### Siehe auch

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus dem angegebenen vorhandenen Bild, skaliert auf die angegebene Größe.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Original | Image | Das Bild, aus dem das neue Bitmap erstellt wird |
| newSize | Size | Die Size-Struktur, die die Größe des neuen Bitmap darstellt. |

### Siehe auch

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Initialisiert eine neue Instanz der [`Bitmap`](../)-Klasse aus dem angegebenen vorhandenen Bild, skaliert auf die angegebene Größe.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Original | Image | Das Bild, aus dem das neue Bitmap erstellt wird. |
| width | Int32 | Die Breite des neuen Bitmaps in Pixeln. |
| height | Int32 | Die Höhe des neuen Bitmaps in Pixeln. |

### Siehe auch

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


