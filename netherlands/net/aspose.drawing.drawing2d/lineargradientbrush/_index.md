---
title: "Klasse LinearGradientBrush"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush class. Omvat een Brush met een lineaire gradiënt. Deze klasse kan niet worden geërfd"
type: docs
weight: 310
url: /nl/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Omvat een Brush met een lineaire gradient. Deze klasse kan niet worden geërfd.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse met de opgegeven punten en kleuren. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse met de opgegeven punten en kleuren. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en een oriëntatiehoek. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en oriëntatie. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en een oriëntatiehoek. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en een oriëntatiemodus. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en een oriëntatiehoek. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Initialiseert een nieuw exemplaar van de `LinearGradientBrush` klasse op basis van een rechthoek, start- en eindkleuren, en een oriëntatiehoek. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Haalt een Blend op of stelt deze in die posities en factoren specificeert die een aangepaste afname voor de gradiënt definiëren. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Haalt een waarde op of stelt deze in die aangeeft of gamma-correctie is ingeschakeld voor deze LinearGradientBrush. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Haalt een ColorBlend op of stelt deze in die een meerkleurige lineaire gradiënt definieert. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Haalt de start- en eindkleuren van de gradiënt op of stelt ze in. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Haalt een rechthoekig gebied op dat de start- en eindpunten van de gradiënt definieert. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Haalt een kopie van Matrix op of stelt deze in die een lokale geometrische transformatie voor deze LinearGradientBrush definieert. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Haalt een WrapMode enumeratie op of stelt deze in die de wrap-modus voor deze LinearGradientBrush aangeeft. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Maakt een exacte kopie van deze LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Geeft alle bronnen vrij die door dit Brush-object worden gebruikt. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Vermenigvuldigt de Matrix die de lokale geometrische transformatie van deze LinearGradientBrush vertegenwoordigt met de opgegeven Matrix door de opgegeven Matrix voor te voegen. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Vermenigvuldigt de Matrix die de lokale geometrische transformatie van deze LinearGradientBrush vertegenwoordigt met de opgegeven Matrix in de opgegeven volgorde. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Reset de Transform-eigenschap naar de identiteit. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Roteert de lokale geometrische transformatie met de opgegeven hoeveelheid. Deze methode plaatst de rotatiematrix vóór de transformatie. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roteert de lokale geometrische transformatie met de opgegeven hoeveelheid in de opgegeven volgorde. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Schaalt de lokale geometrische transformatie met de opgegeven hoeveelheden. Deze methode plaatst de schaalmatrix vóór de transformatie. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Schaalt de lokale geometrische transformatie met de opgegeven hoeveelheden in de opgegeven volgorde. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Creëert een lineair kleurverloop met een middelkleur en een lineaire afname naar één kleur aan beide uiteinden. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Creëert een lineair kleurverloop met een middelkleur en een lineaire afname naar één kleur aan beide uiteinden. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Creëert een gradientafname op basis van een klokvormige curve. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Creëert een gradientafname op basis van een klokvormige curve. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Vertaalt de lokale geometrische transformatie met de opgegeven afmetingen. Deze methode plaatst de translatie vooraan in de transformatie. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Vertaalt de lokale geometrische transformatie met de opgegeven afmetingen in de opgegeven volgorde. |

### Zie ook

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


