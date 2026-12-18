---
title: "Klasse PathGradientBrush"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Drawing2D.PathGradientBrush class. Omvat een Brush-object dat het interieur van een GraphicsPath-object vult met een verloop. Deze klasse kan niet worden geërfd."
type: docs
weight: 390
url: /nl/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Omvat een Brush‑object dat het interieur van een GraphicsPath‑object vult met een gradient. Deze klasse kan niet worden geërfd.

```csharp
public sealed class PathGradientBrush : Brush
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Initialiseert een nieuw exemplaar van de `PathGradientBrush` class met het opgegeven pad. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Initialiseert een nieuw exemplaar van de `PathGradientBrush` class met de opgegeven punten. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Initialiseert een nieuw exemplaar van de `PathGradientBrush` class met de opgegeven punten. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Initialiseert een nieuw exemplaar van de `PathGradientBrush` class met de opgegeven punten en wrap-modus. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Initialiseert een nieuw exemplaar van de `PathGradientBrush` class met de opgegeven punten en wrap-modus. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Haalt een Blend op of stelt deze in die posities en factoren specificeert die een aangepaste afname voor de gradiënt definiëren. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Haalt of stelt de kleur in het midden van de padverloop in. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Haalt of stelt het middelpunt van de padverloop in. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Haalt of stelt het focuspunt voor de verloopafname in. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Haalt een ColorBlend op of stelt deze in die een meerkleurige lineaire gradiënt definieert. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Haalt een begrenzende rechthoek op voor deze PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Haalt op of stelt een array van kleuren in die overeenkomen met de punten in het pad dat deze PathGradientBrush vult. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Haalt op of stelt een kopie van de Matrix in die een lokale geometrische transformatie definieert voor deze PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Haalt op of stelt een WrapMode in die de wrap-modus voor deze PathGradientBrush aangeeft. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | Maakt een exacte kopie van deze PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Geeft alle bronnen vrij die door dit Brush-object worden gebruikt. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Werk de transformatie‑matrix van de penseel bij met het product van de transformatie‑matrix van de penseel vermenigvuldigd met een andere matrix. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Werk de transformatie‑matrix van de penseel bij met het product van de transformatie‑matrix van de penseel vermenigvuldigd met een andere matrix. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | Reset de Transform-eigenschap naar de identiteit. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Roteert de lokale geometrische transformatie met de opgegeven hoeveelheid. Deze methode plaatst de rotatiematrix vóór de transformatie. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roteert de lokale geometrische transformatie met de opgegeven hoeveelheid in de opgegeven volgorde. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Schaalt de lokale geometrische transformatie met de opgegeven hoeveelheden. Deze methode plaatst de schaalmatrix vóór de transformatie. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Schaalt de lokale geometrische transformatie met de opgegeven hoeveelheden in de opgegeven volgorde. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Maakt een verloop met een centrale kleur en een lineaire afname naar één omringende kleur. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Maakt een verloop met een centrale kleur en een lineaire afname naar elke omringende kleur. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Maakt een verlooppenseel dat de kleur verandert, beginnend vanaf het midden van het pad naar de grens van het pad. De overgang van de ene kleur naar de andere is gebaseerd op een klokvormige curve. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Maakt een verlooppenseel dat de kleur verandert, beginnend vanaf het midden van het pad naar de grens van het pad. De overgang van de ene kleur naar de andere is gebaseerd op een klokvormige curve. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Past de opgegeven translatie toe op de lokale geometrische transformatie. Deze methode plaatst de translatie vóór de transformatie. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Past de opgegeven translatie toe op de lokale geometrische transformatie in de opgegeven volgorde. |

### Zie ook

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


