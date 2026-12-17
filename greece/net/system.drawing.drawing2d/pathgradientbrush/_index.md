---
title: "Κλάση PathGradientBrush"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Η κλάση System.Drawing.Drawing2D.PathGradientBrush. Περιλαμβάνει ένα αντικείμενο Brush που γεμίζει το εσωτερικό ενός αντικειμένου GraphicsPath με μια διαβάθμιση. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 390
url: /el/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Ενσωματώνει ένα αντικείμενο Brush που γεμίζει το εσωτερικό ενός αντικειμένου GraphicsPath με διαβάθμιση. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class PathGradientBrush : Brush
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `PathGradientBrush` με τη συγκεκριμένη διαδρομή. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `PathGradientBrush` με τα συγκεκριμένα σημεία. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `PathGradientBrush` με τα συγκεκριμένα σημεία. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `PathGradientBrush` με τα συγκεκριμένα σημεία και τη λειτουργία περιτύλιξης. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `PathGradientBrush` με τα συγκεκριμένα σημεία και τη λειτουργία περιτύλιξης. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Λαμβάνει ή ορίζει ένα Blend που καθορίζει θέσεις και παράγοντες που ορίζουν μια προσαρμοσμένη εξασθένιση για τη διαβάθμιση. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα στο κέντρο της διαβάθμισης διαδρομής. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Λαμβάνει ή ορίζει το κεντρικό σημείο της διαβάθμισης διαδρομής. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Λαμβάνει ή ορίζει το σημείο εστίασης για τη μείωση της διαβάθμισης. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Λαμβάνει ή ορίζει ένα ColorBlend που ορίζει μια πολύχρωμη γραμμική διαβάθμιση. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Αποκτά ένα ορθογώνιο περιορισμού για αυτό το PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Αποκτά ή ορίζει έναν πίνακα χρωμάτων που αντιστοιχούν στα σημεία της διαδρομής που γεμίζει αυτό το PathGradientBrush. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Αποκτά ή ορίζει ένα αντίγραφο του Matrix που ορίζει μια τοπική γεωμετρική μετασχηματισμό για αυτό το PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Αποκτά ή ορίζει ένα WrapMode που υποδεικνύει τη λειτουργία περιτύλιξης για αυτό το PathGradientBrush. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το αντικείμενο Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Ενημερώνει τον πίνακα μετασχηματισμού του πινέλου με το γινόμενο του πίνακα μετασχηματισμού του πινέλου πολλαπλασιασμένο με έναν άλλο πίνακα. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Ενημερώνει τον πίνακα μετασχηματισμού του πινέλου με το γινόμενο του πίνακα μετασχηματισμού του πινέλου πολλαπλασιασμένο με έναν άλλο πίνακα. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | Επαναφέρει την ιδιότητα Transform στην ταυτότητα. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό κατά την καθορισμένη ποσότητα. Αυτή η μέθοδος προσθέτει την περιστροφή στην αρχή του μετασχηματισμού. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό με το καθορισμένο ποσό με τη καθορισμένη σειρά. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό κατά τις καθορισμένες ποσότητες. Αυτή η μέθοδος προσθέτει τον πίνακα κλιμάκωσης στην αρχή του μετασχηματισμού. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό με τα καθορισμένα ποσά με τη καθορισμένη σειρά. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Δημιουργεί μια διαβάθμιση με κεντρικό χρώμα και γραμμική μείωση προς ένα περιβάλλον χρώμα. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Δημιουργεί μια διαβάθμιση με κεντρικό χρώμα και γραμμική εξασθένιση προς κάθε περιβάλλον χρώμα. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Δημιουργεί ένα πινέλο διαβάθμισης που αλλάζει χρώμα ξεκινώντας από το κέντρο της διαδρομής προς τα έξω μέχρι το όριο της διαδρομής. Η μετάβαση από το ένα χρώμα στο άλλο βασίζεται σε καμπύλη σχήματος καμπάνας. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Δημιουργεί ένα πινέλο διαβάθμισης που αλλάζει χρώμα ξεκινώντας από το κέντρο της διαδρομής προς τα έξω μέχρι το όριο της διαδρομής. Η μετάβαση από το ένα χρώμα στο άλλο βασίζεται σε καμπύλη σχήματος καμπάνας. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Εφαρμόζει τη συγκεκριμένη μετάθεση στον τοπικό γεωμετρικό μετασχηματισμό. Αυτή η μέθοδος προσθέτει την μετάθεση στην αρχή του μετασχηματισμού. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Εφαρμόζει τη συγκεκριμένη μετάθεση στον τοπικό γεωμετρικό μετασχηματισμό με την καθορισμένη σειρά. |

### Δείτε επίσης

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


