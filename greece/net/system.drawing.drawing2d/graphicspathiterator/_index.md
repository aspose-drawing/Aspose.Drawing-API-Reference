---
title: "Κλάση GraphicsPathIterator"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Drawing2D.GraphicsPathIterator. Παρέχει τη δυνατότητα επανάληψης μέσω των υποδιαδρομών σε ένα GraphicsPath και ελέγχει τους τύπους των σχημάτων που περιέχονται σε κάθε υποδιαδρομή. Αυτή η κλάση δεν μπορεί να κληρονομηθεί"
type: docs
weight: 270
url: /el/net/system.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Παρέχει τη δυνατότητα επανάληψης μέσω υποδιαδρομών σε ένα GraphicsPath και δοκιμής των τύπων σχημάτων που περιέχονται σε κάθε υποδιαδρομή. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Αρχικοποιεί μια νέα παρουσία της κλάσης `GraphicsPathIterator`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Λαμβάνει τον αριθμό των σημείων στη διαδρομή. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Λαμβάνει τον αριθμό των υποδιαδρομών στη διαδρομή. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Αντιγράφει τους πίνακες ιδιοτήτων GraphicsPath.PathPoints και GraphicsPath.PathTypes του συσχετισμένου [`GraphicsPath`](../graphicspath/) στα δύο καθορισμένα πίνακες. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Εκτελεί εργασίες ορισμένες από την εφαρμογή που σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Αντιγράφει τους πίνακες ιδιοτήτων GraphicsPath.PathPoints και GraphicsPath.PathTypes του συσχετισμένου [`GraphicsPath`](../graphicspath/) στα δύο καθορισμένα πίνακες. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Δείχνει αν η διαδρομή που σχετίζεται με αυτό το `GraphicsPathIterator` περιέχει καμπύλη. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Αυτό το αντικείμενο `GraphicsPathIterator` διαθέτει ένα αντικείμενο [`GraphicsPath`](../graphicspath/) που είναι συσχετισμένο με αυτό. Αυτή η μέθοδος προχωρά το συσχετισμένο [`GraphicsPath`](../graphicspath/) στον επόμενο δείκτη στη διαδρομή του και αντιγράφει όλα τα σημεία που περιέχονται μεταξύ του τρέχοντος δείκτη και του επόμενου δείκτη (ή του τέλους της διαδρομής) σε ένα δεύτερο αντικείμενο [`GraphicsPath`](../graphicspath/) που παρέχεται ως παράμετρος. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | Προχωρά το `GraphicsPathIterator` στον επόμενο δείκτη στη διαδρομή και επιστρέφει τους αρχικούς και τελικούς δείκτες μέσω των παραμέτρων [out]. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Λαμβάνει το αρχικό και το τελικό ευρετήριο της επόμενης ομάδας σημείων δεδομένων που έχουν όλοι τον ίδιο τύπο. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Αποκτά το επόμενο σχήμα (υποδιαδρομή) από τη συσχετισμένη διαδρομή αυτού του `GraphicsPathIterator`. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | Μετακινεί το `GraphicsPathIterator` στην επόμενη υποδιαδρομή της διαδρομής. Ο αρχικός και ο τελικός δείκτης της επόμενης υποδιαδρομής περιλαμβάνονται στις παραμέτρους [out]. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Επαναφέρει αυτό το `GraphicsPathIterator` στην αρχή της συσχετισμένης του διαδρομής. |

### Δείτε επίσης

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


