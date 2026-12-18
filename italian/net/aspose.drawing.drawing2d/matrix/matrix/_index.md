---
title: "Matrix.Matrix"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Costruttore Matrix. Inizializza una nuova istanza della classe Matrix come matrice identità"
type: docs
weight: 10
url: /it/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Inizializza una nuova istanza della classe Matrix come matrice identità.

```csharp
public Matrix()
```

### Vedi anche

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Inizializza una nuova istanza della classe Matrix con gli elementi specificati.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| m11 | Single | Il valore nella prima riga e prima colonna della nuova Matrix. |
| m12 | Single | Il valore nella prima riga e seconda colonna della nuova Matrix. |
| m21 | Single | Il valore nella seconda riga e prima colonna della nuova Matrix. |
| m22 | Single | Il valore nella seconda riga e seconda colonna della nuova Matrix. |
| dx | Single | Il valore nella terza riga e prima colonna della nuova Matrix. |
| dy | Single | Il valore nella terza riga e seconda colonna della nuova Matrix. |

### Vedi anche

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Inizializza una nuova istanza della classe [`Matrix`](../) alla trasformazione geometrica definita dal rettangolo specificato e dall'array di punti.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Rectangle | Una struttura Rectangle che rappresenta il rettangolo da trasformare. |
| plgpts | Point[] | Un array di tre strutture Point che rappresenta i punti di un parallelogramma verso il quale devono essere trasformati gli angoli superiore sinistro, superiore destro e inferiore sinistro del rettangolo. L'angolo inferiore destro del parallelogma è implicito nei primi tre angoli. |

### Vedi anche

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Inizializza una nuova istanza della classe [`Matrix`](../) alla trasformazione geometrica definita dal rettangolo specificato e dall'array di punti.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | RectangleF | Una struttura RectangleF che rappresenta il rettangolo da trasformare. |
| plgpts | PointF[] | Un array di tre strutture PointF che rappresenta i punti di un parallelogramma verso il quale devono essere trasformati gli angoli superiore sinistro, superiore destro e inferiore sinistro del rettangolo. L'angolo inferiore destro del parallelogma è implicito nei primi tre angoli. |

### Vedi anche

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


