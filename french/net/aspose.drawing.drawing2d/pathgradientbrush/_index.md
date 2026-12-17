---
title: "Classe PathGradientBrush"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Drawing2D.PathGradientBrush. Encapsule un objet Brush qui remplit l'intérieur d'un objet GraphicsPath avec un dégradé. Cette classe ne peut pas être héritée."
type: docs
weight: 360
url: /fr/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Encapsule un objet Brush qui remplit l'intérieur d'un objet GraphicsPath avec un dégradé. Cette classe ne peut pas être héritée.

```csharp
public sealed class PathGradientBrush : Brush
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Initialise une nouvelle instance de la classe `PathGradientBrush` avec le chemin spécifié. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Initialise une nouvelle instance de la classe `PathGradientBrush` avec les points spécifiés. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Initialise une nouvelle instance de la classe `PathGradientBrush` avec les points spécifiés. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Initialise une nouvelle instance de la classe `PathGradientBrush` avec les points spécifiés et le mode d'enroulement. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Initialise une nouvelle instance de la classe `PathGradientBrush` avec les points spécifiés et le mode d'enroulement. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Obtient ou définit un Blend qui spécifie les positions et les facteurs définissant une atténuation personnalisée pour le dégradé. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Obtient ou définit la couleur au centre du dégradé de chemin. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Obtient ou définit le point central du dégradé de chemin. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Obtient ou définit le point de focalisation pour la chute du dégradé. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Obtient ou définit un ColorBlend qui définit un dégradé linéaire multicolore. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Obtient un rectangle englobant pour ce PathGradientBrush. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Obtient ou définit un tableau de couleurs correspondant aux points du chemin que ce PathGradientBrush remplit. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Obtient ou définit une copie de la Matrix qui définit une transformation géométrique locale pour ce PathGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Obtient ou définit un WrapMode qui indique le mode d'enroulement pour ce PathGradientBrush. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | Crée une copie exacte de ce PathGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Libère toutes les ressources utilisées par cet objet Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Met à jour la matrice de transformation du pinceau avec le produit de la matrice de transformation du pinceau multipliée par une autre matrice. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Met à jour la matrice de transformation du pinceau avec le produit de la matrice de transformation du pinceau multipliée par une autre matrice. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Réinitialise la propriété Transform à l'identité. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Fait pivoter la transformation géométrique locale de l'angle spécifié. Cette méthode préfixe la rotation à la transformation. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Fait pivoter la transformation géométrique locale de l'angle spécifié dans l'ordre spécifié. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Mise à l'échelle de la transformation géométrique locale par les valeurs spécifiées. Cette méthode préfixe la matrice de mise à l'échelle à la transformation. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Mise à l'échelle de la transformation géométrique locale par les valeurs spécifiées dans l'ordre spécifié. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crée un dégradé avec une couleur centrale et une chute linéaire vers une couleur environnante. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crée un dégradé avec une couleur centrale et une chute linéaire vers chaque couleur environnante. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crée un pinceau de dégradé qui change de couleur en partant du centre du chemin vers la bordure du chemin. La transition d'une couleur à l'autre est basée sur une courbe en forme de cloche. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crée un pinceau de dégradé qui change de couleur en partant du centre du chemin vers la bordure du chemin. La transition d'une couleur à l'autre est basée sur une courbe en forme de cloche. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Applique la translation spécifiée à la transformation géométrique locale. Cette méthode préfixe la translation à la transformation. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Applique la translation spécifiée à la transformation géométrique locale dans l'ordre spécifié. |

### Voir aussi

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


