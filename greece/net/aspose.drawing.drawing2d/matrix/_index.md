---
title: "Κλάση Matrix"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Drawing2D.Matrix κλάση. Περιλαμβάνει έναν 3x3 αφινικό πίνακα που αντιπροσωπεύει έναν γεωμετρικό μετασχηματισμό. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 330
url: /el/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Περιλαμβάνει έναν 3x3 αφινικό πίνακα που αντιπροσωπεύει έναν γεωμετρικό μετασχηματισμό. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class Matrix : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Matrix](matrix/#constructor)() | Αρχικοποιεί μια νέα παρουσία της κλάσης Matrix ως τον μοναδιαίο πίνακα. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Matrix` στον γεωμετρικό μετασχηματισμό που ορίζεται από το καθορισμένο ορθογώνιο και τον πίνακα σημείων. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Matrix` στον γεωμετρικό μετασχηματισμό που ορίζεται από το καθορισμένο ορθογώνιο και τον πίνακα σημείων. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Αρχικοποιεί μια νέα παρουσία της κλάσης Matrix με τα καθορισμένα στοιχεία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Επιστρέφει έναν πίνακα τιμών κινητής υποδιαστολής που αντιπροσωπεύει τα στοιχεία αυτού του Matrix. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Επιστρέφει μια τιμή που υποδεικνύει εάν αυτό το Matrix είναι ο μοναδιαίος πίνακας. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Επιστρέφει μια τιμή που υποδεικνύει εάν αυτό το Matrix είναι αντιστρέψιμο. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Λαμβάνει την τιμή μετάφρασης x (την τιμή dx ή το στοιχείο στην τρίτη γραμμή και πρώτη στήλη) αυτού του Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Λαμβάνει την τιμή μετάφρασης y (την τιμή `dy` ή το στοιχείο στην τρίτη γραμμή και δεύτερη στήλη) αυτού του Matrix. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Αποδεσμεύει όλους τους πόρους που χρησιμοποιούνται από αυτό το Matrix. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Αντιστρέφει αυτό το Matrix, εάν είναι αντιστρέψιμο. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Πολλαπλασιάζει αυτόν τον Matrix με τον πίνακα που καθορίζεται στην παράμετρο *matrix*, προσθέτοντας στην αρχή τον καθορισμένο Matrix. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Πολλαπλασιάζει αυτόν τον Matrix με τον πίνακα που καθορίζεται στην παράμετρο *matrix*, και με τη σειρά που καθορίζεται στην παράμετρο *order*. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Επαναφέρει αυτόν τον Matrix ώστε να έχει τα στοιχεία του μοναδιαίου πίνακα. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Προσθέτει στην αρχή αυτού του Matrix μια δεξιόστροφη περιστροφή, γύρω από το αρχικό σημείο και με τη καθορισμένη γωνία. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Εφαρμόζει μια δεξιόστροφη περιστροφή του ποσού που καθορίζεται στην παράμετρο γωνίας, γύρω από το αρχικό σημείο (μηδενικές συντεταγμένες x και y) για αυτόν τον Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Εφαρμόζει μια δεξιόστροφη περιστροφή σε αυτό το Matrix γύρω από το σημείο που καθορίζεται στην παράμετρο point, και προσθέτοντας την περιστροφή στην αρχή. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Εφαρμόζει μια δεξιόστροφη περιστροφή γύρω από το καθορισμένο σημείο σε αυτό το Matrix με τη καθορισμένη σειρά. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Εφαρμόζει το καθορισμένο διάνυσμα κλίμακας σε αυτό το Matrix προσθέτοντας το διάνυσμα κλίμακας στην αρχή. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Εφαρμόζει το καθορισμένο διάνυσμα κλίμακας (scaleX και scaleY) σε αυτό το Matrix χρησιμοποιώντας τη καθορισμένη σειρά. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Εφαρμόζει το καθορισμένο διάνυσμα παραμόρφωσης σε αυτό το Matrix προσθέτοντας τη μετασχηματισμό shear στην αρχή. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Εφαρμόζει το καθορισμένο διάνυσμα παραμόρφωσης σε αυτό το Matrix με τη καθορισμένη σειρά. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Εφαρμόζει τον γεωμετρικό μετασχηματισμό που αντιπροσωπεύεται από αυτόν τον Matrix σε έναν καθορισμένο πίνακα σημείων. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Εφαρμόζει τον γεωμετρικό μετασχηματισμό που αντιπροσωπεύεται από αυτόν τον Matrix σε έναν καθορισμένο πίνακα σημείων. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Πολλαπλασιάζει κάθε διάνυσμα σε έναν πίνακα με το matrix. Τα στοιχεία μετάφρασης αυτού του matrix (τρίτη γραμμή) αγνοούνται. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Εφαρμόζει το καθορισμένο διάνυσμα μετάφρασης (offsetX και offsetY) σε αυτό το Matrix προσθέτοντας το διάνυσμα μετάφρασης στην αρχή. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Εφαρμόζει το καθορισμένο διάνυσμα μετάφρασης σε αυτό το Matrix με τη καθορισμένη σειρά. |

### Δείτε επίσης

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


