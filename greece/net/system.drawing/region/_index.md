---
title: "Κλάση Region"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "System.Drawing.Region class. Περιγράφει το εσωτερικό ενός γραφικού σχήματος που αποτελείται από ορθογώνια και διαδρομές. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 1020
url: /el/net/system.drawing/region/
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
| [Clone](../../system.drawing/region/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του Region. |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα του καθορισμένου GraphicsPath που δεν τέμνει αυτό το Region. |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα της καθορισμένης δομής Rectangle που δεν τέμνει αυτό το Region. |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα της καθορισμένης δομής RectangleF που δεν τέμνει αυτό το Region. |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | Ενημερώνει αυτό το Region ώστε να περιέχει το τμήμα του καθορισμένου Region που δεν τέμνει αυτό το Region. |
| [Dispose](../../system.drawing/region/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιεί αυτό το Region. |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | Δοκιμάζει αν το καθορισμένο Region είναι πανομοιότυπο με αυτό το Region στην καθορισμένη επιφάνεια σχεδίασης. |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει το καθορισμένο GraphicsPath. |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει τη καθορισμένη δομή Rectangle. |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει τη καθορισμένη δομή RectangleF. |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | Ενημερώνει αυτό το Region ώστε να περιέχει μόνο το τμήμα του εσωτερικού του που δεν τέμνει το καθορισμένο Region. |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Λαμβάνει μια δομή RectangleF που αντιπροσωπεύει ένα ορθογώνιο που περιορίζει αυτό το Region στην επιφάνεια σχεδίασης ενός αντικειμένου Graphics. |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | Επιστρέφει ένα RegionData που αντιπροσωπεύει τις πληροφορίες που περιγράφουν αυτό το Region. |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | Επιστρέφει έναν πίνακα δομών RectangleF που προσεγγίζουν αυτό το Region μετά την εφαρμογή της καθορισμένης μετασχηματισμού πίνακα. |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | Ενημερώνει αυτό το Region στην τομή του με το καθορισμένο GraphicsPath. |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με τη δομή Rectangle που έχει καθοριστεί. |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με τη δομή RectangleF που έχει καθοριστεί. |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | Ενημερώνει αυτό το Region ώστε να είναι η τομή του με το καθορισμένο Region. |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | Ελέγχει εάν αυτό το Region έχει κενό εσωτερικό στην καθορισμένη επιφάνεια σχεδίασης. |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | Ελέγχει εάν αυτό το Region έχει άπειρο εσωτερικό στην καθορισμένη επιφάνεια σχεδίασης. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | Ελέγχει εάν η καθορισμένη δομή Point περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | Ελέγχει εάν η καθορισμένη δομή PointF περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής Rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής RectangleF περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | Ελέγχει εάν η καθορισμένη δομή Point περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | Ελέγχει εάν η καθορισμένη δομή PointF περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής Rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα της καθορισμένης δομής RectangleF περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | Ελέγχει εάν το καθορισμένο σημείο περιέχεται σε αυτό το Region object όταν σχεδιάζεται με το καθορισμένο Graphics object. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | Ελέγχει εάν οποιοδήποτε τμήμα του καθορισμένου rectangle περιέχεται σε αυτό το Region όταν σχεδιάζεται με το καθορισμένο Graphics. |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | Αρχικοποιεί αυτό το Region με κενό εσωτερικό. |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | Αρχικοποιεί αυτό το Region object με άπειρο εσωτερικό. |
| [Transform](../../system.drawing/region/transform/)(Matrix) | Μετασχηματίζει αυτό το Region με τον καθορισμένο Matrix. |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | Μετατοπίζει τις συντεταγμένες αυτού του Region κατά το καθορισμένο ποσό. |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | Μετατοπίζει τις συντεταγμένες αυτού του Region κατά το καθορισμένο ποσό. |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με το καθορισμένο GraphicsPath. |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με τη δομή Rectangle που έχει καθοριστεί. |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | Ενημερώνει αυτό το Region ώστε να είναι η ένωση του με τη δομή RectangleF που έχει καθοριστεί. |
| [Union](../../system.drawing/region/union/#union_3)(Region) | Ενημερώνει αυτήν την Region στην ένωση του εαυτού της με τη συγκεκριμένη Region. |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με το καθορισμένο GraphicsPath. |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη δομή Rectangle. |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη δομή RectangleF. |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | Ενημερώνει αυτήν την Region στην ένωση μείον τη διασταύρωση του εαυτού της με τη συγκεκριμένη Region. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


