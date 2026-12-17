---
title: "Δομή Point"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Δομή Aspose.Drawing.Point. Αντιπροσωπεύει ένα διατεταγμένο ζεύγος ακεραίων x και y συντεταγμένων που ορίζει ένα σημείο σε δισδιάστατο επίπεδο"
type: docs
weight: 900
url: /el/net/aspose.drawing/point/
---
## Point structure

Αναπαριστά ένα ταξινομημένο ζεύγος ακέραιων συντεταγμένων x και y που ορίζει ένα σημείο σε δισδιάστατο επίπεδο.

```csharp
public struct Point : IEquatable<Point>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Point](point/#constructor_1)(int) | Αρχικοποιεί μια νέα παρουσία της δομής `Point` χρησιμοποιώντας συντεταγμένες που καθορίζονται από μια ακέραια τιμή. |
| [Point](point/#constructor)(Size) | Αρχικοποιεί μια νέα παρουσία της δομής `Point` από ένα [`Size`](../size/) . |
| [Point](point/#constructor_2)(int, int) | Αρχικοποιεί μια νέα παρουσία της δομής `Point` με τις καθορισμένες συντεταγμένες. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το Point είναι κενό. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Λαμβάνει ή ορίζει την x-συντεταγμένη αυτού του Point. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Λαμβάνει ή ορίζει την y-συντεταγμένη αυτού του Point. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Προσθέτει το καθορισμένο Size στο καθορισμένο Point. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Μετατρέπει ένα [`PointF`](../pointf/) σε `Point` εκτελώντας λειτουργία στρογγυλοποίησης προς τα πάνω σε όλες τις συντεταγμένες. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Μετατρέπει το καθορισμένο PointF σε αντικείμενο Point στρογγυλοποιώντας τις τιμές του Point στον πλησιέστερο ακέραιο. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Μετατοπίζει ένα `Point` κατά το αρνητικό ενός δεδομένου [`Size`](../size/) . |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Μετατρέπει ένα PointF σε Point εκτελώντας λειτουργία αποκοπής σε όλες τις συντεταγμένες. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Καθορίζει εάν αυτό το Point περιέχει τις ίδιες συντεταγμένες με το καθορισμένο Object. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Δοκιμάζει εάν άλλη δομή `Point` έχει την ίδια θέση με αυτή τη δομή `Point`. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Επιστρέφει έναν κωδικό κατακερματισμού για αυτό το Point. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Μετατοπίζει αυτό το Point κατά το καθορισμένο Point. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Μετατοπίζει αυτό το Point κατά το καθορισμένο ποσό. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του `Point` σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator +](../../aspose.drawing/point/op_addition/) | Μετατοπίζει ένα `Point` κατά ένα δεδομένο [`Size`](../size/) . |
| [operator ==](../../aspose.drawing/point/op_equality/) | Συγκρίνει δύο αντικείμενα Point. Το αποτέλεσμα καθορίζει εάν οι τιμές των ιδιοτήτων X και Y των δύο αντικειμένων Point είναι ίσες. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Δημιουργεί ένα [`Size`](../size/) με τις συντεταγμένες του καθορισμένου `Point`. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Μετατρέπει τη δομή Point που καθορίζεται σε δομή PointF. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Συγκρίνει δύο αντικείμενα Point. Το αποτέλεσμα καθορίζει εάν οι τιμές των ιδιοτήτων X ή Y των δύο αντικειμένων Point είναι διαφορετικές. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Μετατοπίζει ένα `Point` κατά το αρνητικό ενός δεδομένου [`Size`](../size/) . |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Αναπαριστά ένα Point του οποίου οι τιμές X και Y είναι μηδέν. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


