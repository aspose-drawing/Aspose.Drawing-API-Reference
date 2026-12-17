---
title: "Klasse GraphicsPath"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.GraphicsPath-Klasse. Stellt eine Reihe von verbundenen Linien und Kurven dar"
type: docs
weight: 230
url: /de/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Stellt eine Reihe von verbundenen Linien und Kurven dar.

```csharp
public class GraphicsPath : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Initialisiert eine neue Instanz der GraphicsPath-Klasse mit einem FillMode-Wert von Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Initialisiert eine neue Instanz der `GraphicsPath`-Klasse mit der angegebenen FillMode-Aufzählung. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Initialisiert eine neue Instanz der `GraphicsPath`-Klasse mit dem angegebenen [`PathPointType`](../pathpointtype/) und PointF-Arrays. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Initialisiert eine neue Instanz der `GraphicsPath`-Klasse mit dem angegebenen [`PathPointType`](../pathpointtype/) und Point-Arrays. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Initialisiert eine neue Instanz der `GraphicsPath`-Klasse mit dem angegebenen PathPointType und PointF-Arrays sowie dem angegebenen FillMode-Aufzählungselement. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Initialisiert eine neue Instanz der `GraphicsPath`-Klasse mit dem angegebenen PathPointType und Point-Arrays sowie dem angegebenen FillMode-Aufzählungselement. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Liest oder setzt eine FillMode-Aufzählung, die bestimmt, wie die Innenbereiche von Formen in diesem GraphicsPath gefüllt werden. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Liest ein PathData, das Arrays von Punkten und Typen für dieses GraphicsPath kapselt. |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Liest die Punkte im Pfad. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Liest die Typen der entsprechenden Punkte im PathPoints-Array. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Liest die Anzahl der Elemente im PathPoints- oder PathTypes-Array. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Fügt einen elliptischen Bogen zur aktuellen Figur hinzu. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Fügt einen elliptischen Bogen zur aktuellen Figur hinzu. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Fügt der aktuellen Figur eine kubische Bézier-Kurve hinzu. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Fügt der aktuellen Figur eine kubische Bézier-Kurve hinzu. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Fügt der aktuellen Figur eine Sequenz verbundener kubischer Bézier-Kurven hinzu. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Fügt der aktuellen Figur eine Sequenz verbundener kubischer Bézier-Kurven hinzu. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Fügt diesem Pfad eine geschlossene Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Fügt diesem Pfad eine geschlossene Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Fügt der aktuellen Figur eine Spline-Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Fügt der aktuellen Figur eine Spline-Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Fügt der aktuellen Figur eine Spline-Kurve hinzu. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Fügt der aktuellen Figur eine Spline-Kurve hinzu. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Fügt dem aktuellen Pfad eine Ellipse hinzu. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Fügt dem aktuellen Pfad eine Ellipse hinzu. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Fügt diesem GraphicsPath ein Liniensegment hinzu. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Fügt diesem GraphicsPath ein Liniensegment hinzu. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Fügt am Ende dieses GraphicsPath eine Reihe verbundener Liniensegmente hinzu. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Fügt am Ende dieses GraphicsPath eine Reihe verbundener Liniensegmente hinzu. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Fügt den angegebenen GraphicsPath zu diesem Pfad hinzu. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Fügt die Kontur einer Kuchenform zu diesem Pfad hinzu. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Fügt die Kontur einer Kuchenform zu diesem Pfad hinzu. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Fügt ein Polygon zu diesem Pfad hinzu. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Fügt ein Polygon zu diesem Pfad hinzu. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Fügt ein Rechteck zu diesem Pfad hinzu. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Fügt ein Rechteck zu diesem Pfad hinzu. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Fügt eine Reihe von Rechtecken zu diesem Pfad hinzu. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Fügt eine Reihe von Rechtecken zu diesem Pfad hinzu. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Fügt eine Textzeichenfolge zu diesem Pfad hinzu. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Fügt eine Textzeichenfolge zu diesem Pfad hinzu. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Fügt eine Textzeichenfolge zu diesem Pfad hinzu. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Fügt eine Textzeichenfolge zu diesem Pfad hinzu. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Erstelle eine Kopie des aktuellen Pfadobjekts. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Schließt alle offenen Figuren in diesem Pfad und startet eine neue Figur. Jede offene Figur wird geschlossen, indem eine Linie vom Endpunkt zum Startpunkt verbunden wird. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Schließt die aktuelle Figur und startet eine neue Figur. Wenn die aktuelle Figur eine Sequenz verbundener Linien und Kurven enthält, schließt die Methode die Schleife, indem sie eine Linie vom Endpunkt zum Startpunkt verbindet. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Gibt alle von diesem GraphicsPath verwendeten Ressourcen frei. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Konvertiert jede Kurve in diesem Pfad in eine Sequenz verbundener Liniensegmente. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Wendet die angegebene Transformation an und konvertiert dann jede Kurve in diesem GraphicsPath. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Konvertiert jede Kurve in diesem GraphicsPath in eine Sequenz verbundener Liniensegmente. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt, wenn dieser Pfad durch die angegebene Matrix transformiert wird. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt, wenn der aktuelle Pfad durch die angegebene Matrix transformiert und mit dem angegebenen Pen gezeichnet wird. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Ermittelt den letzten Punkt im PathPoints-Array dieses `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Gibt an, ob der angegebene Punkt innerhalb (unter) der Kontur dieses GraphicsPath liegt, wenn er mit dem angegebenen Pen gezeichnet wird. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt, wobei die angegebenen Graphics verwendet werden. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt, wobei die angegebenen Graphics verwendet werden. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt, wobei die angegebenen Graphics verwendet werden. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Gibt an, ob der angegebene Punkt innerhalb dieses GraphicsPath liegt, wobei die angegebenen Graphics verwendet werden. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Leert die [`PathPoints`](./pathpoints/) und [`PathTypes`](./pathtypes/) Arrays und setzt [`FillMode`](../fillmode/) auf Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Kehrt die Reihenfolge der Punkte im [`PathPoints`](./pathpoints/) Array dieses `GraphicsPath` um. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Setzt einen Marker auf diesem `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Startet eine neue Figur, ohne die aktuelle Figur zu schließen. Alle nachfolgenden Punkte, die dem Pfad hinzugefügt werden, werden zu dieser neuen Figur hinzugefügt. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Wendet eine Transformationsmatrix auf diesen GraphicsPath an. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Wendet eine Warp-Transformation, definiert durch ein Rechteck und ein Parallelogramm, auf dieses `GraphicsPath` an. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Wendet eine Warp-Transformation, definiert durch ein Rechteck und ein Parallelogramm, auf dieses `GraphicsPath` an. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Wendet eine Warp-Transformation, definiert durch ein Rechteck und ein Parallelogramm, auf dieses `GraphicsPath` an. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Wendet eine Warp-Transformation, definiert durch ein Rechteck und ein Parallelogramm, auf dieses `GraphicsPath` an. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Fügt dem Pfad eine zusätzliche Kontur hinzu. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Fügt dem GraphicsPath eine zusätzliche Kontur hinzu. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Ersetzt dieses GraphicsPath durch Kurven, die den Bereich umschließen, der gefüllt wird, wenn dieser Pfad mit dem angegebenen Stift gezeichnet wird. |

### Siehe auch

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


