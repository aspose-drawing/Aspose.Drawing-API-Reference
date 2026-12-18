---
title: "Klass Graphics"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Klassen Aspose.Drawing.Graphics. Inkapslar ritytan."
type: docs
weight: 500
url: /sv/net/aspose.drawing/graphics/
---
## Graphics class

Inkapslar ritningsytan.

```csharp
public class Graphics : IDisposable
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Clip](../../aspose.drawing/graphics/clip/) { get; set; } | Hämtar eller anger en Region som begränsar ritområdet för detta Graphics. |
| [ClipBounds](../../aspose.drawing/graphics/clipbounds/) { get; } | Hämtar en [`RectangleF`](../rectanglef/) struktur som avgränsar klippningsområdet för detta `Graphics`. |
| [CompositingMode](../../aspose.drawing/graphics/compositingmode/) { get; set; } | Hämtar eller anger ett värde som specificerar hur sammansatta bilder ritas på detta Graphics. |
| [CompositingQuality](../../aspose.drawing/graphics/compositingquality/) { get; set; } | Hämtar eller anger renderingskvaliteten för sammansatta bilder som ritas på detta Graphics. |
| [DpiX](../../aspose.drawing/graphics/dpix/) { get; } | Hämtar den horisontella upplösningen för detta Graphics. |
| [DpiY](../../aspose.drawing/graphics/dpiy/) { get; } | Hämtar den vertikala upplösningen för detta Graphics. |
| [InterpolationMode](../../aspose.drawing/graphics/interpolationmode/) { get; set; } | Hämtar eller anger interpolationsläget som är associerat med detta Graphics. |
| [IsClipEmpty](../../aspose.drawing/graphics/isclipempty/) { get; } | Hämtar ett värde som indikerar om klippningsområdet för detta Graphics är tomt. |
| [IsVisibleClipEmpty](../../aspose.drawing/graphics/isvisibleclipempty/) { get; } | Hämtar ett värde som indikerar om det synliga klippningsområdet för detta Graphics är tomt. |
| [PageScale](../../aspose.drawing/graphics/pagescale/) { get; set; } | Hämtar eller anger skalningen mellan världs-enheter och sid-enheter för detta Graphics. |
| [PageUnit](../../aspose.drawing/graphics/pageunit/) { get; set; } | Hämtar eller anger måttenheten som används för sidkoordinater i detta Graphics. |
| [PixelOffsetMode](../../aspose.drawing/graphics/pixeloffsetmode/) { get; set; } | Hämtar eller anger ett värde som specificerar hur pixlar förskjuts under rendering av detta Graphics. |
| [RenderingOrigin](../../aspose.drawing/graphics/renderingorigin/) { get; set; } | Hämtar eller anger renderingsursprunget för detta Graphics för dithering och för korsningspenslar. |
| [SmoothingMode](../../aspose.drawing/graphics/smoothingmode/) { get; set; } | Hämtar eller anger renderingskvaliteten för detta Graphics. |
| [TextContrast](../../aspose.drawing/graphics/textcontrast/) { get; set; } | Hämtar eller anger gamma-korrigeringsvärdet för rendering av text. |
| [TextRenderingHint](../../aspose.drawing/graphics/textrenderinghint/) { get; set; } | Hämtar eller anger renderingsläget för text som är associerat med detta Graphics. |
| [Transform](../../aspose.drawing/graphics/transform/) { get; set; } | Hämtar eller anger en kopia av den geometriska världstransformationen för detta Graphics. |
| [VisibleClipBounds](../../aspose.drawing/graphics/visibleclipbounds/) { get; } | Hämtar den avgränsande rektangeln för det synliga klippningsområdet för detta Graphics. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [FromHwnd](../../aspose.drawing/graphics/fromhwnd/)(IntPtr) | Skapar ett nytt Graphics från den angivna handtaget till ett fönster. |
| static [FromImage](../../aspose.drawing/graphics/fromimage/)(Image) | Skapar ett nytt Graphics från den angivna bilden. |
| [AddMetafileComment](../../aspose.drawing/graphics/addmetafilecomment/)(byte[]) | Lägger till en kommentar till den aktuella Metafilen. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer)() | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare med den angivna skaltransformeringen. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare med den angivna skaltransformeringen. |
| [Clear](../../aspose.drawing/graphics/clear/)(Color) | Rensar hela ritytan och fyller den med den angivna bakgrundsfärgen. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen)(Point, Point, Size) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size, CopyPixelOperation) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_2)(int, int, int, int, Size, CopyPixelOperation) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [Dispose](../../aspose.drawing/graphics/dispose/)() | Frigör alla resurser som används av denna Graphics. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc)(Pen, RectangleF, float, float) | Ritar en båge som representerar en del av en ellips specificerad av en RectangleF-struktur. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc_1)(Pen, float, float, float, float, float, float) | Ritar en båge som representerar en del av en ellips specificerad av ett koordinatpar, en bredd och en höjd. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier)(Pen, PointF, PointF, PointF, PointF) | Ritar en Bézier-spline definierad av fyra PointF-strukturer. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier_1)(Pen, float, float, float, float, float, float, float, float) | Ritar en Bézier-spline definierad av fyra ordnade koordinatpar som representerar punkter. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Ritar en serie av Bézier-splines från en array av Point-strukturer. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | Ritar en serie av Bézier-splines från en array av PointF-strukturer. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | Ritar en sluten kardinalspline definierad av en array av PointF-strukturer. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Ritar en sluten kardinalspline definierad av en array av Point-strukturer. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | Ritar en sluten kardinalspline definierad av en array av PointF-strukturer med en angiven spänning. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | Ritar en sluten kardinalspline definierad av en array av Point-strukturer med en angiven spänning. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | Ritar en kardinalspline genom en specificerad array av Point-strukturer. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | Ritar en kardinalspline genom en specificerad array av Point-strukturer med en angiven spänning. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | Ritar en kardinalspline genom en specificerad array av Point-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse)(Pen, RectangleF) | Ritar en ellips definierad av en omgivande RectangleF. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse_1)(Pen, float, float, float, float) | Ritar en ellips definierad av en omgivande rektangel specificerad av ett koordinatpar, en höjd och en bredd. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon)(Icon, Rectangle) | Ritar bilden som representeras av den angivna ikonen inom det område som anges av en rektangelstruktur. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon_1)(Icon, int, int) | Ritar bilden som representeras av den angivna ikonen på de angivna koordinaterna. |
| [DrawIconUnstretched](../../aspose.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | Ritar bilden som representeras av den angivna ikonen utan att skala bilden. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage)(Image, Point) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_1)(Image, PointF) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_2)(Image, PointF[]) | Ritar den angivna bilden på den angivna platsen och med den angivna formen och storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_5)(Image, Point[]) | Ritar den angivna Е:Image på den angivna platsen och med den angivna formen och storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_8)(Image, Rectangle) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_14)(Image, RectangleF) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_19)(Image, float, float) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_16)(Image, int, int) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den plats som anges av ett koordinatpar. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_3)(Image, PointF[], RectangleF, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_6)(Image, Point[], Rectangle, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_9)(Image, Rectangle, Rectangle, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_15)(Image, RectangleF, RectangleF, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_21)(Image, float, float, float, float) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_20)(Image, float, float, RectangleF, GraphicsUnit) | Ritar en del av en bild på en angiven plats. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_18)(Image, int, int, int, int) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_17)(Image, int, int, Rectangle, GraphicsUnit) | Ritar en del av en bild på en angiven plats. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_4)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_7)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_12)(Image, Rectangle, float, float, float, float, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_10)(Image, Rectangle, int, int, int, int, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_13)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_11)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, Point) | Ritar en angiven bild med dess ursprungliga fysiska storlek på en angiven plats. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, Rectangle) | Ritar en angiven bild med dess ursprungliga fysiska storlek på en angiven plats. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, int, int) | Ritar den angivna bilden med dess ursprungliga fysiska storlek på den plats som anges av ett koordinatpar. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, int, int, int, int) | Ritar den angivna bilden med dess ursprungliga fysiska storlek på den plats som anges av ett koordinatpar. |
| [DrawImageUnscaledAndClipped](../../aspose.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | Ritar den angivna bilden utan skalning och beskär den, om nödvändigt, för att passa in i den angivna rektangeln. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline)(Pen, Point, Point) | Ritar en linje som förbinder två Point-strukturer. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_1)(Pen, PointF, PointF) | Ritar en linje som förbinder två PointF-strukturer. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_3)(Pen, float, float, float, float) | Ritar en linje som förbinder de två punkterna som anges av koordinatparen. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_2)(Pen, int, int, int, int) | Ritar en linje som förbinder de två punkterna som anges av koordinatparen. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | Ritar en serie linjesegment som förbinder en matris av PointF-strukturer. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Ritar en serie linjesegment som förbinder en matris av Point-strukturer. |
| [DrawPath](../../aspose.drawing/graphics/drawpath/)(Pen, GraphicsPath) | Ritar en GraphicsPath. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie)(Pen, RectangleF, float, float) | Ritar en pajform definierad av en ellips som anges av en RectangleF-struktur och två radiala linjer. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie_1)(Pen, float, float, float, float, float, float) | Ritar en pajform definierad av en ellips som anges av ett koordinatpar, en bredd, en höjd och två radiala linjer. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | Ritar en polygon definierad av en matris av PointF-strukturer. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Ritar en polygon definierad av en matris av Point-strukturer. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle)(Pen, Rectangle) | Ritar en rektangel som anges av en Rectangle-struktur. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, float, float, float, float) | Ritar en rektangel som specificeras av ett koordinatpar, en bredd och en höjd. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, int, int, int, int) | Ritar en rektangel som specificeras av ett koordinatpar, en bredd och en höjd. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | Ritar en serie rektanglar som specificeras av RectangleF-strukturer. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Ritar en serie rektanglar som specificeras av Rectangle-strukturer. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, PointF) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, RectangleF) | Ritar den angivna textsträngen i den angivna rektangeln med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, float, float) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, PointF, StringFormat) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, RectangleF, StringFormat) | Ritar den angivna textsträngen i den angivna rektangeln med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, float, float, StringFormat) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [EndContainer](../../aspose.drawing/graphics/endcontainer/)(GraphicsContainer) | Stänger den aktuella grafikbehållaren och återställer tillståndet för denna Graphics till det tillstånd som sparades av ett anrop till BeginContainer-metoden. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en specificerad punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en specificerad punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett specificerat parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett specificerat parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, EnumerateMetafileProc) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, EnumerateMetafileProc) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en specificerad punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en specificerad punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett specificerat parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett specificerat parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en S[`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna från den angivna [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning vid en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna från en vald rektangel i en [`Metafile`](../../aspose.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | Uppdaterar klippområdet för detta Graphics för att utesluta området som specificeras av en Rectangle |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip_1)(Region) | Uppdaterar klippområdet för detta Graphics för att utesluta området som specificeras av en Region. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer med det angivna fyllningsläget. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer med det angivna fyllningsläget. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer med det angivna fyllningsläget och spänningen. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer med det angivna fyllningsläget. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse)(Brush, RectangleF) | Fyller insidan av en ellips definierad av en avgränsande rektangel specificerad av en RectangleF‑struktur. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse_1)(Brush, float, float, float, float) | Fyller insidan av en ellips definierad av en avgränsande rektangel specificerad av ett par koordinater, en bredd och en höjd. |
| [FillPath](../../aspose.drawing/graphics/fillpath/)(Brush, GraphicsPath) | Fyller insidan av en GraphicsPath. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie)(Brush, Rectangle, float, float) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av en Rectangle‑struktur och två radiala linjer. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_2)(Brush, float, float, float, float, float, float) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av ett par koordinater, en bredd, en höjd och två radiala linjer. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_1)(Brush, int, int, int, int, int, int) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av ett par koordinater, en bredd, en höjd och två radiala linjer. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | Fyller insidan av en polygon definierad av en array av punkter specificerade av PointF‑strukturer. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Fyller insidan av en polygon definierad av en array av punkter specificerade av Point‑strukturer. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | Fyller insidan av en polygon definierad av en array av punkter specificerade av PointF‑strukturer med det angivna fyllningsläget. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Fyller insidan av en polygon definierad av en array av punkter specificerade av Point‑strukturer med det angivna fyllningsläget. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle)(Brush, RectangleF) | Fyller insidan av en rektangel specificerad av en RectangleF‑struktur. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, float, float, float, float) | Fyller insidan av en rektangel specificerad av ett par koordinater, en bredd och en höjd. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | Fyller insidorna av en serie rektanglar specificerade av RectangleF‑strukturer. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Fyller insidorna av en serie rektanglar specificerade av Rectangle‑strukturer. |
| [FillRegion](../../aspose.drawing/graphics/fillregion/)(Brush, Region) | Fyller insidan av en Region. |
| [Flush](../../aspose.drawing/graphics/flush/#flush)() | Tvingar utförandet av alla väntande grafikoperationer och returnerar omedelbart utan att vänta på att operationerna ska slutföras. |
| [Flush](../../aspose.drawing/graphics/flush/#flush_1)(FlushIntention) | Tvingar utförandet av alla väntande grafikoperationer med metoden väntande eller icke‑väntande, enligt specifikationen, för att returnera innan operationerna är klara. |
| [GetHdc](../../aspose.drawing/graphics/gethdc/)() | Hämtar handtaget till enhetens kontext som är associerad med detta Graphics. |
| [GetNearestColor](../../aspose.drawing/graphics/getnearestcolor/)(Color) | Hämtar den närmaste färgen till den specificerade Color‑strukturen. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna Rectangle-strukturen. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna RectangleF-strukturen. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_2)(Region) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna Region. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible)(Point) | Anger om den angivna Point-strukturen finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_1)(PointF) | Anger om den angivna PointF-strukturen finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_2)(Rectangle) | Anger om rektangeln som specificeras av en Rectangle-struktur finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_3)(RectangleF) | Anger om rektangeln som specificeras av en RectangleF-struktur finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_6)(float, float) | Anger om punkten som specificeras av ett koordinatpar finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_4)(int, int) | Anger om punkten som specificeras av ett koordinatpar finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_7)(float, float, float, float) | Anger om rektangeln som specificeras av ett koordinatpar, en bredd och en höjd finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_5)(int, int, int, int) | Anger om rektangeln som specificeras av ett koordinatpar, en bredd och en höjd finns inom det synliga klippområdet för detta Graphics. |
| [MeasureCharacterRanges](../../aspose.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | Hämtar en array av Region-objekt, där varje objekt avgränsar ett intervall av teckenpositioner i den angivna strängen. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring)(string, Font) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_5)(string, Font, int) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_2)(string, Font, SizeF) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_6)(string, Font, int, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_1)(string, Font, PointF, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_3)(string, Font, SizeF, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF, StringFormat, out int, out int) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar världstransformationen för detta Graphics med den angivna Matrix. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar världstransformationen för detta Graphics med den angivna Matrix i den angivna ordningen. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc)() | Frigör en enhetskontext-handtag som erhållits genom ett tidigare anrop till GetHdc-metoden för detta Graphics. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | Frigör en enhetskontext-handtag som erhållits genom ett tidigare anrop till GetHdc-metoden för detta Graphics. |
| [ResetClip](../../aspose.drawing/graphics/resetclip/)() | Återställer klippområdet för detta Graphics till ett oändligt område. |
| [ResetTransform](../../aspose.drawing/graphics/resettransform/)() | Återställer världstransformationsmatrisen för detta Graphics till identitetsmatrisen. |
| [Restore](../../aspose.drawing/graphics/restore/)(GraphicsState) | Återställer tillståndet för detta `Graphics` till det tillstånd som representeras av en [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform)(float) | Tillämpar den angivna rotationen på transformationsmatrisen för detta Graphics. |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Tillämpar den angivna rotationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |
| [Save](../../aspose.drawing/graphics/save/)() | Sparar det aktuella tillståndet för detta `Graphics` och identifierar det sparade tillståndet med en [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform)(float, float) | Tillämpar den angivna skalningsoperationen på transformationsmatrisen för detta Graphics genom att lägga till den i början av objektets transformationsmatris. |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Tillämpar den angivna skalningsoperationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_2)(Graphics) | Ställer in klippområdet för detta `Graphics` till Clip-egenskapen för det angivna `Graphics` |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip)(GraphicsPath) | Ställer in beskärningsregionen för detta `Graphics` till den angivna [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) . |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_4)(Rectangle) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`Rectangle`](../rectangle/) struktur. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_6)(RectangleF) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`RectangleF`](../rectanglef/) struktur. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna kombineringsoperationen av det aktuella beskärningsområdet och Clip‑egenskapen för det angivna `Graphics`. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | Ställer in beskärningsregionen för detta `Graphics` till resultatet av den angivna operationen som kombinerar den aktuella beskärningsregionen och den angivna [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`Rectangle`](../rectangle/) struktur. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`RectangleF`](../rectanglef/) struktur. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | Ställer in beskärningsområdet för detta Graphics till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den angivna Region. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | Transformerar en matris av punkter från ett koordinatrum till ett annat med hjälp av de aktuella värld- och sidtransformationerna för detta Graphics. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | Transformerar en matris av punkter från ett koordinatrum till ett annat med hjälp av de aktuella värld- och sidtransformationerna för detta Graphics. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip_1)(float, float) | Översätter beskärningsområdet för detta Graphics med angivna mängder i horisontell och vertikal riktning. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip)(int, int) | Översätter beskärningsområdet för detta Graphics med angivna mängder i horisontell och vertikal riktning. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform)(float, float) | Ändrar ursprunget för koordinatsystemet genom att lägga till den angivna translationen i början av transformationsmatrisen för detta Graphics. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Ändrar ursprunget för koordinatsystemet genom att applicera den angivna translationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| delegate [DrawImageAbort](../../aspose.drawing/graphics.drawimageabort) | Tillhandahåller en återuppringningsmetod för att avgöra när [`DrawImage`](./drawimage/)-metoden bör avbryta körningen i förtid och sluta rita en bild. |
| delegate [EnumerateMetafileProc](../../aspose.drawing/graphics.enumeratemetafileproc) | Tillhandahåller en återuppringningsmetod för [`EnumerateMetafile`](./enumeratemetafile/)-metoden. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


