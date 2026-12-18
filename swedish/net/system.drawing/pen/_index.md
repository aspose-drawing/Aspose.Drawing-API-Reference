---
title: "Klass Pen"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Pen-klass. Definierar ett objekt som används för att rita linjer och kurvor."
type: docs
weight: 880
url: /sv/net/system.drawing/pen/
---
## Pen class

Definierar ett objekt som används för att rita linjer och kurvor.

```csharp
public class Pen : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Initierar en ny instans av `Pen`-klassen med den angivna penseln. |
| [Pen](pen/#constructor_2)(Color) | Initierar en ny instans av `Pen`-klassen med den angivna färgen. |
| [Pen](pen/#constructor_1)(Brush, float) | Initierar en ny instans av Pen-klassen med den angivna penseln och bredden. |
| [Pen](pen/#constructor_3)(Color, float) | Initierar en ny instans av Pen-klassen med de angivna färg- och breddegenskaperna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Hämtar eller anger justeringen för denna Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Hämtar eller anger penseln som bestämmer attributen för denna Pen. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Hämtar eller anger färgen på denna Pen. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Hämtar eller anger en array av värden som specificerar en sammansatt penna. En sammansatt penna ritar en sammansatt linje bestående av parallella linjer och mellanrum. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Hämtar eller anger en anpassad ändkappa som ska användas i slutet av linjer som ritas med denna Pen. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Hämtar eller anger en anpassad startkappa som ska användas i början av linjer som ritas med denna Pen. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Hämtar eller anger kapstilen som används i slutet av strecken som utgör streckade linjer som ritas med denna Pen. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Hämtar eller anger avståndet från början av en linje till början av ett streckmönster. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Hämtar eller anger en matris av anpassade streck och mellanslag. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Hämtar eller anger stilen som används för streckade linjer som ritas med denna Pen. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Hämtar eller anger kapstilen som används i slutet av linjer som ritas med denna Pen. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Hämtar eller anger sammanfogningsstilen för ändarna på två på varandra följande linjer som ritas med denna Pen. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Hämtar eller anger gränsen för tjockleken på sammanfogningen i ett fasat hörn. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Hämtar stilen på linjer som ritas med denna Pen. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Hämtar eller anger kapstilen som används i början av linjer som ritas med denna Pen. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Hämtar eller anger en kopia av den geometriska transformationen för denna Pen. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Hämtar eller anger bredden på denna Pen, i enheter av Graphics-objektet som används för ritning. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Skapar en exakt kopia av denna Pen. |
| [Dispose](../../system.drawing/pen/dispose/)() | Frigör alla resurser som används av denna Pen. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar transformationsmatrisen för denna Pen med den angivna Matrix. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar transformationsmatrisen för denna Pen med den angivna Matrix i den angivna ordningen. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Återställer den geometriska transformationsmatrisen för denna Pen till identitet. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Roterar den lokala geometriska transformationen med den angivna vinkeln. Denna metod lägger rotationen först i transformationen. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roterar den lokala geometriska transformationen med den angivna vinkeln i den angivna ordningen. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Skalar den lokala geometriska transformationen med de angivna faktorerna. Denna metod lägger skalningsmatrisen först i transformationen. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skalar den lokala geometriska transformationen med de angivna faktorerna i den angivna ordningen. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Anger värdena som bestämmer kapstilen som används för att avsluta linjer ritade av detta `Pen`. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Förflyttar den lokala geometriska transformationen med de angivna dimensionerna. Denna metod lägger förflyttningen först i transformationen. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Förflyttar den lokala geometriska transformationen med de angivna dimensionerna i den angivna ordningen. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


