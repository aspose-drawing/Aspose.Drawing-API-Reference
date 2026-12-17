---
title: "Classe Font"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Font. Définit un format particulier pour le texte incluant la police, la taille et les attributs de style. Cette classe ne peut pas être héritée"
type: docs
weight: 470
url: /fr/net/aspose.drawing/font/
---
## Font class

Définit un format particulier pour le texte, incluant la police, la taille et les attributs de style. Cette classe ne peut pas être héritée.

```csharp
public sealed class Font : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Initialise une nouvelle instance de la classe `Font` en utilisant la police existante spécifiée et l'énumération FontStyle. |
| [Font](font/#constructor_1)(FontFamily, float) | Initialise une nouvelle instance de la classe `Font`. |
| [Font](font/#constructor_7)(string, float) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille spécifiée. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille et un style spécifiés. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille et une unité spécifiées. Définit le style sur Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille et un style spécifiés. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille et une unité spécifiées. Le style est défini sur Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille, un style et une unité spécifiés. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille, un style et une unité spécifiés. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille, un style, une unité et un jeu de caractères spécifiés. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille, un style, une unité et un jeu de caractères spécifiés. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Initialise une nouvelle instance de la classe `Font` en utilisant une taille, un style, une unité et un jeu de caractères spécifiés. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Initialise une nouvelle instance de la classe `Font` en utilisant la taille, le style, l'unité et le jeu de caractères spécifiés. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Obtient une valeur indiquant si cette Font est en gras. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Obtient la FontFamily associée à cette Font. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Obtient une valeur byte qui spécifie le jeu de caractères GDI utilisé par cette Font. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Obtient une valeur indiquant si cette Font est dérivée d’une police verticale GDI.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Obtient l'espacement des lignes de cette police. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Obtient une valeur indiquant si la police est un membre de SystemFonts. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Obtient une valeur indiquant si cette Font est en italique. |
| [Name](../../aspose.drawing/font/name/) { get; } | Obtient le nom de la face de cette Font. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Obtient le nom de la police spécifiée à l'origine. |
| [Size](../../aspose.drawing/font/size/) { get; } | Obtient la taille en em de cette Font mesurée dans les unités spécifiées par la propriété Unit. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Obtient la taille en em, en points, de cette Font. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Obtient une valeur indiquant si cette Font spécifie une ligne horizontale traversant la police. |
| [Style](../../aspose.drawing/font/style/) { get; } | Obtient les informations de style pour cette Font. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Obtient le nom de la police système si la propriété IsSystemFont renvoie vrai. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Obtient une valeur indiquant si cette Font est soulignée. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Obtient l'unité de mesure de cette Font. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Crée une copie exacte de cette Font. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Libère toutes les ressources utilisées par cette Font. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Indique si l'objet spécifié est une Font et possède les mêmes valeurs de propriétés FontFamily, GdiVerticalFont, GdiCharSet, Style, Size et Unit que cette Font. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Obtient le code de hachage de cette Font. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Renvoie l'espacement des lignes, en pixels, de cette police. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Renvoie la hauteur, en pixels, de cette Font lorsqu'elle est dessinée sur un dispositif avec la résolution verticale spécifiée. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Renvoie l'espacement des lignes, dans l'unité actuelle d'un Graphics spécifié, de cette police. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Renvoie une représentation sous forme de chaîne lisible par l'homme de cette Font. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


