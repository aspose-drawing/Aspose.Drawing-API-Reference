---
title: "Δομή Rectangle"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Rectangle struct. Αποθηκεύει ένα σύνολο τεσσάρων ακεραίων που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου"
type: docs
weight: 1000
url: /el/net/aspose.drawing/rectangle/
---
## Rectangle structure

Αποθηκεύει ένα σύνολο τεσσάρων ακεραίων που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Αρχικοποιεί μια νέα παρουσία της δομής `Rectangle` με τη καθορισμένη θέση και μέγεθος. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Αρχικοποιεί μια νέα παρουσία της δομής Rectangle με την καθορισμένη θέση και μέγεθος. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Λαμβάνει τη συντεταγμένη y που είναι το άθροισμα των τιμών των ιδιοτήτων Y και Height αυτής της δομής Rectangle. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Λαμβάνει ή ορίζει το ύψος αυτής της δομής Rectangle. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν όλες οι αριθμητικές ιδιότητες αυτού του `Rectangle` έχουν τιμές μηδέν. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Λαμβάνει τη συντεταγμένη x της αριστερής άκρης αυτής της δομής Rectangle. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Λαμβάνει ή ορίζει τις συντεταγμένες της επάνω‑αριστερής γωνίας αυτής της δομής Rectangle. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Λαμβάνει τη συντεταγμένη x που είναι το άθροισμα των τιμών των ιδιοτήτων X και Width αυτής της δομής Rectangle. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος αυτού του Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Λαμβάνει τη συντεταγμένη y του άνω άκρου αυτής της δομής Rectangle. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Λαμβάνει ή ορίζει το πλάτος αυτής της δομής Rectangle. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής Rectangle. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη y της επάνω αριστερής γωνίας αυτής της δομής Rectangle. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Μετατρέπει τη συγκεκριμένη δομή RectangleF σε δομή Rectangle στρογγυλοποιώντας τις τιμές του RectangleF προς τα επόμενα μεγαλύτερα ακέραια. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Δημιουργεί μια δομή Rectangle με τις καθορισμένες θέσεις των άκρων. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Δημιουργεί ένα `Rectangle` που φουσκώνει κατά το καθορισμένο ποσό. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Επιστρέφει μια τρίτη δομή Rectangle που αντιπροσωπεύει τη διατομή δύο άλλων δομών Rectangle. Εάν δεν υπάρχει διατομή, επιστρέφεται ένα κενό Rectangle. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Μετατρέπει το καθορισμένο RectangleF σε Rectangle στρογγυλοποιώντας τις τιμές του RectangleF στο πλησιέστερο ακέραιο. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Μετατρέπει το καθορισμένο RectangleF σε Rectangle περικόπτοντας τις τιμές του RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Λαμβάνει μια δομή Rectangle που περιέχει την ένωση δύο δομών Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Καθορίζει εάν το καθορισμένο σημείο περιέχεται μέσα σε αυτή τη δομή Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Καθορίζει εάν η ορθογώνια περιοχή που αντιπροσωπεύεται από *rect* περιέχεται πλήρως μέσα στην ορθογώνια περιοχή που αντιπροσωπεύεται από αυτό το `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Καθορίζει εάν το καθορισμένο σημείο περιέχεται μέσα σε αυτή τη δομή Rectangle. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Δοκιμάζει εάν το obj είναι μια δομή Rectangle με την ίδια θέση και μέγεθος με αυτή τη δομή Rectangle. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Δοκιμάζει εάν η άλλη δομή `Rectangle` έχει την ίδια θέση και μέγεθος με αυτή τη δομή `Rectangle`. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Επιστρέφει τον κωδικό κατακερματισμού (hash code) για αυτή τη δομή Rectangle. Για πληροφορίες σχετικά με τη χρήση των κωδικών κατακερματισμού, δείτε το GetHashCode . |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Μεγαλώνει αυτό το Rectangle κατά το καθορισμένο ποσό. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Μεγαλώνει αυτό το Rectangle κατά το καθορισμένο ποσό. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Αντικαθιστά αυτό το Rectangle με τη διατομή του με τον καθορισμένο Rectangle. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Καθορίζει εάν αυτό το rectangle τέμνει το *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του `Rectangle` σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Δοκιμάζει εάν δύο δομές Rectangle έχουν ίση θέση και μέγεθος. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Δοκιμάζει εάν δύο δομές Rectangle διαφέρουν σε θέση ή μέγεθος. |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Αναπαριστά μια δομή Rectangle με τις ιδιότητές της ακαθόριστες. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


