---
title: "Klasse TextureBrush"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.TextureBrush klasse. Elke eigenschap van de TextureBrush‑klasse is een Brush‑object dat een afbeelding gebruikt om het binnenste van een vorm te vullen. Deze klasse kan niet worden geërfd."
type: docs
weight: 1210
url: /nl/net/system.drawing/texturebrush/
---
## TextureBrush class

Elke eigenschap van de TextureBrush class is een Brush-object dat een afbeelding gebruikt om het interieur van een vorm te vullen. Deze class kan niet worden geërfd.

```csharp
public sealed class TextureBrush : Brush
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Initialiseert een nieuw exemplaar van de `TextureBrush`‑klasse dat de opgegeven afbeelding gebruikt. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Initialiseert een nieuw exemplaar van de `TextureBrush`‑klasse dat de opgegeven afbeelding en begrenzende rechthoek gebruikt. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Initialiseert een nieuw exemplaar van de `TextureBrush`‑klasse dat de opgegeven afbeelding en wrap‑modus gebruikt. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Initialiseert een nieuw exemplaar van de `TextureBrush`‑klasse dat de opgegeven afbeelding, begrenzende rechthoek en afbeeldingseigenschappen gebruikt. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Initialiseert een nieuw exemplaar van de `TextureBrush`‑klasse dat de opgegeven afbeelding, wrap‑modus en begrenzende rechthoek gebruikt. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Image](../../system.drawing/texturebrush/image/) { get; } | Haalt het Image‑object op dat aan dit TextureBrush‑object is gekoppeld. |
| [Transform](../../system.drawing/texturebrush/transform/) { get; set; } | Haalt een kopie van het Matrix‑object op of stelt deze in, die een lokale geometrische transformatie definieert voor de afbeelding die aan dit TextureBrush‑object is gekoppeld. |
| [WrapMode](../../system.drawing/texturebrush/wrapmode/) { get; set; } | Haalt een WrapMode‑enumeratie op of stelt deze in, die de wrap‑modus voor dit TextureBrush‑object aangeeft. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../system.drawing/texturebrush/clone/)() | Maakt een exacte kopie van dit TextureBrush‑object. |
| [Dispose](../../system.drawing/brush/dispose/)() | Geeft alle bronnen vrij die door dit Brush-object worden gebruikt. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Vermenigvuldigt het Matrix-object dat de lokale geometrische transformatie van dit TextureBrush-object vertegenwoordigt met het opgegeven Matrix-object door het opgegeven Matrix-object voor te voegen. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Vermenigvuldigt het Matrix-object dat de lokale geometrische transformatie van dit TextureBrush-object vertegenwoordigt met het opgegeven Matrix-object in de opgegeven volgorde. |
| [ResetTransform](../../system.drawing/texturebrush/resettransform/)() | Stelt de Transform-eigenschap van dit TextureBrush-object in op de identiteit. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Roteert de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven hoeveelheid. Deze methode voegt de rotatie voor de transformatie toe. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roteert de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven hoeveelheid in de opgegeven volgorde. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Schaalt de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven hoeveelheden. Deze methode voegt de schaalmatrix voor de transformatie toe. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Schaalt de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven hoeveelheden in de opgegeven volgorde. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Verschuift de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven afmetingen. Deze methode voegt de translatie voor de transformatie toe. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Verschuift de lokale geometrische transformatie van dit TextureBrush-object met de opgegeven afmetingen in de opgegeven volgorde. |

### Zie ook

* class [Brush](../brush/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


