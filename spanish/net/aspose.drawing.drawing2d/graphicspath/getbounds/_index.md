---
title: "GraphicsPath.GetBounds"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPath. Devuelve un rectángulo que delimita este GraphicsPath"
type: docs
weight: 260
url: /es/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Devuelve un rectángulo que delimita este GraphicsPath.

```csharp
public RectangleF GetBounds()
```

### Valor de retorno

Un RectangleF que representa un rectángulo que delimita este GraphicsPath.

### Ver también

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Devuelve un rectángulo que delimita este GraphicsPath cuando esta ruta se transforma mediante la Matrix especificada.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | Matrix | La Matrix que especifica una transformación que se aplicará a esta ruta antes de calcular el rectángulo delimitador. Esta ruta no se transforma permanentemente; la transformación se utiliza solo durante el proceso de cálculo del rectángulo delimitador. |

### Valor de retorno

Un RectangleF que representa un rectángulo que delimita este GraphicsPath.

### Ver también

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Devuelve un rectángulo que delimita este GraphicsPath cuando la ruta actual se transforma mediante la Matrix especificada y se dibuja con la Pen especificada.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | Matrix | La Matrix que especifica una transformación que se aplicará a esta ruta antes de calcular el rectángulo delimitador. Esta ruta no se transforma permanentemente; la transformación se utiliza solo durante el proceso de cálculo del rectángulo delimitador. |
| pen | Pen | El Pen con el que dibujar el GraphicsPath. |

### Valor de retorno

Un RectangleF que representa un rectángulo que delimita este GraphicsPath.

### Ver también

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


