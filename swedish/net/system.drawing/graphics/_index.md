---
title: "Klass Graphics"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Graphics-klass. Inkapslar ritytan"
type: docs
weight: 520
url: /sv/net/system.drawing/graphics/
---
## Graphics class

Inkapslar ritningsytan.

```csharp
public class Graphics : IDisposable
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Clip](../../system.drawing/graphics/clip/) { get; set; } | Hämtar eller anger en Region som begränsar ritområdet för detta Graphics. |
| [ClipBounds](../../system.drawing/graphics/clipbounds/) { get; } | Hämtar en [`RectangleF`](../rectanglef/) struktur som avgränsar klippningsområdet för detta `Graphics`. |
| [CompositingMode](../../system.drawing/graphics/compositingmode/) { get; set; } | Hämtar eller anger ett värde som specificerar hur sammansatta bilder ritas på detta Graphics. |
| [CompositingQuality](../../system.drawing/graphics/compositingquality/) { get; set; } | Hämtar eller anger renderingskvaliteten för sammansatta bilder som ritas på detta Graphics. |
| [DpiX](../../system.drawing/graphics/dpix/) { get; } | Hämtar den horisontella upplösningen för detta Graphics. |
| [DpiY](../../system.drawing/graphics/dpiy/) { get; } | Hämtar den vertikala upplösningen för detta Graphics. |
| [InterpolationMode](../../system.drawing/graphics/interpolationmode/) { get; set; } | Hämtar eller anger interpolationsläget som är associerat med detta Graphics. |
| [IsClipEmpty](../../system.drawing/graphics/isclipempty/) { get; } | Hämtar ett värde som indikerar om klippningsområdet för detta Graphics är tomt. |
| [IsVisibleClipEmpty](../../system.drawing/graphics/isvisibleclipempty/) { get; } | Hämtar ett värde som indikerar om det synliga klippningsområdet för detta Graphics är tomt. |
| [PageScale](../../system.drawing/graphics/pagescale/) { get; set; } | Hämtar eller anger skalningen mellan världs-enheter och sid-enheter för detta Graphics. |
| [PageUnit](../../system.drawing/graphics/pageunit/) { get; set; } | Hämtar eller anger måttenheten som används för sidkoordinater i detta Graphics. |
| [PixelOffsetMode](../../system.drawing/graphics/pixeloffsetmode/) { get; set; } | Hämtar eller anger ett värde som specificerar hur pixlar förskjuts under rendering av detta Graphics. |
| [RenderingOrigin](../../system.drawing/graphics/renderingorigin/) { get; set; } | Hämtar eller anger renderingsursprunget för detta Graphics för dithering och för korsningspenslar. |
| [SmoothingMode](../../system.drawing/graphics/smoothingmode/) { get; set; } | Hämtar eller anger renderingskvaliteten för detta Graphics. |
| [TextContrast](../../system.drawing/graphics/textcontrast/) { get; set; } | Hämtar eller anger gamma-korrigeringsvärdet för rendering av text. |
| [TextRenderingHint](../../system.drawing/graphics/textrenderinghint/) { get; set; } | Hämtar eller anger renderingsläget för text som är associerat med detta Graphics. |
| [Transform](../../system.drawing/graphics/transform/) { get; set; } | Hämtar eller anger en kopia av den geometriska världstransformationen för detta Graphics. |
| [VisibleClipBounds](../../system.drawing/graphics/visibleclipbounds/) { get; } | Hämtar den avgränsande rektangeln för det synliga klippningsområdet för detta Graphics. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [FromHwnd](../../system.drawing/graphics/fromhwnd/)(IntPtr) | Skapar ett nytt Graphics från den angivna handtaget till ett fönster. |
| static [FromImage](../../system.drawing/graphics/fromimage/)(Image) | Skapar ett nytt Graphics från den angivna bilden. |
| [AddMetafileComment](../../system.drawing/graphics/addmetafilecomment/)(byte[]) | Lägger till en kommentar till den aktuella Metafilen. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer)() | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare med den angivna skaltransformeringen. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | Sparar en grafikbehållare med det aktuella tillståndet för denna Graphics och öppnar och använder en ny grafikbehållare med den angivna skaltransformeringen. |
| [Clear](../../system.drawing/graphics/clear/)(Color) | Rensar hela ritytan och fyller den med den angivna bakgrundsfärgen. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_2)(Point, Point, Size, CopyPixelOperation) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen)(int, int, int, int, Size, CopyPixelOperation) | Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics. |
| [Dispose](../../system.drawing/graphics/dispose/)() | Frigör alla resurser som används av denna Graphics. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc_1)(Pen, RectangleF, float, float) | Ritar en båge som representerar en del av en ellips specificerad av en RectangleF-struktur. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc)(Pen, float, float, float, float, float, float) | Ritar en båge som representerar en del av en ellips specificerad av ett koordinatpar, en bredd och en höjd. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier_1)(Pen, PointF, PointF, PointF, PointF) | Ritar en Bézier-spline definierad av fyra PointF-strukturer. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier)(Pen, float, float, float, float, float, float, float, float) | Ritar en Bézier-spline definierad av fyra ordnade koordinatpar som representerar punkter. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Ritar en serie av Bézier-splines från en array av Point-strukturer. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | Ritar en serie av Bézier-splines från en array av PointF-strukturer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | Ritar en sluten kardinalspline definierad av en array av PointF-strukturer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Ritar en sluten kardinalspline definierad av en array av Point-strukturer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | Ritar en sluten kardinalspline definierad av en array av PointF-strukturer med en angiven spänning. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | Ritar en sluten kardinalspline definierad av en array av Point-strukturer med en angiven spänning. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | Ritar en kardinalspline genom en specificerad array av Point-strukturer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | Ritar en kardinalspline genom en specificerad array av Point-strukturer med en angiven spänning. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | Ritar en kardinalspline genom en specificerad array av PointF-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | Ritar en kardinalspline genom en specificerad array av Point-strukturer med en angiven spänning. Ritningen börjar förskjuten från början av arrayen. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse_1)(Pen, RectangleF) | Ritar en ellips definierad av en omgivande RectangleF. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse)(Pen, float, float, float, float) | Ritar en ellips definierad av en omgivande rektangel specificerad av ett koordinatpar, en höjd och en bredd. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon_1)(Icon, Rectangle) | Ritar bilden som representeras av den angivna ikonen inom det område som anges av en rektangelstruktur. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon)(Icon, int, int) | Ritar bilden som representeras av den angivna ikonen på de angivna koordinaterna. |
| [DrawIconUnstretched](../../system.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | Ritar bilden som representeras av den angivna ikonen utan att skala bilden. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_6)(Image, Point) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_7)(Image, PointF) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_8)(Image, PointF[]) | Ritar den angivna bilden på den angivna platsen och med den angivna formen och storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_11)(Image, Point[]) | Ritar den angivna Е:Image på den angivna platsen och med den angivna formen och storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_14)(Image, Rectangle) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_20)(Image, RectangleF) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_3)(Image, float, float) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage)(Image, int, int) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den plats som anges av ett koordinatpar. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_9)(Image, PointF[], RectangleF, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_12)(Image, Point[], Rectangle, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_19)(Image, Rectangle, Rectangle, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_21)(Image, RectangleF, RectangleF, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_4)(Image, float, float, float, float) | Ritar den angivna bilden, med dess ursprungliga fysiska storlek, på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_5)(Image, float, float, RectangleF, GraphicsUnit) | Ritar en del av en bild på en angiven plats. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_1)(Image, int, int, int, int) | Ritar den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_2)(Image, int, int, Rectangle, GraphicsUnit) | Ritar en del av en bild på en angiven plats. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_10)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_13)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_17)(Image, Rectangle, float, float, float, float, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_15)(Image, Rectangle, int, int, int, int, GraphicsUnit) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_18)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_16)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | Ritar den angivna delen av den angivna bilden på den angivna platsen och med den angivna storleken. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, Point) | Ritar en angiven bild med dess ursprungliga fysiska storlek på en angiven plats. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, Rectangle) | Ritar en angiven bild med dess ursprungliga fysiska storlek på en angiven plats. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, int, int) | Ritar den angivna bilden med dess ursprungliga fysiska storlek på den plats som anges av ett koordinatpar. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, int, int, int, int) | Ritar den angivna bilden med dess ursprungliga fysiska storlek på den plats som anges av ett koordinatpar. |
| [DrawImageUnscaledAndClipped](../../system.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | Ritar den angivna bilden utan skalning och beskär den, om nödvändigt, för att passa in i den angivna rektangeln. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_2)(Pen, Point, Point) | Ritar en linje som förbinder två Point-strukturer. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_3)(Pen, PointF, PointF) | Ritar en linje som förbinder två PointF-strukturer. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_1)(Pen, float, float, float, float) | Ritar en linje som förbinder de två punkterna som anges av koordinatparen. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline)(Pen, int, int, int, int) | Ritar en linje som förbinder de två punkterna som anges av koordinatparen. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | Ritar en serie linjesegment som förbinder en matris av PointF-strukturer. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Ritar en serie linjesegment som förbinder en matris av Point-strukturer. |
| [DrawPath](../../system.drawing/graphics/drawpath/)(Pen, GraphicsPath) | Ritar en GraphicsPath. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie_1)(Pen, RectangleF, float, float) | Ritar en pajform definierad av en ellips som anges av en RectangleF-struktur och två radiala linjer. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie)(Pen, float, float, float, float, float, float) | Ritar en pajform definierad av en ellips som anges av ett koordinatpar, en bredd, en höjd och två radiala linjer. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | Ritar en polygon definierad av en matris av PointF-strukturer. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Ritar en polygon definierad av en matris av Point-strukturer. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, Rectangle) | Ritar en rektangel som anges av en Rectangle-struktur. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, float, float, float, float) | Ritar en rektangel som specificeras av ett koordinatpar, en bredd och en höjd. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle)(Pen, int, int, int, int) | Ritar en rektangel som specificeras av ett koordinatpar, en bredd och en höjd. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | Ritar en serie rektanglar som specificeras av RectangleF-strukturer. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Ritar en serie rektanglar som specificeras av Rectangle-strukturer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, PointF) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, RectangleF) | Ritar den angivna textsträngen i den angivna rektangeln med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, float, float) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, PointF, StringFormat) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, RectangleF, StringFormat) | Ritar den angivna textsträngen i den angivna rektangeln med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, float, float, StringFormat) | Ritar den angivna textsträngen på den angivna platsen med de angivna Brush- och Font-objekten med hjälp av formateringsattributen i den angivna StringFormat. |
| [EndContainer](../../system.drawing/graphics/endcontainer/)(GraphicsContainer) | Stänger den aktuella grafikbehållaren och återställer tillståndet för denna Graphics till det tillstånd som sparades av ett anrop till BeginContainer-metoden. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, EnumerateMetafileProc) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en S[`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i den angivna [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning på en angiven punkt med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i ett angivet parallellogram med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Skickar posterna i en vald rektangel från en [`Metafile`](../../system.drawing.imaging/metafile/), en i taget, till en återuppringningsmetod för visning i en angiven rektangel med angivna bildattribut. |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | Uppdaterar klippområdet för detta Graphics för att utesluta området som specificeras av en Rectangle |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip_1)(Region) | Uppdaterar klippområdet för detta Graphics för att utesluta området som specificeras av en Region. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer med det angivna fyllningsläget. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer med det angivna fyllningsläget. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av PointF‑strukturer med det angivna fyllningsläget och spänningen. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Fyller insidan av en sluten kardinal spline‑kurva definierad av en array av Point‑strukturer med det angivna fyllningsläget. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse_1)(Brush, RectangleF) | Fyller insidan av en ellips definierad av en avgränsande rektangel specificerad av en RectangleF‑struktur. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse)(Brush, float, float, float, float) | Fyller insidan av en ellips definierad av en avgränsande rektangel specificerad av ett par koordinater, en bredd och en höjd. |
| [FillPath](../../system.drawing/graphics/fillpath/)(Brush, GraphicsPath) | Fyller insidan av en GraphicsPath. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_2)(Brush, Rectangle, float, float) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av en Rectangle‑struktur och två radiala linjer. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_1)(Brush, float, float, float, float, float, float) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av ett par koordinater, en bredd, en höjd och två radiala linjer. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie)(Brush, int, int, int, int, int, int) | Fyller insidan av ett pajsegment definierat av en ellips specificerad av ett par koordinater, en bredd, en höjd och två radiala linjer. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | Fyller insidan av en polygon definierad av en array av punkter specificerade av PointF‑strukturer. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Fyller insidan av en polygon definierad av en array av punkter specificerade av Point‑strukturer. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | Fyller insidan av en polygon definierad av en array av punkter specificerade av PointF‑strukturer med det angivna fyllningsläget. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Fyller insidan av en polygon definierad av en array av punkter specificerade av Point‑strukturer med det angivna fyllningsläget. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, RectangleF) | Fyller insidan av en rektangel specificerad av en RectangleF‑struktur. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle)(Brush, float, float, float, float) | Fyller insidan av en rektangel specificerad av ett par koordinater, en bredd och en höjd. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | Fyller insidorna av en serie rektanglar specificerade av RectangleF‑strukturer. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Fyller insidorna av en serie rektanglar specificerade av Rectangle‑strukturer. |
| [FillRegion](../../system.drawing/graphics/fillregion/)(Brush, Region) | Fyller insidan av en Region. |
| [Flush](../../system.drawing/graphics/flush/#flush)() | Tvingar utförandet av alla väntande grafikoperationer och returnerar omedelbart utan att vänta på att operationerna ska slutföras. |
| [Flush](../../system.drawing/graphics/flush/#flush_1)(FlushIntention) | Tvingar utförandet av alla väntande grafikoperationer med metoden väntande eller icke‑väntande, enligt specifikationen, för att returnera innan operationerna är klara. |
| [GetHdc](../../system.drawing/graphics/gethdc/)() | Hämtar handtaget till enhetens kontext som är associerad med detta Graphics. |
| [GetNearestColor](../../system.drawing/graphics/getnearestcolor/)(Color) | Hämtar den närmaste färgen till den specificerade Color‑strukturen. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna Rectangle-strukturen. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna RectangleF-strukturen. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_2)(Region) | Uppdaterar klippområdet för detta Graphics till skärningspunkten mellan det aktuella klippområdet och den angivna Region. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_4)(Point) | Anger om den angivna Point-strukturen finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_5)(PointF) | Anger om den angivna PointF-strukturen finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_6)(Rectangle) | Anger om rektangeln som specificeras av en Rectangle-struktur finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_7)(RectangleF) | Anger om rektangeln som specificeras av en RectangleF-struktur finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_2)(float, float) | Anger om punkten som specificeras av ett koordinatpar finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible)(int, int) | Anger om punkten som specificeras av ett koordinatpar finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_3)(float, float, float, float) | Anger om rektangeln som specificeras av ett koordinatpar, en bredd och en höjd finns inom det synliga klippområdet för detta Graphics. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_1)(int, int, int, int) | Anger om rektangeln som specificeras av ett koordinatpar, en bredd och en höjd finns inom det synliga klippområdet för detta Graphics. |
| [MeasureCharacterRanges](../../system.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | Hämtar en array av Region-objekt, där varje objekt avgränsar ett intervall av teckenpositioner i den angivna strängen. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring)(string, Font) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_1)(string, Font, int) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF) | Mäter den angivna strängen när den ritas med den angivna Font. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_2)(string, Font, int, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_3)(string, Font, PointF, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_5)(string, Font, SizeF, StringFormat) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_6)(string, Font, SizeF, StringFormat, out int, out int) | Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar världstransformationen för detta Graphics med den angivna Matrix. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar världstransformationen för detta Graphics med den angivna Matrix i den angivna ordningen. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc)() | Frigör en enhetskontext-handtag som erhållits genom ett tidigare anrop till GetHdc-metoden för detta Graphics. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | Frigör en enhetskontext-handtag som erhållits genom ett tidigare anrop till GetHdc-metoden för detta Graphics. |
| [ResetClip](../../system.drawing/graphics/resetclip/)() | Återställer klippområdet för detta Graphics till ett oändligt område. |
| [ResetTransform](../../system.drawing/graphics/resettransform/)() | Återställer världstransformationsmatrisen för detta Graphics till identitetsmatrisen. |
| [Restore](../../system.drawing/graphics/restore/)(GraphicsState) | Återställer tillståndet för detta `Graphics` till det tillstånd som representeras av en [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/). |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform)(float) | Tillämpar den angivna rotationen på transformationsmatrisen för detta Graphics. |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Tillämpar den angivna rotationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |
| [Save](../../system.drawing/graphics/save/)() | Sparar det aktuella tillståndet för detta `Graphics` och identifierar det sparade tillståndet med en [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/). |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform)(float, float) | Tillämpar den angivna skalningsoperationen på transformationsmatrisen för detta Graphics genom att lägga till den i början av objektets transformationsmatris. |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Tillämpar den angivna skalningsoperationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_2)(Graphics) | Ställer in klippområdet för detta `Graphics` till Clip-egenskapen för det angivna `Graphics` |
| [SetClip](../../system.drawing/graphics/setclip/#setclip)(GraphicsPath) | Ställer in klippområdet för detta `Graphics` till den angivna [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) . |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_4)(Rectangle) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`Rectangle`](../rectangle/) struktur. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_6)(RectangleF) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`RectangleF`](../rectanglef/) struktur. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna kombineringsoperationen av det aktuella beskärningsområdet och Clip‑egenskapen för det angivna `Graphics`. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den angivna [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/). |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`Rectangle`](../rectangle/) struktur. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | Ställer in beskärningsområdet för detta `Graphics` till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och rektangeln som specificeras av en [`RectangleF`](../rectanglef/) struktur. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | Ställer in beskärningsområdet för detta Graphics till resultatet av den angivna operationen som kombinerar det aktuella beskärningsområdet och den angivna Region. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | Transformerar en matris av punkter från ett koordinatrum till ett annat med hjälp av de aktuella värld- och sidtransformationerna för detta Graphics. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | Transformerar en matris av punkter från ett koordinatrum till ett annat med hjälp av de aktuella värld- och sidtransformationerna för detta Graphics. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip_1)(float, float) | Översätter beskärningsområdet för detta Graphics med angivna mängder i horisontell och vertikal riktning. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip)(int, int) | Översätter beskärningsområdet för detta Graphics med angivna mängder i horisontell och vertikal riktning. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform)(float, float) | Ändrar ursprunget för koordinatsystemet genom att lägga till den angivna translationen i början av transformationsmatrisen för detta Graphics. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Ändrar ursprunget för koordinatsystemet genom att applicera den angivna translationen på transformationsmatrisen för detta Graphics i den angivna ordningen. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| delegate [DrawImageAbort](../../system.drawing/graphics.drawimageabort) | Tillhandahåller en återuppringningsmetod för att avgöra när [`DrawImage`](./drawimage/)-metoden bör avbryta körningen i förtid och sluta rita en bild. |
| delegate [EnumerateMetafileProc](../../system.drawing/graphics.enumeratemetafileproc) | Tillhandahåller en återuppringningsmetod för [`EnumerateMetafile`](./enumeratemetafile/)-metoden. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


