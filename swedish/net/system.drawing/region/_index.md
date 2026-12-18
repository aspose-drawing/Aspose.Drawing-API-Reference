---
title: "Klass Region"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Region-klass. Beskriver insidan av en grafisk form bestående av rektanglar och banor. Denna klass kan inte ärvas."
type: docs
weight: 1020
url: /sv/net/system.drawing/region/
---
## Region class

Beskriver insidan av en grafisk form bestående av rektanglar och banor. Denna klass kan inte ärvas.

```csharp
public sealed class Region : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Region](region/#constructor)() | Initierar en ny instans av `Region`-klassen. |
| [Region](region/#constructor_1)(GraphicsPath) | Initierar en ny instans av `Region`-klassen med den angivna GraphicsPath. |
| [Region](region/#constructor_3)(Rectangle) | Initierar en ny instans av `Region`-klassen från den angivna Rectangle-strukturen. |
| [Region](region/#constructor_4)(RectangleF) | Initierar en ny instans av `Region`-klassen från den angivna RectangleF-strukturen. |
| [Region](region/#constructor_2)(RegionData) | Initierar en ny instans av `Region`-klassen från de angivna data. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing/region/clone/)() | Skapar en exakt kopia av denna Region. |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | Uppdaterar denna Region så att den innehåller den del av den angivna GraphicsPath som inte skär över med denna Region. |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | Uppdaterar denna Region så att den innehåller den del av den angivna Rectangle-strukturen som inte skär över med denna Region. |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | Uppdaterar denna Region så att den innehåller den del av den angivna RectangleF-strukturen som inte skär över med denna Region. |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | Uppdaterar denna Region så att den innehåller den del av den angivna Region som inte skär över med denna Region. |
| [Dispose](../../system.drawing/region/dispose/)() | Frigör alla resurser som används av denna Region. |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | Testar om den angivna Region är identisk med denna Region på den angivna ritytan. |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | Uppdaterar denna Region så att den endast innehåller den del av dess inre som inte skär över med den angivna GraphicsPath. |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | Uppdaterar denna Region så att den endast innehåller den del av dess inre som inte skär över med den angivna Rectangle-strukturen. |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | Uppdaterar denna Region så att den endast innehåller den del av dess inre som inte skär över med den angivna RectangleF-strukturen. |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | Uppdaterar denna Region så att den endast innehåller den del av dess inre som inte skär över med den angivna Region. |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Hämtar en RectangleF-struktur som representerar en rektangel som avgränsar denna Region på ritytan för ett Graphics-objekt. |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | Returnerar en RegionData som representerar informationen som beskriver denna Region. |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | Returnerar en array av RectangleF-strukturer som approximerar denna Region efter att den angivna matrisomvandlingen har tillämpats. |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | Uppdaterar denna Region till skärningspunkten med den angivna GraphicsPath. |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | Uppdaterar denna Region till skärningspunkten med den angivna Rectangle-strukturen. |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | Uppdaterar detta Region till skärningsområdet mellan sig själv och den angivna RectangleF-strukturen. |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | Uppdaterar detta Region till skärningsområdet mellan sig själv och den angivna Region. |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | Testar om detta Region har ett tomt inre på den angivna ritytan. |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | Testar om detta Region har ett oändligt inre på den angivna ritytan. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | Testar om den angivna Point-strukturen finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | Testar om den angivna PointF-strukturen finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | Testar om någon del av den angivna Rectangle-strukturen finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | Testar om någon del av den angivna RectangleF-strukturen finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | Testar om den angivna punkten finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | Testar om den angivna Point-strukturen finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | Testar om den angivna PointF-strukturen finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | Testar om någon del av den angivna Rectangle-strukturen finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | Testar om någon del av den angivna RectangleF-strukturen finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | Testar om den angivna punkten finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | Testar om den angivna punkten finns inom detta Region-objekt när den ritas med det angivna Graphics-objektet. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | Testar om någon del av den angivna rektangeln finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | Testar om någon del av den angivna rektangeln finns inom detta Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | Testar om någon del av den angivna rektangeln finns inom detta Region när den ritas med den angivna Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | Testar om någon del av den angivna rektangeln finns inom detta Region när den ritas med den angivna Graphics. |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | Initierar detta Region till ett tomt inre. |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | Initierar detta Region-objekt till ett oändligt inre. |
| [Transform](../../system.drawing/region/transform/)(Matrix) | Transformerar detta Region med den angivna Matrix. |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | Förskjuter koordinaterna för detta Region med det angivna beloppet. |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | Förskjuter koordinaterna för detta Region med det angivna beloppet. |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | Uppdaterar detta Region till unionen av sig själv och den angivna GraphicsPath. |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | Uppdaterar detta Region till unionen av sig själv och den angivna Rectangle-strukturen. |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | Uppdaterar detta Region till unionen av sig själv och den angivna RectangleF-strukturen. |
| [Union](../../system.drawing/region/union/#union_3)(Region) | Uppdaterar detta Region till unionen av sig själv och den angivna Region. |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | Uppdaterar detta Region till unionen minus skärningen av sig själv med den angivna GraphicsPath. |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | Uppdaterar detta Region till unionen minus skärningen av sig själv med den angivna Rectangle-strukturen. |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | Uppdaterar detta Region till unionen minus skärningen av sig själv med den angivna RectangleF-strukturen. |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | Uppdaterar detta Region till unionen minus skärningen av sig själv med den angivna Region. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


