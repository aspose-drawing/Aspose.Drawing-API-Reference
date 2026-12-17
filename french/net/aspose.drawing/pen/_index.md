---
title: "Classe Pen"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Pen. Définit un objet utilisé pour dessiner des lignes et des courbes."
type: docs
weight: 880
url: /fr/net/aspose.drawing/pen/
---
## Pen class

Définit un objet utilisé pour dessiner des lignes et des courbes.

```csharp
public class Pen : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Initialise une nouvelle instance de la classe `Pen` avec le Brush spécifié. |
| [Pen](pen/#constructor_2)(Color) | Initialise une nouvelle instance de la classe `Pen` avec le Color spécifié. |
| [Pen](pen/#constructor_1)(Brush, float) | Initialise une nouvelle instance de la classe Pen avec le Brush et la Width spécifiés. |
| [Pen](pen/#constructor_3)(Color, float) | Initialise une nouvelle instance de la classe Pen avec les propriétés Color et Width spécifiées. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | Obtient ou définit l'alignement de ce Pen. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | Obtient ou définit le Brush qui détermine les attributs de ce Pen. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | Obtient ou définit la couleur de ce Pen. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | Obtient ou définit un tableau de valeurs qui spécifie un Pen composé. Un Pen composé trace une ligne composée de lignes parallèles et d'espaces. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | Obtient ou définit un cap personnalisé à utiliser à l'extrémité des lignes dessinées avec ce Pen. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | Obtient ou définit un cap personnalisé à utiliser au début des lignes dessinées avec ce Pen. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | Obtient ou définit le style de cap utilisé à l'extrémité des tirets qui composent les lignes pointillées dessinées avec ce Pen. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | Obtient ou définit la distance entre le début d'une ligne et le commencement d'un motif de tirets. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | Obtient ou définit un tableau de tirets et d'espaces personnalisés. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | Obtient ou définit le style utilisé pour les lignes pointillées dessinées avec ce Pen. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | Obtient ou définit le style de cap utilisé à l'extrémité des lignes dessinées avec ce Pen. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | Obtient ou définit le style de jointure pour les extrémités de deux lignes consécutives dessinées avec ce Pen. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | Obtient ou définit la limite de l'épaisseur de la jointure sur un coin en biseau. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | Obtient le style des lignes dessinées avec ce Pen. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | Obtient ou définit le style de cap utilisé au début des lignes dessinées avec ce Pen. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | Obtient ou définit une copie de la transformation géométrique pour ce `Pen`. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | Obtient ou définit la largeur de ce `Pen`, en unités de l'objet Graphics utilisé pour le dessin. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | Crée une copie exacte de ce `Pen`. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | Libère toutes les ressources utilisées par ce `Pen`. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Multiplie la matrice de transformation de ce `Pen` par la matrice spécifiée. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplie la matrice de transformation de ce `Pen` par la matrice spécifiée dans l'ordre spécifié. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | Réinitialise la matrice de transformation géométrique de ce `Pen` à l'identité. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | Fait pivoter la transformation géométrique locale du `Pen` de l'angle spécifié. Cette méthode préfixe la rotation à la transformation. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Fait pivoter la transformation géométrique locale du `Pen` de l'angle spécifié dans l'ordre spécifié. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | Met à l'échelle la transformation géométrique locale du `Pen` par les facteurs spécifiés. Cette méthode préfixe la matrice d'échelle à la transformation. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Met à l'échelle la transformation géométrique locale du `Pen` par les facteurs spécifiés dans l'ordre spécifié. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Définit les valeurs qui déterminent le style de terminaison utilisé pour terminer les lignes tracées par ce `Pen`. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | Effectue une translation de la transformation géométrique locale du `Pen` selon les dimensions spécifiées. Cette méthode préfixe la translation à la transformation. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Effectue une translation de la transformation géométrique locale du `Pen` selon les dimensions spécifiées dans l'ordre spécifié. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


