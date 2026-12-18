---
title: "Klass GraphicsPath"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Drawing2D.GraphicsPath-klass. Representerar en serie av sammanhängande linjer och kurvor."
type: docs
weight: 260
url: /sv/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Representerar en serie av sammanhängande linjer och kurvor.

```csharp
public class GraphicsPath : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Initierar en ny instans av GraphicsPath-klassen med ett FillMode-värde på Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Initierar en ny instans av `GraphicsPath`-klassen med den angivna FillMode-uppräkningen. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Initierar en ny instans av `GraphicsPath`-klassen med de angivna [`PathPointType`](../pathpointtype/) och PointF-arrayerna. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Initierar en ny instans av `GraphicsPath`-klassen med de angivna [`PathPointType`](../pathpointtype/) och Point-arrayerna. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Initierar en ny instans av `GraphicsPath`-klassen med den angivna PathPointType och PointF-arrayerna samt med det angivna FillMode-uppräkningselementet.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Initierar en ny instans av `GraphicsPath`-klassen med den angivna PathPointType och Point-arrayerna samt med det angivna FillMode-uppräkningselementet.. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Hämtar eller anger en FillMode-uppräkning som bestämmer hur insidan av former i detta GraphicsPath fylls. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | Hämtar en PathData som kapslar in arrayer av punkter och typer för detta GraphicsPath. |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Hämtar punkterna i banan. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Hämtar typerna för de motsvarande punkterna i PathPoints-arrayen. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | Hämtar antalet element i PathPoints- eller PathTypes-arrayen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | Lägger till en elliptisk båge till den aktuella figuren. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | Lägger till en elliptisk båge till den aktuella figuren. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | Lägger till en kubisk Bézier-kurva till den aktuella figuren. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | Lägger till en kubisk Bézier-kurva till den aktuella figuren. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Lägger till en sekvens av sammanhängande kubiska Bézier-kurvor till den aktuella figuren. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Lägger till en sekvens av sammanhängande kubiska Bézier-kurvor till den aktuella figuren. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Lägger till en sluten kurva till denna bana. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Lägger till en sluten kurva till denna bana. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Lägger till en spline-kurva till den aktuella figuren. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Lägger till en spline-kurva till den aktuella figuren. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Lägger till en spline-kurva till den aktuella figuren. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Lägger till en spline-kurva till den aktuella figuren. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | Lägger till en ellips till den aktuella banan. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | Lägger till en ellips till den aktuella banan. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | Lägger till ett linjesegment till detta `GraphicsPath`. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | Lägger till ett linjesegment till detta `GraphicsPath`. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Lägger till en serie av sammanhängande linjesegment i slutet av detta `GraphicsPath`. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Lägger till en serie av sammanhängande linjesegment i slutet av detta `GraphicsPath`. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Lägger till det angivna `GraphicsPath` till denna bana. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | Lägger till konturen av en pajform till denna bana. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | Lägger till konturen av en pajform till denna bana. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Lägger till en polygon till denna bana. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Lägger till en polygon till denna bana. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Lägger till en rektangel till denna bana. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Lägger till en rektangel till denna bana. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Lägger till en serie av rektanglar till denna bana. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Lägger till en serie av rektanglar till denna bana. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Lägger till en textsträng till denna bana. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Lägger till en textsträng till denna bana. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Lägger till en textsträng till denna bana. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Lägger till en textsträng till denna bana. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | Skapa en kopia av det aktuella banaobjektet. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | Stänger alla öppna figurer i denna bana och startar en ny figur. Den stänger varje öppen figur genom att ansluta en linje från dess slutpunkt till dess startpunkt. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | Stänger den aktuella figuren och startar en ny figur. Om den aktuella figuren innehåller en sekvens av sammanhängande linjer och kurvor, stänger metoden loopen genom att ansluta en linje från slutpunkten till startpunkten. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | Frigör alla resurser som används av detta `GraphicsPath`. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | Konverterar varje kurva i denna bana till en sekvens av sammanhängande linjesegment. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Tillämpar den angivna transformen och konverterar sedan varje kurva i detta `GraphicsPath`. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Konverterar varje kurva i detta `GraphicsPath` till en sekvens av sammanhängande linjesegment. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Returnerar en rektangel som omger detta `GraphicsPath`. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Returnerar en rektangel som omger detta `GraphicsPath` när denna bana transformeras med den angivna `Matrix`. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Returnerar en rektangel som omger detta `GraphicsPath` när den aktuella banan transformeras med den angivna `Matrix` och ritas med den angivna `Pen`. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | Hämtar den sista punkten i `PathPoints`-arrayen för detta `GraphicsPath`. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Indikerar om den angivna punkten finns inom (under) konturen av detta `GraphicsPath` när den ritas med den angivna `Pen`. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | Anger om den angivna punkten finns inom denna GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | Anger om den angivna punkten finns inom denna GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | Anger om den angivna punkten finns inom denna GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | Anger om den angivna punkten finns inom denna GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | Anger om den angivna punkten finns inom denna GraphicsPath, med den angivna Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | Anger om den angivna punkten finns inom denna GraphicsPath, med den angivna Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | Anger om den angivna punkten finns inom denna GraphicsPath, med den angivna Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | Anger om den angivna punkten finns inom denna GraphicsPath, med den angivna Graphics. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | Tömmer [`PathPoints`](./pathpoints/) och [`PathTypes`](./pathtypes/) arrayerna och sätter [`FillMode`](../fillmode/) till Alternate. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | Vänder ordningen på punkterna i [`PathPoints`](./pathpoints/) arrayen för denna `GraphicsPath`. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | Sätter en markör på denna `GraphicsPath`. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | Startar en ny figur utan att stänga den aktuella figuren. Alla efterföljande punkter som läggs till i sökvägen läggs till i denna nya figur. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | Tillämpar en transformmatris på denna GraphicsPath. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Tillämpar en warp‑transform, definierad av en rektangel och ett parallellogram, på denna `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Tillämpar en warp‑transform, definierad av en rektangel och ett parallellogram, på denna `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Tillämpar en warp‑transform, definierad av en rektangel och ett parallellogram, på denna `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Tillämpar en warp‑transform, definierad av en rektangel och ett parallellogram, på denna `GraphicsPath`. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Lägger till en extra kontur till sökvägen. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Lägger till en extra kontur till GraphicsPath. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Ersätter denna GraphicsPath med kurvor som omsluter området som fylls när denna sökväg ritas med den angivna pennan. |

### Se även

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


