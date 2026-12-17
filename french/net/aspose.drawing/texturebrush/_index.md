---
title: "Classe TextureBrush"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.TextureBrush. Chaque propriété de la classe TextureBrush est un objet Brush qui utilise une image pour remplir l'intérieur d'une forme. Cette classe ne peut pas être héritée"
type: docs
weight: 1210
url: /fr/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Chaque propriété de la classe TextureBrush est un objet Brush qui utilise une image pour remplir l'intérieur d'une forme. Cette classe ne peut pas être héritée.

```csharp
public sealed class TextureBrush : Brush
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Initialise une nouvelle instance de la classe `TextureBrush` qui utilise l'image spécifiée. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Initialise une nouvelle instance de la classe `TextureBrush` qui utilise l'image spécifiée, et le rectangle de délimitation. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Initialise une nouvelle instance de la classe `TextureBrush` qui utilise l'image spécifiée et le mode d'habillage. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Initialise une nouvelle instance de la classe `TextureBrush` qui utilise l'image spécifiée, le rectangle de délimitation, et les attributs d'image. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Initialise une nouvelle instance de la classe `TextureBrush` qui utilise l'image spécifiée, le mode d'habillage, et le rectangle de délimitation. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Obtient l'objet Image associé à cet objet TextureBrush. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Obtient ou définit une copie de l'objet Matrix qui définit une transformation géométrique locale pour l'image associée à cet objet TextureBrush. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Obtient ou définit une énumération WrapMode qui indique le mode d'habillage pour cet objet TextureBrush. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Crée une copie exacte de cet objet TextureBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Libère toutes les ressources utilisées par cet objet Brush. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Multiplie l'objet Matrix qui représente la transformation géométrique locale de cet objet TextureBrush par l'objet Matrix spécifié en le préfixant. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplie l'objet Matrix qui représente la transformation géométrique locale de cet objet TextureBrush par l'objet Matrix spécifié dans l'ordre spécifié. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Réinitialise la propriété Transform de cet objet TextureBrush à l'identité. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Fait pivoter la transformation géométrique locale de cet objet TextureBrush du montant spécifié. Cette méthode préfixe la rotation à la transformation. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Fait pivoter la transformation géométrique locale de cet objet TextureBrush du montant spécifié dans l'ordre spécifié. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Met à l'échelle la transformation géométrique locale de cet objet TextureBrush par les valeurs spécifiées. Cette méthode préfixe la matrice d'échelle à la transformation. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Met à l'échelle la transformation géométrique locale de cet objet TextureBrush par les valeurs spécifiées dans l'ordre spécifié. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Translater la transformation géométrique locale de cet objet TextureBrush par les dimensions spécifiées. Cette méthode préfixe la translation à la transformation. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Translater la transformation géométrique locale de cet objet TextureBrush par les dimensions spécifiées dans l'ordre spécifié. |

### Voir aussi

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


