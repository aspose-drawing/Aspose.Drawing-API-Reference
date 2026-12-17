---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPath. Ajoute une courbe spline à la figure actuelle. Une courbe spline cardinale est utilisée parce que la courbe passe par chacun des points du tableau."
type: docs
weight: 110
url: /fr/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Ajoute une courbe spline à la figure actuelle. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau.

```csharp
public void AddCurve(Point[] points)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| points | Point[] | Un tableau de structures Point qui représente les points qui définissent la courbe. |

### Voir aussi

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Ajoute une courbe spline à la figure actuelle. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau.

```csharp
public void AddCurve(PointF[] points)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| points | PointF[] | Un tableau de structures PointF qui représente les points qui définissent la courbe. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Ajoute une courbe spline à la figure actuelle.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| points | PointF[] | Un tableau de structures PointF qui représente les points qui définissent la courbe. |
| tension | Single | Une valeur qui spécifie la quantité de courbure entre les points de contrôle. Des valeurs supérieures à 1 produisent des résultats imprévisibles. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Ajoute une courbe spline à la figure actuelle.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| points | PointF[] | Un tableau de structures PointF qui représente les points qui définissent la courbe. |
| offset | Int32 | L'index de l'élément dans le tableau *points* qui est utilisé comme premier point de la courbe. |
| numberOfSegments | Int32 | Le nombre de segments utilisés pour dessiner la courbe. Un segment peut être considéré comme une ligne reliant deux points. |
| tension | Single | Une valeur qui spécifie la quantité de courbure entre les points de contrôle. Des valeurs supérieures à 1 produisent des résultats imprévisibles. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


