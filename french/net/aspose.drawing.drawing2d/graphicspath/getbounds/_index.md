---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPath. Retourne un rectangle qui délimite ce GraphicsPath"
type: docs
weight: 260
url: /fr/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Renvoie un rectangle qui encadre ce `GraphicsPath`.

```csharp
public RectangleF GetBounds()
```

### Valeur de retour

Un RectangleF qui représente un rectangle qui délimite ce GraphicsPath.

### Voir aussi

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Renvoie un rectangle qui encadre ce `GraphicsPath` lorsque ce chemin est transformé par la matrice spécifiée.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| matrix | Matrix | La Matrix qui spécifie une transformation à appliquer à ce chemin avant que le rectangle englobant ne soit calculé. Ce chemin n'est pas transformé de façon permanente ; la transformation n'est utilisée que pendant le processus de calcul du rectangle englobant. |

### Valeur de retour

Un RectangleF qui représente un rectangle qui délimite ce GraphicsPath.

### Voir aussi

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Renvoie un rectangle qui encadre ce `GraphicsPath` lorsque le chemin actuel est transformé par la matrice spécifiée et dessiné avec le crayon spécifié.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| matrix | Matrix | La Matrix qui spécifie une transformation à appliquer à ce chemin avant que le rectangle englobant ne soit calculé. Ce chemin n'est pas transformé de façon permanente ; la transformation n'est utilisée que pendant le processus de calcul du rectangle englobant. |
| pen | Pen | Le Pen avec lequel dessiner le GraphicsPath. |

### Valeur de retour

Un RectangleF qui représente un rectangle qui délimite ce GraphicsPath.

### Voir aussi

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


