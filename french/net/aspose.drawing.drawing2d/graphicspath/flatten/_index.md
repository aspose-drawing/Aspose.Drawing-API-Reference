---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPath. Convertit chaque courbe de ce chemin en une séquence de segments de ligne connectés"
type: docs
weight: 250
url: /fr/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Convertit chaque courbe de ce chemin en une séquence de segments de ligne connectés.

```csharp
public void Flatten()
```

### Voir aussi

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Applique la transformation spécifiée puis convertit chaque courbe de ce `GraphicsPath`.

```csharp
public void Flatten(Matrix matrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| matrix | Matrix | Une Matrix par laquelle transformer ce GraphicsPath avant l'aplatissement. |

### Voir aussi

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Convertit chaque courbe de ce `GraphicsPath` en une séquence de segments de ligne connectés.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| matrix | Matrix | Une Matrix par laquelle transformer ce GraphicsPath avant l'aplatissement. |
| flatness | Single | Spécifie l'erreur maximale autorisée entre la courbe et son approximation aplatie. Une valeur de 0,25 est la valeur par défaut. Réduire la valeur de flatness augmentera le nombre de segments de ligne dans l'approximation. |

### Voir aussi

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


