---
title: "GraphicsPath.AddCurve"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPath. Añade una curva spline a la figura actual. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz."
type: docs
weight: 110
url: /es/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Agrega una curva spline a la figura actual. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz.

```csharp
public void AddCurve(Point[] points)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| puntos | Point[] | Una matriz de estructuras Point que representa los puntos que definen la curva. |

### Ver también

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Agrega una curva spline a la figura actual. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz.

```csharp
public void AddCurve(PointF[] points)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| puntos | PointF[] | Una matriz de estructuras PointF que representa los puntos que definen la curva. |

### Ver también

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Agrega una curva spline a la figura actual.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| puntos | PointF[] | Una matriz de estructuras PointF que representa los puntos que definen la curva. |
| tensión | Single | Un valor que especifica la cantidad que la curva se dobla entre los puntos de control. Valores mayores que 1 producen resultados impredecibles. |

### Ver también

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Agrega una curva spline a la figura actual.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| puntos | PointF[] | Una matriz de estructuras PointF que representa los puntos que definen la curva. |
| desplazamiento | Int32 | El índice del elemento en la matriz *points* que se usa como el primer punto de la curva. |
| numberOfSegments | Int32 | El número de segmentos utilizados para dibujar la curva. Un segmento puede considerarse como una línea que conecta dos puntos. |
| tensión | Single | Un valor que especifica la cantidad que la curva se dobla entre los puntos de control. Valores mayores que 1 producen resultados impredecibles. |

### Ver también

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


