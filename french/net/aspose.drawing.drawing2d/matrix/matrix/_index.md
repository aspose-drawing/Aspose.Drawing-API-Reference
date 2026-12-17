---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Constructeur Matrix. Initialise une nouvelle instance de la classe Matrix comme matrice identité."
type: docs
weight: 10
url: /fr/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Initialise une nouvelle instance de la classe Matrix en tant que matrice identité.

```csharp
public Matrix()
```

### Voir aussi

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Initialise une nouvelle instance de la classe Matrix avec les éléments spécifiés.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| m11 | Single | La valeur dans la première ligne et la première colonne de la nouvelle Matrix. |
| m12 | Single | La valeur dans la première ligne et la deuxième colonne de la nouvelle Matrix. |
| m21 | Single | La valeur dans la deuxième ligne et la première colonne de la nouvelle Matrix. |
| m22 | Single | La valeur dans la deuxième ligne et la deuxième colonne de la nouvelle Matrix. |
| dx | Single | La valeur dans la troisième ligne et la première colonne de la nouvelle Matrix. |
| dy | Single | La valeur dans la troisième ligne et la deuxième colonne de la nouvelle Matrix. |

### Voir aussi

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Initialise une nouvelle instance de la classe [`Matrix`](../) pour la transformation géométrique définie par le rectangle spécifié et le tableau de points.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | Rectangle | Une structure Rectangle qui représente le rectangle à transformer. |
| plgpts | Point[] | Un tableau de trois structures Point qui représente les points d'un parallélogramme vers lequel les coins supérieur gauche, supérieur droit et inférieur gauche du rectangle doivent être transformés. Le coin inférieur droit du parallélogramme est implicite à partir des trois premiers coins. |

### Voir aussi

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Initialise une nouvelle instance de la classe [`Matrix`](../) pour la transformation géométrique définie par le rectangle spécifié et le tableau de points.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | RectangleF | Une structure RectangleF qui représente le rectangle à transformer. |
| plgpts | PointF[] | Un tableau de trois structures PointF qui représente les points d'un parallélogramme vers lequel les coins supérieur gauche, supérieur droit et inférieur gauche du rectangle doivent être transformés. Le coin inférieur droit du parallélogramme est implicite à partir des trois premiers coins. |

### Voir aussi

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


