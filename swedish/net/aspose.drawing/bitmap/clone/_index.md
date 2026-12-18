---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Bitmap‑metod. Skapar en kopia av den del av denna Bitmap som definieras av Rectangle‑strukturen och med en specificerad PixelFormat‑enumeration."
type: docs
weight: 100
url: /sv/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Skapar en kopia av den del av denna Bitmap som definieras av Rectangle-strukturen och med en angiven PixelFormat-enumeration.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Rectangle | Definierar den del av denna Bitmap som ska kopieras. Koordinaterna är relativa till denna Bitmap. |
| format | PixelFormat | Specificerar PixelFormat‑enumerationen för destinations‑Bitmap. |

### Returvärde

Den nya Bitmap som den här metoden skapar.

### Se även

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Skapar en kopia av den del av denna Bitmap som definieras med en angiven PixelFormat-enumeration.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | RectangleF | Definierar den del av denna Bitmap som ska kopieras. |
| format | PixelFormat | Specificerar PixelFormat‑enumerationen för destinations‑Bitmap. |

### Returvärde

Bitmap som den här metoden skapar.

### Undantag

| undantag | villkor |
| --- | --- |
| OutOfMemoryException | *rect* är utanför käll-Bitmapens gränser. |
| ArgumentException | Höjden eller bredden på *rect* är 0. |

### Se även

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


