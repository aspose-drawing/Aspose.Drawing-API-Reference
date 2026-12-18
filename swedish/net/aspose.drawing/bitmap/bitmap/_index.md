---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Bitmap-konstruktor. Initierar en ny instans av Bitmap-klassen med den angivna storleken"
type: docs
weight: 10
url: /sv/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Initierar en ny instans av [`Bitmap`](../) klassen med den angivna storleken.

```csharp
public Bitmap(int width, int height)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| bredd | Int32 | Bredden, i pixlar, på den nya Bitmap. |
| höjd | Int32 | Höjden, i pixlar, på den nya Bitmap. |

## Anmärkningar

Det enda stödda interna bitmapformatet för närvarande är motsvarande `PixelFormat.Format32bppPArgb`.

### Se även

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Initierar en ny instans av [`Bitmap`](../) klassen från den angivna filen.

```csharp
public Bitmap(string filename)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filnamn | String | Namnet på bitmap-filen. |

### Se även

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Initierar en ny instans av [`Bitmap`](../) klassen från den angivna filen.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filnamn | String | Namnet på bitmap-filen. |
| useIcm | Boolean | true för att använda färgkorrigering för denna Bitmap; annars false. |

### Se även

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Initierar en ny instans av [`Bitmap`](../) klassen från den angivna datastreamen.

```csharp
public Bitmap(Stream stream)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | Datastreamen som används för att läsa in bilden. |

### Se även

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Initierar en ny instans av [`Bitmap`](../) klassen från den angivna datastreamen.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | Datastreamen som används för att läsa in bilden. |
| useIcm | Boolean | `true` för att använda färgkorrigering för denna Bitmap; annars `false`. |

### Se även

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Initierar en ny instans av [`Bitmap`](../) klassen med den angivna storleken och formatet.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| bredd | Int32 | Bredden, i pixlar, på den nya Bitmap. |
| höjd | Int32 | Höjden, i pixlar, på den nya Bitmap. |
| format | PixelFormat | PixelFormat‑enumerationen för den nya Bitmap. |

### Se även

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Initierar en ny instans av [`Bitmap`](../) klassen med den angivna storleken och pixeldata.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| bredd | Int32 | Bredden, i pixlar, på den nya Bitmap. |
| höjd | Int32 | Höjden, i pixlar, på den nya Bitmap. |
| stride | Int32 | Byteavståndet mellan början av en rad och nästa, måste vara en multipel av fyra. |
| format | PixelFormat | PixelFormat‑enumerationen för den nya Bitmap. |
| data | Int32[] | Pixeldata. |

### Se även

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Initierar en ny instans av klassen [`Bitmap`](../) från den angivna befintliga bilden.

```csharp
public Bitmap(Image original)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| original | Image | Bilden som den nya Bitmap ska skapas från. |

### Se även

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Initierar en ny instans av klassen [`Bitmap`](../) från den angivna befintliga bilden, skalad till den angivna storleken.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| original | Image | Bilden som den nya Bitmap ska skapas från |
| newSize | Size | Size‑strukturen som representerar storleken på den nya Bitmap. |

### Se även

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Initierar en ny instans av klassen [`Bitmap`](../) från den angivna befintliga bilden, skalad till den angivna storleken.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| original | Image | Bilden som den nya Bitmap ska skapas från. |
| bredd | Int32 | Bredden, i pixlar, på den nya Bitmap. |
| höjd | Int32 | Höjden, i pixlar, på den nya Bitmap. |

### Se även

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


