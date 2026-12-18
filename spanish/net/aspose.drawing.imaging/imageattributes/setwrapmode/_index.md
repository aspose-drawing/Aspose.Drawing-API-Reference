---
title: "ImageAttributes.SetWrapMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método ImageAttributes. Establece el modo de ajuste que se usa para decidir cómo mosaicar una textura a lo largo de una forma o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando."
type: docs
weight: 240
url: /es/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Establece el modo de ajuste que se utiliza para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| modo | WrapMode | Un elemento de WrapMode que especifica cómo se usan copias repetidas de una imagen para mosaicar un área. |

### Ver también

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Establece el modo de ajuste y el color utilizados para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| modo | WrapMode | Un elemento de WrapMode que especifica cómo se usan copias repetidas de una imagen para mosaicar un área. |
| color | Color | Un objeto Color que especifica el color de los píxeles fuera de una imagen renderizada. Este color es visible si el parámetro mode está configurado en Clamp y el rectángulo de origen pasado a [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) es más grande que la propia imagen. |

### Ver también

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Establece el modo de ajuste y el color utilizados para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| modo | WrapMode | Un elemento de WrapMode que especifica cómo se usan copias repetidas de una imagen para mosaicar un área. |
| color | Color | Un objeto color que especifica el color de los píxeles fuera de una imagen renderizada. Este color es visible si el parámetro mode está configurado en Clamp y el rectángulo de origen pasado a [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) es más grande que la propia imagen. |
| clamp | Boolean | Este parámetro no tiene efecto. Establécelo en false. |

### Ver también

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


