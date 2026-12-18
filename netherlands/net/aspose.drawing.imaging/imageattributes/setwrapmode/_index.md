---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "ImageAttributes method. Stelt de wrap-modus in die wordt gebruikt om te bepalen hoe een textuur over een vorm of langs vormranden wordt getegeld. Een textuur wordt over een vorm getegeld om deze te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld"
type: docs
weight: 240
url: /nl/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Stelt de wrap-modus in die wordt gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of langs de randen van een vorm. Een textuur wordt over een vorm getegeld om deze te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| modus | WrapMode | Een element van WrapMode dat specificeert hoe herhaalde kopieën van een afbeelding worden gebruikt om een gebied te betegelen. |

### Zie ook

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Stelt de wrap-modus en kleur in die worden gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of op de randen van de vorm. Een textuur wordt over een vorm getegeld om deze op te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| modus | WrapMode | Een element van WrapMode dat specificeert hoe herhaalde kopieën van een afbeelding worden gebruikt om een gebied te betegelen. |
| color | Color | Een Color-object dat de kleur van pixels buiten een gerenderde afbeelding specificeert. Deze kleur is zichtbaar als de modusparameter is ingesteld op Clamp en de bronrechthoek die aan [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) wordt doorgegeven groter is dan de afbeelding zelf. |

### Zie ook

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Stelt de wrap-modus en kleur in die worden gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of op de randen van de vorm. Een textuur wordt over een vorm getegeld om deze op te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| modus | WrapMode | Een element van WrapMode dat specificeert hoe herhaalde kopieën van een afbeelding worden gebruikt om een gebied te betegelen. |
| color | Color | Een kleurobject dat de kleur van pixels buiten een gerenderde afbeelding specificeert. Deze kleur is zichtbaar als de modusparameter is ingesteld op Clamp en de bronrechthoek die aan [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) wordt doorgegeven groter is dan de afbeelding zelf. |
| clamp | Boolean | Deze parameter heeft geen effect. Stel deze in op false. |

### Zie ook

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


