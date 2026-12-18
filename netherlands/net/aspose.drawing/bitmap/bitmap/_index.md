---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Bitmap-constructeur. Initialiseert een nieuw exemplaar van de Bitmap-klasse met de opgegeven grootte"
type: docs
weight: 10
url: /nl/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse met de opgegeven grootte.

```csharp
public Bitmap(int width, int height)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| breedte | Int32 | De breedte, in pixels, van de nieuwe Bitmap. |
| hoogte | Int32 | De hoogte, in pixels, van de nieuwe Bitmap. |

## Opmerkingen

Het enige momenteel ondersteunde interne bitmapformaat is gelijk aan `PixelFormat.Format32bppPArgb`.

### Zie ook

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit het opgegeven bestand.

```csharp
public Bitmap(string filename)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| bestandsnaam | String | De naam van het bitmapbestand. |

### Zie ook

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit het opgegeven bestand.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| bestandsnaam | String | De naam van het bitmapbestand. |
| useIcm | Boolean | true om kleuraanpassing voor deze Bitmap te gebruiken; anders false. |

### Zie ook

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit de opgegeven datastroom.

```csharp
public Bitmap(Stream stream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | De datastroom die wordt gebruikt om de afbeelding te laden. |

### Zie ook

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit de opgegeven datastroom.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | De datastroom die wordt gebruikt om de afbeelding te laden. |
| useIcm | Boolean | `true` om kleuraanpassing voor deze Bitmap te gebruiken; anders `false`. |

### Zie ook

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse met de opgegeven grootte en indeling.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| breedte | Int32 | De breedte, in pixels, van de nieuwe Bitmap. |
| hoogte | Int32 | De hoogte, in pixels, van de nieuwe Bitmap. |
| format | PixelFormat | De PixelFormat-enumeratie voor de nieuwe Bitmap. |

### Zie ook

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse met de opgegeven grootte en pixelgegevens.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| breedte | Int32 | De breedte, in pixels, van de nieuwe Bitmap. |
| hoogte | Int32 | De hoogte, in pixels, van de nieuwe Bitmap. |
| stride | Int32 | De byte-offset tussen het begin van één scanlijn en de volgende, moet een veelvoud van vier zijn. |
| format | PixelFormat | De PixelFormat-enumeratie voor de nieuwe Bitmap. |
| data | Int32[] | De pixelgegevens. |

### Zie ook

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit de opgegeven bestaande afbeelding.

```csharp
public Bitmap(Image original)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| origineel | Image | De afbeelding waaruit de nieuwe Bitmap moet worden gemaakt. |

### Zie ook

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| origineel | Image | De afbeelding waaruit de nieuwe Bitmap moet worden gemaakt |
| newSize | Size | De Size-structuur die de grootte van de nieuwe Bitmap weergeeft. |

### Zie ook

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Initialiseert een nieuw exemplaar van de [`Bitmap`](../) klasse vanuit de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| origineel | Image | De afbeelding waaruit de nieuwe Bitmap moet worden gemaakt. |
| breedte | Int32 | De breedte, in pixels, van de nieuwe Bitmap. |
| hoogte | Int32 | De hoogte, in pixels, van de nieuwe Bitmap. |

### Zie ook

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


