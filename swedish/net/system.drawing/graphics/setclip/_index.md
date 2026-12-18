---
title: "Graphics.SetClip"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Graphics‑metod. Ställer in beskärningsregionen för detta Graphics‑objekt till Clip‑egenskapen för det angivna Graphics‑objektet."
type: docs
weight: 710
url: /sv/net/system.drawing/graphics/setclip/
---
## SetClip(Graphics) {#setclip_2}

Ställer in beskärningsregionen för detta [`Graphics`](../) till Clip‑egenskapen för det angivna [`Graphics`](../)

```csharp
public void SetClip(Graphics g)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| g | Graphics | Det [`Graphics`](../) - för att hämta Clip‑egenskapen. |

### Se även

* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Graphics, CombineMode) {#setclip_3}

Ställer in beskärningsregionen för detta [`Graphics`](../) till resultatet av den angivna kombineringsoperationen mellan den aktuella beskärningsregionen och Clip‑egenskapen för det angivna [`Graphics`](../).

```csharp
public void SetClip(Graphics g, CombineMode combineMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| g | Graphics | Det [`Graphics`](../) som specificerar beskärningsregionen att kombinera. |
| combineMode | CombineMode | Medlemmen av [`CombineMode`](../../../system.drawing.drawing2d/combinemode/)‑enumerationen som specificerar den kombineringsoperation som ska användas. |

### Se även

* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Rectangle) {#setclip_4}

Ställer in beskärningsregionen för detta [`Graphics`](../) till resultatet av den angivna operationen som kombinerar den aktuella beskärningsregionen och den rektangel som specificeras av en [`Rectangle`](../../rectangle/)‑struktur.

```csharp
public void SetClip(Rectangle rect)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Rectangle | Den [`Rectangle`](../../rectangle/) strukturen att kombinera. |

### Se även

* struct [Rectangle](../../rectangle/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Rectangle, CombineMode) {#setclip_5}

Ställer in beskärningsregionen för detta [`Graphics`](../) till resultatet av den angivna operationen som kombinerar den aktuella beskärningsregionen och den rektangel som specificeras av en [`Rectangle`](../../rectangle/)‑struktur.

```csharp
public void SetClip(Rectangle rect, CombineMode combineMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Rectangle | Den [`Rectangle`](../../rectangle/) strukturen att kombinera. |
| combineMode | CombineMode | Medlemmen av [`CombineMode`](../../../system.drawing.drawing2d/combinemode/)‑enumerationen som specificerar den kombineringsoperation som ska användas. |

### Se även

* struct [Rectangle](../../rectangle/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(RectangleF) {#setclip_6}

Ställer in beskärningsområdet för detta [`Graphics`](../) till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den rektangel som anges av en [`RectangleF`](../../rectanglef/) struktur.

```csharp
public void SetClip(RectangleF rect)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | RectangleF | Den [`RectangleF`](../../rectanglef/) strukturen att kombinera. |

### Se även

* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(RectangleF, CombineMode) {#setclip_7}

Ställer in beskärningsområdet för detta [`Graphics`](../) till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den rektangel som anges av en [`RectangleF`](../../rectanglef/) struktur.

```csharp
public void SetClip(RectangleF rect, CombineMode combineMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | RectangleF | Den [`Rectangle`](../../rectangle/) strukturen att kombinera. |
| combineMode | CombineMode | Kombineringsläget. |

### Se även

* struct [RectangleF](../../rectanglef/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(GraphicsPath) {#setclip}

Ställer in beskärningsområdet för detta [`Graphics`](../) till den angivna [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) .

```csharp
public void SetClip(GraphicsPath path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| path | GraphicsPath | Den [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) som representerar det nya beskärningsområdet. |

### Se även

* class [GraphicsPath](../../../system.drawing.drawing2d/graphicspath/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(GraphicsPath, CombineMode) {#setclip_1}

Ställer in beskärningsområdet för detta [`Graphics`](../) till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den angivna [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/).

```csharp
public void SetClip(GraphicsPath path, CombineMode combineMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| path | GraphicsPath | Den [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) att kombinera.. |
| combineMode | CombineMode | Medlemmen av [`CombineMode`](../../../system.drawing.drawing2d/combinemode/)‑enumerationen som specificerar den kombineringsoperation som ska användas.. |

### Se även

* class [GraphicsPath](../../../system.drawing.drawing2d/graphicspath/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Region, CombineMode) {#setclip_8}

Ställer in beskärningsområdet för detta Graphics till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den angivna Region.

```csharp
public void SetClip(Region region, CombineMode combineMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| region | Region | Region att kombinera. |
| combineMode | CombineMode | Medlem från CombineMode‑enumerationen som specificerar den kombineringsoperation som ska användas. |

### Se även

* class [Region](../../region/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


