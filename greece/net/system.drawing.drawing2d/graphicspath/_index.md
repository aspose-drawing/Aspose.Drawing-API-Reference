---
title: "Κλάση GraphicsPath"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Drawing2D.GraphicsPath. Αντιπροσωπεύει μια σειρά συνδεδεμένων γραμμών και καμπυλών."
type: docs
weight: 260
url: /el/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Αντιπροσωπεύει μια σειρά συνδεδεμένων γραμμών και καμπυλών.

```csharp
public class GraphicsPath : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Αρχικοποιεί μια νέα παρουσία της κλάσης GraphicsPath με τιμή FillMode το Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPath` με την καθορισμένη απαρίθμηση FillMode. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPath` με τα καθορισμένα [`PathPointType`](../pathpointtype/) και πίνακες PointF. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPath` με τα καθορισμένα [`PathPointType`](../pathpointtype/) και πίνακες Point. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPath` με το καθορισμένο PathPointType και πίνακες PointF και με το καθορισμένο στοιχείο της απαρίθμησης FillMode.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPath` με το καθορισμένο PathPointType και πίνακες Point και με το καθορισμένο στοιχείο της απαρίθμησης FillMode.. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Ανακτά ή ορίζει μια απαρίθμηση FillMode που καθορίζει πώς γεμίζουν τα εσωτερικά των σχημάτων σε αυτό το GraphicsPath. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | Ανακτά ένα PathData που περιλαμβάνει πίνακες σημείων και τύπων για αυτό το GraphicsPath |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Ανακτά τα σημεία στη διαδρομή. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Ανακτά τους τύπους των αντίστοιχων σημείων στον πίνακα PathPoints. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | Ανακτά τον αριθμό των στοιχείων στον πίνακα PathPoints ή PathTypes. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | Προσθέτει ένα ελλειπτικό τόξο στο τρέχον σχήμα. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | Προσθέτει ένα ελλειπτικό τόξο στο τρέχον σχήμα. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | Προσθέτει μια κυβική καμπύλη Bézier στο τρέχον σχήμα. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | Προσθέτει μια κυβική καμπύλη Bézier στο τρέχον σχήμα. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Προσθέτει μια ακολουθία συνδεδεμένων κυβικών καμπυλών Bézier στο τρέχον σχήμα. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Προσθέτει μια ακολουθία συνδεδεμένων κυβικών καμπυλών Bézier στο τρέχον σχήμα. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Προσθέτει μια κλειστή καμπύλη σε αυτή τη διαδρομή. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Προσθέτει μια κλειστή καμπύλη σε αυτή τη διαδρομή. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | Προσθέτει μια έλλειψη στο τρέχον path. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | Προσθέτει μια έλλειψη στο τρέχον path. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | Προσθέτει ένα τμήμα γραμμής σε αυτό το GraphicsPath. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | Προσθέτει ένα τμήμα γραμμής σε αυτό το GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Προσθέτει μια σειρά συνδεδεμένων τμημάτων γραμμής στο τέλος αυτού του GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Προσθέτει μια σειρά συνδεδεμένων τμημάτων γραμμής στο τέλος αυτού του GraphicsPath. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Προσθέτει το καθορισμένο GraphicsPath σε αυτή τη path. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | Προσθέτει το περίγραμμα ενός σχήματος πίτας σε αυτή τη path. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | Προσθέτει το περίγραμμα ενός σχήματος πίτας σε αυτή τη path. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Προσθέτει ένα πολύγωνο σε αυτή τη path. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Προσθέτει ένα πολύγωνο σε αυτή τη path. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Προσθέτει ένα ορθογώνιο σε αυτή τη path. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Προσθέτει ένα ορθογώνιο σε αυτή τη path. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Προσθέτει μια σειρά ορθογωνίων σε αυτή τη path. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Προσθέτει μια σειρά ορθογωνίων σε αυτή τη path. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Προσθέτει μια συμβολοσειρά κειμένου σε αυτή τη διαδρομή. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Προσθέτει μια συμβολοσειρά κειμένου σε αυτή τη διαδρομή. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Προσθέτει μια συμβολοσειρά κειμένου σε αυτή τη διαδρομή. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Προσθέτει μια συμβολοσειρά κειμένου σε αυτή τη διαδρομή. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | Δημιουργήστε ένα αντίγραφο του τρέχοντος αντικειμένου διαδρομής. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | Κλείνει όλα τα ανοιχτά σχήματα σε αυτή τη διαδρομή και ξεκινά ένα νέο σχήμα. Κλείνει κάθε ανοιχτό σχήμα συνδέοντας μια γραμμή από το τελικό σημείο του στο αρχικό σημείο. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | Κλείνει το τρέχον σχήμα και ξεκινά ένα νέο σχήμα. Εάν το τρέχον σχήμα περιέχει μια ακολουθία συνδεδεμένων γραμμών και καμπυλών, η μέθοδος κλείνει το βρόχο συνδέοντας μια γραμμή από το τελικό σημείο στο αρχικό σημείο. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | Μετατρέπει κάθε καμπύλη σε αυτή τη διαδρομή σε μια ακολουθία συνδεδεμένων τμημάτων γραμμής. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Εφαρμόζει τον καθορισμένο μετασχηματισμό και στη συνέχεια μετατρέπει κάθε καμπύλη σε αυτό το GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Μετατρέπει κάθε καμπύλη σε αυτό το GraphicsPath σε μια ακολουθία συνδεδεμένων τμημάτων γραμμής. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Επιστρέφει ένα ορθογώνιο που περιβάλλει αυτό το GraphicsPath. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Επιστρέφει ένα ορθογώνιο που περιβάλλει αυτό το GraphicsPath όταν αυτή η διαδρομή μετασχηματίζεται από τον καθορισμένο Matrix. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Επιστρέφει ένα ορθογώνιο που περιβάλλει αυτό το GraphicsPath όταν η τρέχουσα διαδρομή μετασχηματίζεται από τον καθορισμένο Matrix και σχεδιάζεται με το καθορισμένο Pen. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | Λαμβάνει το τελευταίο σημείο στον πίνακα PathPoints αυτού του `GraphicsPath`. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός (κάτω από) του περιγράμματος αυτού του GraphicsPath όταν σχεδιάζεται με το καθορισμένο Pen. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath, χρησιμοποιώντας το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath, χρησιμοποιώντας το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath, χρησιμοποιώντας το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | Δείχνει εάν το καθορισμένο σημείο περιέχεται εντός αυτού του GraphicsPath, χρησιμοποιώντας το καθορισμένο Graphics. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | Αδειάζει τους πίνακες [`PathPoints`](./pathpoints/) και [`PathTypes`](./pathtypes/) και ορίζει το [`FillMode`](../fillmode/) σε Alternate. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | Αντιστρέφει τη σειρά των σημείων στον πίνακα [`PathPoints`](./pathpoints/) αυτού του `GraphicsPath`. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | Ορίζει έναν δείκτη σε αυτό το `GraphicsPath`. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | Ξεκινά ένα νέο σχήμα χωρίς να κλείσει το τρέχον σχήμα. Όλα τα επόμενα σημεία που προστίθενται στη διαδρομή προστίθενται σε αυτό το νέο σχήμα. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | Εφαρμόζει έναν πίνακα μετασχηματισμού σε αυτό το GraphicsPath. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Εφαρμόζει έναν παραμορφωτικό μετασχηματισμό, ορισμένο από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτό το `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Εφαρμόζει έναν παραμορφωτικό μετασχηματισμό, ορισμένο από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτό το `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Εφαρμόζει έναν παραμορφωτικό μετασχηματισμό, ορισμένο από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτό το `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Εφαρμόζει έναν παραμορφωτικό μετασχηματισμό, ορισμένο από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτό το `GraphicsPath`. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Προσθέτει ένα επιπλέον περίγραμμα στη διαδρομή. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Προσθέτει ένα επιπλέον περίγραμμα στο GraphicsPath. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Αντικαθιστά αυτό το GraphicsPath με καμπύλες που περιβάλλουν την περιοχή που γεμίζει όταν αυτή η διαδρομή σχεδιάζεται με το καθορισμένο pen. |

### Δείτε επίσης

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


