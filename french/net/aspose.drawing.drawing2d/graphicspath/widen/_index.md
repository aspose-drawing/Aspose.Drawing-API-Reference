---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPath. Ajoute un contour supplémentaire au chemin"
type: docs
weight: 360
url: /fr/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Ajoute un contour supplémentaire au chemin.

```csharp
public void Widen(Pen pen)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| pen | Pen | Un Pen qui spécifie la largeur entre le contour original du chemin et le nouveau contour créé par cette méthode. |

### Exceptions

| exception | condition |
| --- | --- |
| NotImplementedException | Méthode non implémentée. |

### Voir aussi

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Ajoute un contour supplémentaire au GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| pen | Pen | Un Pen qui spécifie la largeur entre le contour original du chemin et le nouveau contour créé par cette méthode. |
| matrix | Matrix | Une Matrix qui spécifie une transformation à appliquer au chemin avant l'élargissement. |

### Voir aussi

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Remplace ce GraphicsPath par des courbes qui entourent la zone remplie lorsque ce chemin est tracé avec le stylo spécifié.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| pen | Pen | Un Pen qui spécifie la largeur entre le contour original du chemin et le nouveau contour créé par cette méthode. |
| matrix | Matrix | Une Matrix qui spécifie une transformation à appliquer au chemin avant l'élargissement. |
| flatness | Single | Une valeur qui spécifie la finesse des courbes. |

## Remarques

L'implémentation MS System.Drawing appelle Flatten() à l'intérieur de Widen() ou utilise le même algorithme. L'implémentation Aspose.Drawing utilise l'algorithme Skia sans remplacer les courbes par des segments de ligne. Elle ignore le paramètre `flatness`.

### Voir aussi

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


