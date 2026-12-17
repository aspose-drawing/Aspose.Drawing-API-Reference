---
title: "Classe LinearGradientBrush"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Drawing2D.LinearGradientBrush. Encapsule un pinceau avec un dégradé linéaire. Cette classe ne peut pas être héritée."
type: docs
weight: 310
url: /fr/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Encapsule un pinceau avec un dégradé linéaire. Cette classe ne peut pas être héritée.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Initialise une nouvelle instance de la classe `LinearGradientBrush` avec les points et les couleurs spécifiés. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Initialise une nouvelle instance de la classe `LinearGradientBrush` avec les points et les couleurs spécifiés. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et un angle d'orientation. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et l'orientation. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et un angle d'orientation. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et un mode d'orientation. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et un angle d'orientation. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Initialise une nouvelle instance de la classe `LinearGradientBrush` basée sur un rectangle, les couleurs de départ et d'arrivée, et un angle d'orientation. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Obtient ou définit un Blend qui spécifie les positions et les facteurs définissant une atténuation personnalisée pour le dégradé. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Obtient ou définit une valeur indiquant si la correction gamma est activée pour ce LinearGradientBrush. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Obtient ou définit un ColorBlend qui définit un dégradé linéaire multicolore. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Obtient ou définit les couleurs de départ et d'arrivée du dégradé. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Obtient une région rectangulaire qui définit les points de départ et d'arrivée du dégradé. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Obtient ou définit une copie de Matrix qui définit une transformation géométrique locale pour ce LinearGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Obtient ou définit une énumération WrapMode qui indique le mode d'enroulement pour ce LinearGradientBrush. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Crée une copie exacte de ce LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Libère toutes les ressources utilisées par cet objet Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Multiplie la Matrix qui représente la transformation géométrique locale de ce LinearGradientBrush par la Matrix spécifiée en préfixant la Matrix spécifiée. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplie la Matrix qui représente la transformation géométrique locale de ce LinearGradientBrush par la Matrix spécifiée dans l'ordre spécifié. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Réinitialise la propriété Transform à l'identité. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Fait pivoter la transformation géométrique locale de l'angle spécifié. Cette méthode préfixe la rotation à la transformation. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Fait pivoter la transformation géométrique locale de l'angle spécifié dans l'ordre spécifié. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Mise à l'échelle de la transformation géométrique locale par les valeurs spécifiées. Cette méthode préfixe la matrice de mise à l'échelle à la transformation. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Mise à l'échelle de la transformation géométrique locale par les valeurs spécifiées dans l'ordre spécifié. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crée un dégradé linéaire avec une couleur centrale et une atténuation linéaire vers une couleur unique aux deux extrémités. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crée un dégradé linéaire avec une couleur centrale et une atténuation linéaire vers une couleur unique aux deux extrémités. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crée une atténuation de dégradé basée sur une courbe en forme de cloche. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crée une atténuation de dégradé basée sur une courbe en forme de cloche. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Déplace la transformation géométrique locale des dimensions spécifiées. Cette méthode préfixe la translation à la transformation. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Déplace la transformation géométrique locale des dimensions spécifiées dans l'ordre spécifié. |

### Voir aussi

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


