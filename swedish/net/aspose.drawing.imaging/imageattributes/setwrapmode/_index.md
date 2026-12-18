---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "ImageAttributes‑metod. Ställer in omslagsläget som används för att bestämma hur en textur ska tile‑läggas över en form eller vid formgränser. En textur tile‑läggs över en form för att fylla den när texturen är mindre än den form den fyller."
type: docs
weight: 240
url: /sv/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Ställer in wrap-läget som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| läge | WrapMode | Ett element av WrapMode som specificerar hur upprepade kopior av en bild används för att tile‑lägga ett område. |

### Se även

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Ställer in wrap-läget och färgen som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| läge | WrapMode | Ett element av WrapMode som specificerar hur upprepade kopior av en bild används för att tile‑lägga ett område. |
| color | Color | Ett Color-objekt som specificerar färgen på pixlar utanför en renderad bild. Denna färg är synlig om lägesparametern är satt till Clamp och källrektangeln som skickas till [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) är större än själva bilden. |

### Se även

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Ställer in wrap-läget och färgen som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| läge | WrapMode | Ett element av WrapMode som specificerar hur upprepade kopior av en bild används för att tile‑lägga ett område. |
| color | Color | Ett färgobjekt som specificerar färgen på pixlar utanför en renderad bild. Denna färg är synlig om lägesparametern är satt till Clamp och källrektangeln som skickas till [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) är större än själva bilden. |
| clamp | Boolean | Denna parameter har ingen effekt. Sätt den till false. |

### Se även

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


