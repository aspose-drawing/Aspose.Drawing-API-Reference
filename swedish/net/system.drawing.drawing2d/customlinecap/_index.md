---
title: "Klass CustomLineCap"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Drawing2D.CustomLineCap-klass. Inkapslar en anpassad användardefinierad linjekap."
type: docs
weight: 200
url: /sv/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Inkapslar en anpassad användardefinierad linjekap.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Initierar en ny instans av `CustomLineCap`-klassen med den angivna konturen och fyllningen. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Initierar en ny instans av `CustomLineCap`-klassen från den angivna befintliga LineCap‑enumerationen med den angivna konturen och fyllningen. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Initierar en ny instans av `CustomLineCap`-klassen från den angivna befintliga LineCap‑enumerationen med den angivna konturen, fyllningen och insättningen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Hämtar eller anger LineCap‑enumerationen som denna CustomLineCap är baserad på. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Hämtar eller anger avståndet mellan kappen och linjen. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Hämtar eller anger LineJoin‑enumerationen som bestämmer hur linjer som utgör detta CustomLineCap‑objekt sammanfogas. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Hämtar eller anger mängden som detta CustomLineCap‑klassobjekt ska skalas med avseende på bredden av Pen‑objektet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Skapar en exakt kopia av detta CustomLineCap. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Frigör alla resurser som används av detta CustomLineCap‑objekt. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Hämtar de kapslar som används för att starta och avsluta linjer som utgör denna anpassade kapsel. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Ställer in de kapslar som används för att starta och avsluta linjer som utgör denna anpassade kapsel. |

### Se även

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


