---
title: "Classe FontFamily"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.FontFamily. Définit un groupe de polices ayant un design de base similaire et certaines variations de styles. Cette classe ne peut pas être héritée."
type: docs
weight: 480
url: /fr/net/aspose.drawing/fontfamily/
---
## FontFamily class

Définit un groupe de polices de caractères ayant un design de base similaire et certaines variations de styles. Cette classe ne peut pas être héritée.

```csharp
public sealed class FontFamily : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Initialise une nouvelle instance de la classe `FontFamily` avec le nom spécifié. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Initialise une nouvelle instance de la classe `FontFamily`. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [GenericMonospace](../../aspose.drawing/fontfamily/genericmonospace/) { get; } | Obtient une FontFamily générique à chasse fixe. |
| static [GenericSansSerif](../../aspose.drawing/fontfamily/genericsansserif/) { get; } | Obtient un objet FontFamily générique sans empattement. |
| static [GenericSerif](../../aspose.drawing/fontfamily/genericserif/) { get; } | Obtient une FontFamily générique avec empattement. |
| [Name](../../aspose.drawing/fontfamily/name/) { get; } | Obtient le nom de cette FontFamily. |
| static [Families](../../aspose.drawing/fontfamily/families/) { get; } | Obtient un tableau contenant tous les objets FontFamily associés au contexte graphique actuel. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Dispose](../../aspose.drawing/fontfamily/dispose/)() | Libère toutes les ressources utilisées par cette FontFamily. |
| override [Equals](../../aspose.drawing/fontfamily/equals/)(object) | Indique si l'objet spécifié est une FontFamily et est identique à cette FontFamily. |
| [GetCellAscent](../../aspose.drawing/fontfamily/getcellascent/)(FontStyle) | Renvoie la montée de cellule, en unités de conception, de la FontFamily du style spécifié. |
| [GetCellDescent](../../aspose.drawing/fontfamily/getcelldescent/)(FontStyle) | Renvoie la descente de cellule, en unités de conception, de la FontFamily du style spécifié. |
| [GetEmHeight](../../aspose.drawing/fontfamily/getemheight/)(FontStyle) | Obtient la hauteur, en unités de conception de police, du carré EM pour le style spécifié. |
| override [GetHashCode](../../aspose.drawing/fontfamily/gethashcode/)() | Obtient un code de hachage pour cette FontFamily. |
| [GetLineSpacing](../../aspose.drawing/fontfamily/getlinespacing/)(FontStyle) | Renvoie l'interligne, en unités de conception, de la FontFamily du style spécifié. L'interligne est la distance verticale entre les lignes de base de deux lignes de texte consécutives. |
| [GetName](../../aspose.drawing/fontfamily/getname/)(int) | Renvoie le nom, dans la langue spécifiée, de cette FontFamily. |
| [IsStyleAvailable](../../aspose.drawing/fontfamily/isstyleavailable/)(FontStyle) | Indique si l'énumération FontStyle spécifiée est disponible. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


