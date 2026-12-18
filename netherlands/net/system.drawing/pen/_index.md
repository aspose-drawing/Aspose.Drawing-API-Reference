---
title: "Klasse Pen"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Pen class. Definieert een object dat wordt gebruikt om lijnen en krommen te tekenen"
type: docs
weight: 880
url: /nl/net/system.drawing/pen/
---
## Pen class

Definieert een object dat wordt gebruikt om lijnen en krommen te tekenen.

```csharp
public class Pen : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Initialiseert een nieuw exemplaar van de `Pen`‑klasse met de opgegeven Brush. |
| [Pen](pen/#constructor_2)(Color) | Initialiseert een nieuw exemplaar van de `Pen`‑klasse met de opgegeven Color. |
| [Pen](pen/#constructor_1)(Brush, float) | Initialiseert een nieuw exemplaar van de Pen‑klasse met de opgegeven Brush en Width. |
| [Pen](pen/#constructor_3)(Color, float) | Initialiseert een nieuw exemplaar van de Pen‑klasse met de opgegeven Color‑ en Width‑eigenschappen. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Haalt op of stelt de uitlijning in voor deze Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Haalt op of stelt de Brush in die de attributen van deze Pen bepaalt. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Haalt op of stelt de kleur van deze Pen in. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Haalt op of stelt een array van waarden in die een samengestelde pen specificeert. Een samengestelde pen tekent een samengestelde lijn bestaande uit parallelle lijnen en spaties. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Haalt op of stelt een aangepaste cap in die wordt gebruikt aan het einde van lijnen die met deze Pen zijn getekend. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Haalt op of stelt een aangepaste cap in die wordt gebruikt aan het begin van lijnen die met deze Pen zijn getekend. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Haalt op of stelt de cap‑stijl in die wordt gebruikt aan het einde van de streepjes die de gestreepte lijnen vormen die met deze Pen zijn getekend. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Haalt op of stelt de afstand in van het begin van een lijn tot het begin van een streepjespatroon. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Haalt op of stelt een array van aangepaste streepjes en spaties in. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Haalt de stijl op of stelt deze in die wordt gebruikt voor gestippelde lijnen die met deze Pen worden getekend. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Haalt de cap-stijl op of stelt deze in die wordt gebruikt aan het einde van lijnen die met deze Pen worden getekend. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Haalt de verbindingsstijl op of stelt deze in voor de uiteinden van twee opeenvolgende lijnen die met deze Pen worden getekend. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Haalt de limiet op of stelt deze in voor de dikte van de verbinding op een afgeschuinde hoek. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Haalt de stijl op van lijnen die met deze Pen worden getekend. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Haalt de cap-stijl op of stelt deze in die wordt gebruikt aan het begin van lijnen die met deze Pen worden getekend. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Haalt een kopie op of stelt deze in van de geometrische transformatie voor deze Pen. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Haalt de breedte op of stelt deze in van deze Pen, in eenheden van het Graphics-object dat wordt gebruikt voor tekenen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Maakt een exacte kopie van deze Pen. |
| [Dispose](../../system.drawing/pen/dispose/)() | Geeft alle bronnen vrij die door deze Pen worden gebruikt. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Vermenigvuldigt de transformatie-matrix voor deze Pen met de opgegeven Matrix. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Vermenigvuldigt de transformatie-matrix voor deze Pen met de opgegeven Matrix in de opgegeven volgorde. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Reset de geometrische transformatie-matrix voor deze Pen naar de identiteit. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Roteert de lokale geometrische transformatie met de opgegeven hoek. Deze methode plaatst de rotatie vóór de transformatie. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roteert de lokale geometrische transformatie met de opgegeven hoek in de opgegeven volgorde. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Schaalt de lokale geometrische transformatie met de opgegeven factoren. Deze methode plaatst de schaalmatrix vóór de transformatie. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Schaalt de lokale geometrische transformatie met de opgegeven factoren in de opgegeven volgorde. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Stelt de waarden in die de stijl van de cap bepalen die wordt gebruikt om lijnen die door deze `Pen` worden getekend te beëindigen. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Verschuift de lokale geometrische transformatie met de opgegeven afmetingen. Deze methode plaatst de translatie vóór de transformatie. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Verschuift de lokale geometrische transformatie met de opgegeven afmetingen in de opgegeven volgorde. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


