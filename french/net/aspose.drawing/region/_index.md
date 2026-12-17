---
title: "Classe Region"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Region. Décrit l'intérieur d'une forme graphique composée de rectangles et de chemins. Cette classe ne peut pas être héritée"
type: docs
weight: 1020
url: /fr/net/aspose.drawing/region/
---
## Region class

Décrit l'intérieur d'une forme graphique composée de rectangles et de chemins. Cette classe ne peut pas être héritée.

```csharp
public sealed class Region : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Region](region/#constructor)() | Initialise une nouvelle instance de la classe `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Initialise une nouvelle instance de la classe `Region` avec le GraphicsPath spécifié. |
| [Region](region/#constructor_3)(Rectangle) | Initialise une nouvelle instance de la classe `Region` à partir de la structure Rectangle spécifiée. |
| [Region](region/#constructor_4)(RectangleF) | Initialise une nouvelle instance de la classe `Region` à partir de la structure RectangleF spécifiée. |
| [Region](region/#constructor_2)(RegionData) | Initialise une nouvelle instance de la classe `Region` à partir des données spécifiées. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Crée une copie exacte de cette Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Met à jour cette Region pour contenir la partie du GraphicsPath spécifié qui n'intersecte pas avec cette Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Met à jour cette Region pour contenir la partie de la structure Rectangle spécifiée qui n'intersecte pas avec cette Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Met à jour cette Region pour contenir la partie de la structure RectangleF spécifiée qui n'intersecte pas avec cette Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Met à jour cette Region pour contenir la partie de la Region spécifiée qui n'intersecte pas avec cette Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Libère toutes les ressources utilisées par cette Region. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Teste si la Region spécifiée est identique à cette Region sur la surface de dessin spécifiée. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Met à jour cette Region pour ne contenir que la partie de son intérieur qui n'intersecte pas avec le GraphicsPath spécifié. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Met à jour cette Region pour ne contenir que la partie de son intérieur qui n’intersecte pas la structure Rectangle spécifiée. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Met à jour cette Region pour ne contenir que la partie de son intérieur qui n’intersecte pas la structure RectangleF spécifiée. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Met à jour cette Region pour ne contenir que la partie de son intérieur qui n’intersecte pas la Region spécifiée. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Obtient une structure RectangleF qui représente un rectangle délimitant cette Region sur la surface de dessin d’un objet Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Renvoie un RegionData qui représente les informations décrivant cette Region. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Renvoie un tableau de structures RectangleF qui approximent cette Region après l’application de la transformation matricielle spécifiée. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Met à jour cette Region à l’intersection d’elle‑même avec le GraphicsPath spécifié. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Met à jour cette Region à l’intersection d’elle‑même avec la structure Rectangle spécifiée. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Met à jour cette Region à l’intersection d’elle‑même avec la structure RectangleF spécifiée. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Met à jour cette Region à l’intersection d’elle‑même avec la Region spécifiée. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Teste si cette Region a un intérieur vide sur la surface de dessin spécifiée. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Teste si cette Region a un intérieur infini sur la surface de dessin spécifiée. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Teste si la structure Point spécifiée est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Teste si la structure PointF spécifiée est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Teste si une partie de la structure Rectangle spécifiée est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Teste si une partie de la structure RectangleF spécifiée est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Teste si le point spécifié est contenu dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Teste si la structure Point spécifiée est contenue dans cette Region lorsqu’elle est dessinée à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Teste si la structure PointF spécifiée est contenue dans cette Region lorsqu’elle est dessinée à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Teste si une partie de la structure Rectangle spécifiée est contenue dans cette Region lorsqu’elle est dessinée à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Teste si une partie de la structure RectangleF spécifiée est contenue dans cette Region lorsqu’elle est dessinée à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Teste si le point spécifié est contenu dans cette Region lorsqu’il est dessiné à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Teste si le point spécifié est contenu dans cet objet Region lorsqu’il est dessiné à l’aide de l’objet Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Teste si une partie du rectangle spécifié est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Teste si une partie du rectangle spécifié est contenue dans cette Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Teste si une partie du rectangle spécifié est contenue dans cette Region lorsqu’il est dessiné à l’aide du Graphics spécifié. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Teste si une partie du rectangle spécifié est contenue dans cette Region lorsqu’il est dessiné à l’aide du Graphics spécifié. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Initialise cette Region à un intérieur vide. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Initialise cet objet Region à un intérieur infini. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Transforme cette Region à l'aide de la Matrix spécifiée. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Décale les coordonnées de cette Region de la valeur spécifiée. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Décale les coordonnées de cette Region de la valeur spécifiée. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Met à jour cette Region à l'union d'elle-même et du GraphicsPath spécifié. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Met à jour cette Region à l'union d'elle-même et de la structure Rectangle spécifiée. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Met à jour cette Region à l'union d'elle-même et de la structure RectangleF spécifiée. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Met à jour cette Region à l'union d'elle-même et de la Region spécifiée. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Met à jour cette Region à l'union moins l'intersection d'elle-même avec le GraphicsPath spécifié. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Met à jour cette Region à l'union moins l'intersection d'elle-même avec la structure Rectangle spécifiée. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Met à jour cette Region à l'union moins l'intersection d'elle-même avec la structure RectangleF spécifiée. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Met à jour cette Region à l'union moins l'intersection d'elle-même avec la Region spécifiée. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


