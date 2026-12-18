---
title: "Matrix.Matrix"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Constructor Matrix. Inicializa una nueva instancia de la clase Matrix como la matriz identidad"
type: docs
weight: 10
url: /es/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Inicializa una nueva instancia de la clase Matrix como la matriz identidad.

```csharp
public Matrix()
```

### Ver también

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Inicializa una nueva instancia de la clase Matrix con los elementos especificados.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| m11 | Single | El valor en la primera fila y primera columna de la nueva Matrix. |
| m12 | Single | El valor en la primera fila y segunda columna de la nueva Matrix. |
| m21 | Single | El valor en la segunda fila y primera columna de la nueva Matrix. |
| m22 | Single | El valor en la segunda fila y segunda columna de la nueva Matrix. |
| dx | Single | El valor en la tercera fila y primera columna de la nueva Matrix. |
| dy | Single | El valor en la tercera fila y segunda columna de la nueva Matrix. |

### Ver también

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Inicializa una nueva instancia de la clase [`Matrix`](../) al transformado geométrico definido por el rectángulo especificado y la matriz de puntos.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Rectangle | Una estructura Rectangle que representa el rectángulo a transformar. |
| plgpts | Point[] | Una matriz de tres estructuras Point que representa los puntos de un paralelogramo al que se transformarán las esquinas superior izquierda, superior derecha e inferior izquierda del rectángulo. La esquina inferior derecha del paralelogramo se deduce de las tres primeras esquinas. |

### Ver también

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Inicializa una nueva instancia de la clase [`Matrix`](../) al transformado geométrico definido por el rectángulo especificado y la matriz de puntos.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | RectangleF | Una estructura RectangleF que representa el rectángulo a transformar. |
| plgpts | PointF[] | Una matriz de tres estructuras PointF que representa los puntos de un paralelogramo al que se transformarán las esquinas superior izquierda, superior derecha e inferior izquierda del rectángulo. La esquina inferior derecha del paralelogramo se deduce de las tres primeras esquinas. |

### Ver también

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


