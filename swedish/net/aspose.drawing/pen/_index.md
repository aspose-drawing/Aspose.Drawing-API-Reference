---
title: "Klass Pen"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Pen-klass. Definierar ett objekt som används för att rita linjer och kurvor"
type: docs
weight: 880
url: /sv/net/aspose.drawing/pen/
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
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | Hämtar eller anger justeringen för denna Pen. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | Hämtar eller anger penseln som bestämmer attributen för denna Pen. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | Hämtar eller anger färgen på denna Pen. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | Hämtar eller anger en array av värden som specificerar en sammansatt penna. En sammansatt penna ritar en sammansatt linje bestående av parallella linjer och mellanrum. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | Hämtar eller anger en anpassad ändkappa som ska användas i slutet av linjer som ritas med denna Pen. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | Hämtar eller anger en anpassad startkappa som ska användas i början av linjer som ritas med denna Pen. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | Hämtar eller anger kapstilen som används i slutet av strecken som utgör streckade linjer som ritas med denna Pen. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | Hämtar eller anger avståndet från början av en linje till början av ett streckmönster. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | Hämtar eller anger en matris av anpassade streck och mellanslag. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | Hämtar eller anger stilen som används för streckade linjer som ritas med denna Pen. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | Hämtar eller anger kapstilen som används i slutet av linjer som ritas med denna Pen. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | Hämtar eller anger sammanfogningsstilen för ändarna på två på varandra följande linjer som ritas med denna Pen. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | Hämtar eller anger gränsen för tjockleken på sammanfogningen i ett fasat hörn. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | Hämtar stilen på linjer som ritas med denna Pen. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | Hämtar eller anger kapstilen som används i början av linjer som ritas med denna Pen. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | Hämtar eller anger en kopia av den geometriska transformationen för denna Pen. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | Hämtar eller anger bredden på denna Pen, i enheter av Graphics-objektet som används för ritning. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | Skapar en exakt kopia av denna Pen. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | Frigör alla resurser som används av denna Pen. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar transformationsmatrisen för denna Pen med den angivna Matrix. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar transformationsmatrisen för denna Pen med den angivna Matrix i den angivna ordningen. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | Återställer den geometriska transformationsmatrisen för denna Pen till identitet. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | Roterar den lokala geometriska transformationen med den angivna vinkeln. Denna metod lägger rotationen först i transformationen. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roterar den lokala geometriska transformationen med den angivna vinkeln i den angivna ordningen. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | Skalar den lokala geometriska transformationen med de angivna faktorerna. Denna metod lägger skalningsmatrisen först i transformationen. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skalar den lokala geometriska transformationen med de angivna faktorerna i den angivna ordningen. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Anger värdena som bestämmer kapstilen som används för att avsluta linjer ritade av detta `Pen`. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | Förflyttar den lokala geometriska transformationen med de angivna dimensionerna. Denna metod lägger förflyttningen först i transformationen. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Förflyttar den lokala geometriska transformationen med de angivna dimensionerna i den angivna ordningen. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


