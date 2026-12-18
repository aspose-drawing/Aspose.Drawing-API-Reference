---
title: "Graphics.DrawArc"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Graphics. Dibuja un arco que representa una porción de una elipse especificada por una estructura RectangleF"
type: docs
weight: 260
url: /es/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

Dibuja un arco que representa una porción de una elipse especificada por una estructura RectangleF.

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pen | Pen | Pluma que determina el color, el ancho y el estilo del arco. |
| rect | RectangleF | Estructura RectangleF que define los límites de la elipse. |
| startAngle | Single | Ángulo en grados medido en sentido horario desde el eje x hasta el punto de inicio del arco. |
| sweepAngle | Single | Ángulo en grados medido en sentido horario desde el parámetro startAngle hasta el punto final del arco. |

### Ver también

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

Dibuja un arco que representa una porción de una elipse especificada por un par de coordenadas, un ancho y una altura.

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pen | Pen | Pluma que determina el color, el ancho y el estilo del arco. |
| x | Single | La coordenada x de la esquina superior izquierda del rectángulo que define la elipse. |
| y | Single | La coordenada y de la esquina superior izquierda del rectángulo que define la elipse. |
| ancho | Single | Ancho del rectángulo que define la elipse. |
| alto | Single | Altura del rectángulo que define la elipse. |
| startAngle | Single | Ángulo en grados medido en sentido horario desde el eje x hasta el punto de inicio del arco. |
| sweepAngle | Single | Ángulo en grados medido en sentido horario desde el parámetro startAngle hasta el punto final del arco. |

### Ver también

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


