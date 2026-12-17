---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Matrix-Konstruktor. Initialisiert eine neue Instanz der Matrix-Klasse als Einheitsmatrix."
type: docs
weight: 10
url: /de/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Initialisiert eine neue Instanz der Matrix-Klasse als Einheitsmatrix.

```csharp
public Matrix()
```

### Siehe auch

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Initialisiert eine neue Instanz der Matrix-Klasse mit den angegebenen Elementen.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| m11 | Single | Der Wert in der ersten Zeile und ersten Spalte der neuen Matrix. |
| m12 | Single | Der Wert in der ersten Zeile und zweiten Spalte der neuen Matrix. |
| m21 | Single | Der Wert in der zweiten Zeile und ersten Spalte der neuen Matrix. |
| m22 | Single | Der Wert in der zweiten Zeile und zweiten Spalte der neuen Matrix. |
| dx | Single | Der Wert in der dritten Zeile und ersten Spalte der neuen Matrix. |
| dy | Single | Der Wert in der dritten Zeile und zweiten Spalte der neuen Matrix. |

### Siehe auch

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Initialisiert eine neue Instanz der [`Matrix`](../)-Klasse für die geometrische Transformation, die durch das angegebene Rechteck und das Array von Punkten definiert ist.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | Rectangle | Eine Rectangle-Struktur, die das zu transformierende Rechteck darstellt. |
| plgpts | Point[] | Ein Array von drei Point-Strukturen, das die Punkte eines Parallelogramms darstellt, zu dem die obere linke, obere rechte und untere linke Ecke des Rechtecks transformiert werden sollen. Die untere rechte Ecke des Parallelogramms wird durch die ersten drei Ecken impliziert. |

### Siehe auch

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Initialisiert eine neue Instanz der [`Matrix`](../)-Klasse für die geometrische Transformation, die durch das angegebene Rechteck und das Array von Punkten definiert ist.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | RectangleF | Eine RectangleF-Struktur, die das zu transformierende Rechteck darstellt. |
| plgpts | PointF[] | Ein Array von drei PointF-Strukturen, das die Punkte eines Parallelogramms darstellt, zu dem die obere linke, obere rechte und untere linke Ecke des Rechtecks transformiert werden sollen. Die untere rechte Ecke des Parallelogramms wird durch die ersten drei Ecken impliziert. |

### Siehe auch

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


