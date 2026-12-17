---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Graphics. Mesure la chaîne spécifiée lorsqu'elle est dessinée avec le Font spécifié."
type: docs
weight: 620
url: /fr/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Police qui définit le format du texte de la chaîne. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Police qui définit le format du texte de la chaîne. |
| layoutArea | SizeF | Structure SizeF qui spécifie la zone de mise en page maximale pour le texte. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Police qui définit le format du texte de la chaîne. |
| width | Int32 | Largeur maximale de la chaîne en pixels. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée et formatée avec le StringFormat spécifié.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Font définit le format du texte de la chaîne. |
| origine | PointF | Structure PointF qui représente le coin supérieur gauche de la chaîne. |
| stringFormat | StringFormat | StringFormat qui représente les informations de mise en forme, telles que l'espacement des lignes, pour la chaîne. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font* et le paramètre *stringFormat*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée et formatée avec le StringFormat spécifié.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Police qui définit le format du texte de la chaîne. |
| width | Int32 | Largeur maximale de la chaîne. |
| format | StringFormat | StringFormat qui représente les informations de mise en forme, telles que l'espacement des lignes, pour la chaîne. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée dans le paramètre *text* telle qu'elle est dessinée avec le paramètre *font* et le paramètre *format*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée et formatée avec le StringFormat spécifié.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Font définit le format du texte de la chaîne. |
| layoutArea | SizeF | Structure SizeF qui spécifie la zone de mise en page maximale pour le texte. |
| stringFormat | StringFormat | StringFormat qui représente les informations de mise en forme, telles que l'espacement des lignes, pour la chaîne. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font* et le paramètre *stringFormat*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Mesure la chaîne spécifiée lorsqu'elle est dessinée avec la police spécifiée et formatée avec le StringFormat spécifié.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| text | String | Chaîne à mesurer. |
| font | Font | Font définit le format du texte de la chaîne. |
| layoutArea | SizeF | Structure SizeF qui spécifie la zone de mise en page maximale pour le texte. |
| stringFormat | StringFormat | StringFormat qui représente les informations de mise en forme, telles que l'espacement des lignes, pour la chaîne. |
| charactersFitted | Int32& | Nombre de caractères dans la chaîne. |
| linesFilled | Int32& | Nombre de lignes de texte dans la chaîne. |

### Valeur de retour

Cette méthode renvoie une structure SizeF qui représente la taille, dans les unités spécifiées par la propriété PageUnit, de la chaîne spécifiée par le paramètre *text* telle qu'elle est dessinée avec le paramètre *font* et le paramètre *stringFormat*.

### Voir aussi

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


