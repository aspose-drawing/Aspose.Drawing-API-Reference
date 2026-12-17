---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "ImageAttributes-Methode. Legt den Wrap-Modus fest, der verwendet wird, um zu bestimmen, wie eine Textur über eine Form oder an Formgrenzen gekachelt wird. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die zu füllende Form."
type: docs
weight: 240
url: /de/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Legt den Wrap‑Modus fest, der bestimmt, wie eine Textur über eine Form oder an Formgrenzen gekachelt wird. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die zu füllende Form.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| mode | WrapMode | Ein Element von WrapMode, das angibt, wie wiederholte Kopien eines Bildes zum Kacheln eines Bereichs verwendet werden. |

### Siehe auch

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Legt den Wrap-Modus und die Farbe fest, die verwendet werden, um zu bestimmen, wie eine Textur über eine Form gekachelt wird, bzw. an Formgrenzen. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die Form, die sie füllt.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| mode | WrapMode | Ein Element von WrapMode, das angibt, wie wiederholte Kopien eines Bildes zum Kacheln eines Bereichs verwendet werden. |
| color | Color | Ein Color-Objekt, das die Farbe von Pixeln außerhalb eines gerenderten Bildes angibt. Diese Farbe ist sichtbar, wenn der Modus‑Parameter auf Clamp gesetzt ist und das Quellrechteck, das an [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) übergeben wird, größer ist als das Bild selbst. |

### Siehe auch

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Legt den Wrap-Modus und die Farbe fest, die verwendet werden, um zu bestimmen, wie eine Textur über eine Form gekachelt wird, bzw. an Formgrenzen. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die Form, die sie füllt.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| mode | WrapMode | Ein Element von WrapMode, das angibt, wie wiederholte Kopien eines Bildes zum Kacheln eines Bereichs verwendet werden. |
| color | Color | Ein Color-Objekt, das die Farbe von Pixeln außerhalb eines gerenderten Bildes angibt. Diese Farbe ist sichtbar, wenn der Modus‑Parameter auf Clamp gesetzt ist und das Quellrechteck, das an [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) übergeben wird, größer ist als das Bild selbst. |
| clamp | Boolean | Dieser Parameter hat keine Wirkung. Setzen Sie ihn auf false. |

### Siehe auch

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


