---
title: "Δομή Rectangle"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Δομή System.Drawing.Rectangle. Αποθηκεύει ένα σύνολο τεσσάρων ακεραίων που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου."
type: docs
weight: 1000
url: /el/net/system.drawing/rectangle/
---
## Rectangle structure

Αποθηκεύει ένα σύνολο τεσσάρων ακεραίων που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Αρχικοποιεί μια νέα παρουσία της δομής `Rectangle` με τη καθορισμένη θέση και μέγεθος. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Αρχικοποιεί μια νέα παρουσία της δομής Rectangle με την καθορισμένη θέση και μέγεθος. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Λαμβάνει τη συντεταγμένη y που είναι το άθροισμα των τιμών των ιδιοτήτων Y και Height αυτής της δομής Rectangle. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Λαμβάνει ή ορίζει το ύψος αυτής της δομής Rectangle. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν όλες οι αριθμητικές ιδιότητες αυτού του `Rectangle` έχουν τιμές μηδέν. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Λαμβάνει τη συντεταγμένη x της αριστερής άκρης αυτής της δομής Rectangle. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Λαμβάνει ή ορίζει τις συντεταγμένες της επάνω‑αριστερής γωνίας αυτής της δομής Rectangle. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Λαμβάνει τη συντεταγμένη x που είναι το άθροισμα των τιμών των ιδιοτήτων X και Width αυτής της δομής Rectangle. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος αυτού του Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Λαμβάνει τη συντεταγμένη y του άνω άκρου αυτής της δομής Rectangle. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Λαμβάνει ή ορίζει το πλάτος αυτής της δομής Rectangle. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής Rectangle. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη y της επάνω αριστερής γωνίας αυτής της δομής Rectangle. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Μετατρέπει τη συγκεκριμένη δομή RectangleF σε δομή Rectangle στρογγυλοποιώντας τις τιμές του RectangleF προς τα επόμενα μεγαλύτερα ακέραια. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Δημιουργεί μια δομή Rectangle με τις καθορισμένες θέσεις των άκρων. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Δημιουργεί ένα `Rectangle` που φουσκώνει κατά το καθορισμένο ποσό. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Επιστρέφει μια τρίτη δομή Rectangle που αντιπροσωπεύει τη διατομή δύο άλλων δομών Rectangle. Εάν δεν υπάρχει διατομή, επιστρέφεται ένα κενό Rectangle. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Μετατρέπει το καθορισμένο RectangleF σε Rectangle στρογγυλοποιώντας τις τιμές του RectangleF στο πλησιέστερο ακέραιο. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Μετατρέπει το καθορισμένο RectangleF σε Rectangle περικόπτοντας τις τιμές του RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Λαμβάνει μια δομή Rectangle που περιέχει την ένωση δύο δομών Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Καθορίζει εάν το καθορισμένο σημείο περιέχεται μέσα σε αυτή τη δομή Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Καθορίζει εάν η ορθογώνια περιοχή που αντιπροσωπεύεται από *rect* περιέχεται πλήρως μέσα στην ορθογώνια περιοχή που αντιπροσωπεύεται από αυτό το `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Καθορίζει εάν το καθορισμένο σημείο περιέχεται μέσα σε αυτή τη δομή Rectangle. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Δοκιμάζει εάν το obj είναι μια δομή Rectangle με την ίδια θέση και μέγεθος με αυτή τη δομή Rectangle. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Δοκιμάζει εάν η άλλη δομή `Rectangle` έχει την ίδια θέση και μέγεθος με αυτή τη δομή `Rectangle`. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Επιστρέφει τον κωδικό κατακερματισμού (hash code) για αυτή τη δομή Rectangle. Για πληροφορίες σχετικά με τη χρήση των κωδικών κατακερματισμού, δείτε το GetHashCode . |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Μεγαλώνει αυτό το Rectangle κατά το καθορισμένο ποσό. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Μεγαλώνει αυτό το Rectangle κατά το καθορισμένο ποσό. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Αντικαθιστά αυτό το Rectangle με τη διατομή του με τον καθορισμένο Rectangle. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Καθορίζει εάν αυτό το rectangle τέμνει το *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του `Rectangle` σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Δοκιμάζει εάν δύο δομές Rectangle έχουν ίση θέση και μέγεθος. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Δοκιμάζει εάν δύο δομές Rectangle διαφέρουν σε θέση ή μέγεθος. |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Αναπαριστά μια δομή Rectangle με τις ιδιότητές της ακαθόριστες. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


