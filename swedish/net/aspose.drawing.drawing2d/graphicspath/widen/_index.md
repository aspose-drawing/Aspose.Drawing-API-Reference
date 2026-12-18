---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPath-metod. Lägger till en extra kontur till sökvägen"
type: docs
weight: 360
url: /sv/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Lägger till en extra kontur till sökvägen.

```csharp
public void Widen(Pen pen)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | En Pen som specificerar bredden mellan den ursprungliga konturen av sökvägen och den nya kontur som den här metoden skapar. |

### Undantag

| undantag | villkor |
| --- | --- |
| NotImplementedException | Metoden är inte implementerad. |

### Se även

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Lägger till en extra kontur till GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | En Pen som specificerar bredden mellan den ursprungliga konturen av sökvägen och den nya kontur som den här metoden skapar. |
| matris | Matrix | En Matrix som specificerar en transformation att tillämpa på sökvägen innan den breddas. |

### Se även

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Ersätter denna GraphicsPath med kurvor som omsluter området som fylls när denna sökväg ritas med den angivna pennan.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | En Pen som specificerar bredden mellan den ursprungliga konturen av sökvägen och den nya kontur som den här metoden skapar. |
| matris | Matrix | En Matrix som specificerar en transformation att tillämpa på sökvägen innan den breddas. |
| flatness | Single | Ett värde som specificerar plattheten för kurvor. |

## Anmärkningar

MS System.Drawing-implementationen anropar Flatten() inom Widen() eller använder samma algoritm. Aspose.Drawing-implementationen använder Skia-algoritmen utan att ersätta kurvorna med linjesegment. Den ignorerar `flatness`-parametern.

### Se även

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


