---
title: "Κλάση Region"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Region class. Περιγράφει το εσωτερικό ενός γραφικού σχήματος που αποτελείται από ορθογώνια και διαδρομές. Αυτή η κλάση δεν μπορεί να κληρονομηθεί"
type: docs
weight: 1020
url: /el/net/aspose.drawing/region/
---
## Region class

Περιγράφει το εσωτερικό ενός γραφικού σχήματος που αποτελείται από ορθογώνια και διαδρομές. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class Region : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Region](region/#constructor)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Region` με το καθορισμένο GraphicsPath. |
| [Region](region/#constructor_3)(Rectangle) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Region` από τη συγκεκριμένη δομή Rectangle. |
| [Region](region/#constructor_4)(RectangleF) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Region` από τη συγκεκριμένη δομή RectangleF. |
| [Region](region/#constructor_2)(RegionData) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Region` από τα καθορισμένα δεδομένα. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα του καθορισμένου GraphicsPath που δεν τέμνει αυτό το Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα της καθορισμένης δομής Rectangle που δεν τέμνει αυτό το Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα της καθορισμένης δομής RectangleF που δεν τέμνει αυτό το Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα του καθορισμένου Region που δεν τέμνει αυτό το Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιεί αυτό το Region. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Δοκιμάζει αν το καθορισμένο Region είναι πανομοιότυπο με αυτό το Region στην καθορισμένη επιφάνεια σχεδίασης. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει το καθορισμένο GraphicsPath. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει τη καθορισμένη δομή Rectangle. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει τη καθορισμένη δομή RectangleF. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει το καθορισμένο Region. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Λαμβάνει μια δομή RectangleF που αντιπροσωπεύει ένα ορθογώνιο που περιορίζει αυτό το Region στην επιφάνεια σχεδίασης ενός αντικειμένου Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Επιστρέφει ένα RegionData που αντιπροσωπεύει τις πληροφορίες που περιγράφουν αυτό το Region. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Επιστρέφει έναν πίνακα δομών RectangleF που προσεγγίζουν αυτό το Region μετά την εφαρμογή της καθορισμένης μετασχηματισμού πίνακα. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Ενημερώνει αυτό το Region στην τομή του με το καθορισμένο GraphicsPath. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με τη δομή Rectangle που έχει καθοριστεί. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με τη δομή RectangleF που έχει καθοριστεί. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με το καθορισμένο Region. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Ελέγχει εάν αυτό το Region έχει κενό εσωτερικό στην καθορισμένη επιφάνεια σχεδίασης. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Ελέγχει εάν αυτό το Region έχει άπειρο εσωτερικό στην καθορισμένη επιφάνεια σχεδίασης. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Ελέγχει εάν η καθορισμένη δομή Point περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Ελέγχει εάν η καθορισμένη δομή PointF περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής Rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής RectangleF περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Ελέγχει εάν η καθορισμένη δομή Point περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Ελέγχει εάν η καθορισμένη δομή PointF περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής Rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής RectangleF περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region object όταν σχεδιάζεται με το καθορισμένο Graphics object. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Αρχικοποιεί αυτό το Region με κενό εσωτερικό. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Αρχικοποιεί αυτό το Region object με άπειρο εσωτερικό. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Μετασχηματίζει αυτό το Region με τον καθορισμένο Matrix. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Μετατοπίζει τις συντεταγμένες αυτού του Region κατά το καθορισμένο ποσό. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Μετατοπίζει τις συντεταγμένες αυτού του Region κατά το καθορισμένο ποσό. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με το καθορισμένο GraphicsPath. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με τη δομή Rectangle που έχει καθοριστεί. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με τη δομή RectangleF που έχει καθοριστεί. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Ενημερώνει αυτήν την Region στην ένωση του εαυτού της με τη συγκεκριμένη Region. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με το καθορισμένο GraphicsPath. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη δομή Rectangle. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη δομή RectangleF. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη Region. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


