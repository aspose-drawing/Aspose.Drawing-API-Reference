---
title: "Class GraphicsPath"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Drawing2D.GraphicsPath class. Vertegenwoordigt een reeks verbonden lijnen en curven"
type: docs
weight: 230
url: /nl/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Stelt een reeks verbonden lijnen en krommen voor.

```csharp
public class GraphicsPath : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Initialiseert een nieuw exemplaar van de GraphicsPath‑klasse met een FillMode‑waarde van Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Initialiseert een nieuw exemplaar van de `GraphicsPath`‑klasse met de opgegeven FillMode‑enumeratie. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Initialiseert een nieuw exemplaar van de `GraphicsPath`‑klasse met de opgegeven [`PathPointType`](../pathpointtype/) en PointF‑arrays. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Initialiseert een nieuw exemplaar van de `GraphicsPath`‑klasse met de opgegeven [`PathPointType`](../pathpointtype/) en Point‑arrays. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Initialiseert een nieuw exemplaar van de `GraphicsPath`‑klasse met de opgegeven PathPointType‑ en PointF‑arrays en met het opgegeven FillMode‑enumeratie‑element.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Initialiseert een nieuw exemplaar van de `GraphicsPath`‑klasse met de opgegeven PathPointType‑ en Point‑arrays en met het opgegeven FillMode‑enumeratie‑element.. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Haalt een FillMode‑enumeratie op of stelt deze in die bepaalt hoe de binnenkanten van vormen in deze GraphicsPath worden gevuld. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Haalt een PathData op die arrays van punten en types voor deze GraphicsPath omvat. |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Haalt de punten in het pad op. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Haalt de types van de overeenkomstige punten in de PathPoints‑array op. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Haalt het aantal elementen in de PathPoints‑ of de PathTypes‑array op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Voegt een elliptische boog toe aan de huidige figuur. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Voegt een elliptische boog toe aan de huidige figuur. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Voegt een kubieke Bézier‑curve toe aan de huidige figuur. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Voegt een kubieke Bézier‑curve toe aan de huidige figuur. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Voegt een reeks verbonden kubieke Bézier‑curves toe aan de huidige figuur. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Voegt een reeks verbonden kubieke Bézier‑curves toe aan de huidige figuur. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Voegt een gesloten curve toe aan dit pad. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Voegt een gesloten curve toe aan dit pad. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Voegt een spline‑curve toe aan de huidige figuur. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Voegt een spline‑curve toe aan de huidige figuur. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Voegt een spline‑curve toe aan de huidige figuur. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Voegt een spline‑curve toe aan de huidige figuur. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Voegt een ellips toe aan het huidige pad. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Voegt een ellips toe aan het huidige pad. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Voegt een lijnsegment toe aan deze GraphicsPath. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Voegt een lijnsegment toe aan deze GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Voegt een reeks verbonden lijnsegmenten toe aan het einde van deze GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Voegt een reeks verbonden lijnsegmenten toe aan het einde van deze GraphicsPath. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Voegt de opgegeven GraphicsPath toe aan dit pad. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Voegt de omtrek van een taartvorm toe aan dit pad. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Voegt de omtrek van een taartvorm toe aan dit pad. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Voegt een veelhoek toe aan dit pad. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Voegt een veelhoek toe aan dit pad. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Voegt een rechthoek toe aan dit pad. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Voegt een rechthoek toe aan dit pad. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Voegt een reeks rechthoeken toe aan dit pad. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Voegt een reeks rechthoeken toe aan dit pad. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Voegt een tekstreeks toe aan dit pad. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Voegt een tekstreeks toe aan dit pad. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Voegt een tekstreeks toe aan dit pad. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Voegt een tekstreeks toe aan dit pad. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Maak een kopie van het huidige padobject. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Sluit alle open figuren in dit pad en start een nieuwe figuur. Het sluit elke open figuur door een lijn te verbinden van het eindpunt naar het startpunt. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Sluit de huidige figuur en start een nieuwe figuur. Als de huidige figuur een reeks verbonden lijnen en krommen bevat, sluit de methode de lus door een lijn te verbinden van het eindpunt naar het startpunt. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Geeft alle bronnen vrij die door deze `GraphicsPath` worden gebruikt. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Converteert elke kromme in dit pad naar een reeks verbonden lijnsegmenten. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Past de opgegeven transformatie toe en converteert vervolgens elke kromme in deze `GraphicsPath`. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Converteert elke kromme in deze `GraphicsPath` naar een reeks verbonden lijnsegmenten. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Retourneert een rechthoek die dit `GraphicsPath` omsluit. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Retourneert een rechthoek die dit `GraphicsPath` omsluit wanneer dit pad wordt getransformeerd door de opgegeven Matrix. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Retourneert een rechthoek die dit `GraphicsPath` omsluit wanneer het huidige pad wordt getransformeerd door de opgegeven Matrix en getekend met de opgegeven Pen. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Haalt het laatste punt op in de `PathPoints`-array van dit `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Geeft aan of het opgegeven punt zich binnen (onder) de omtrek van dit `GraphicsPath` bevindt wanneer het wordt getekend met de opgegeven `Pen`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt, met gebruik van de opgegeven `Graphics`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt, met gebruik van de opgegeven `Graphics`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt, met gebruik van de opgegeven `Graphics`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Geeft aan of het opgegeven punt zich binnen dit `GraphicsPath` bevindt, met gebruik van de opgegeven `Graphics`. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Leegt de [`PathPoints`](./pathpoints/) en [`PathTypes`](./pathtypes/) arrays en stelt de [`FillMode`](../fillmode/) in op Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Keert de volgorde van punten in de [`PathPoints`](./pathpoints/) array van dit `GraphicsPath` om. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Stelt een markering in op dit `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Start een nieuwe figuur zonder de huidige figuur te sluiten. Alle daaropvolgende punten die aan het pad worden toegevoegd, worden aan deze nieuwe figuur toegevoegd. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Past een transformatie‑matrix toe op dit `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Past een warp‑transformatie toe, gedefinieerd door een rechthoek en een parallellogram, op dit `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Past een warp‑transformatie toe, gedefinieerd door een rechthoek en een parallellogram, op dit `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Past een warp‑transformatie toe, gedefinieerd door een rechthoek en een parallellogram, op dit `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Past een warp‑transformatie toe, gedefinieerd door een rechthoek en een parallellogram, op dit `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Voegt een extra omtrek toe aan het pad. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Voegt een extra omtrek toe aan het `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Vervangt dit `GraphicsPath` door krommen die het gebied omsluiten dat wordt gevuld wanneer dit pad wordt getekend met de opgegeven pen. |

### Zie ook

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


