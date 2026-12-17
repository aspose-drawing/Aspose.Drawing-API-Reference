---
title: "Δομή RectangleF"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Δομή System.Drawing.RectangleF. Αποθηκεύει ένα σύνολο τεσσάρων αριθμών κινητής υποδιαστολής που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου. Για πιο προχωρημένες λειτουργίες περιοχής χρησιμοποιήστε ένα αντικείμενο Region."
type: docs
weight: 1010
url: /el/net/system.drawing/rectanglef/
---
## RectangleF structure

Αποθηκεύει ένα σύνολο τεσσάρων αριθμών κινητής υποδιαστολής που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου. Για πιο προχωρημένες λειτουργίες περιοχής, χρησιμοποιήστε ένα αντικείμενο Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Αρχικοποιεί ένα νέο στιγμιότυπο της δομής RectangleF με τη συγκεκριμένη θέση και μέγεθος. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Αρχικοποιεί ένα νέο στιγμιότυπο της δομής RectangleF με τη συγκεκριμένη θέση και μέγεθος. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Λαμβάνει τη συντεταγμένη y που είναι το άθροισμα του Y και του Height αυτής της δομής RectangleF. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Λαμβάνει ή ορίζει το ύψος αυτής της δομής RectangleF. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν η ιδιότητα Width ή Height αυτής της RectangleF έχει τιμή μηδέν. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Λαμβάνει τη συντεταγμένη x της αριστερής άκρης αυτής της δομής RectangleF. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Λαμβάνει ή ορίζει τις συντεταγμένες της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Λαμβάνει τη συντεταγμένη x που είναι το άθροισμα του X και του Width αυτής της δομής RectangleF. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος αυτής της RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Λαμβάνει τη συντεταγμένη y της άνω άκρης αυτής της δομής RectangleF. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Λαμβάνει ή ορίζει το πλάτος αυτής της δομής RectangleF. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Δημιουργεί μια δομή RectangleF με την πάνω αριστερή γωνία και την κάτω δεξιά γωνία στις καθορισμένες θέσεις. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Δημιουργεί και επιστρέφει ένα διογκωμένο αντίγραφο της συγκεκριμένης δομής RectangleF. Το αντίγραφο διογκώνεται κατά το καθορισμένο ποσό. Το αρχικό ορθογώνιο παραμένει αμετάβλητο. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Επιστρέφει μια δομή RectangleF που αντιπροσωπεύει την τομή δύο ορθογωνίων. Εάν δεν υπάρχει τομή, επιστρέφεται μια κενή RectangleF. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Δημιουργεί το μικρότερο δυνατό τρίτο ορθογώνιο που μπορεί να περιέχει και τα δύο ορθογώνια που σχηματίζουν ένωση. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Καθορίζει εάν το συγκεκριμένο σημείο περιέχεται μέσα σε αυτή τη δομή RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Καθορίζει εάν η ορθογώνια περιοχή που αντιπροσωπεύεται από *rect* περιέχεται πλήρως μέσα σε αυτή τη δομή RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Καθορίζει εάν το συγκεκριμένο σημείο περιέχεται μέσα σε αυτή τη δομή RectangleF. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Καθορίζει εάν το καθορισμένο Object είναι ίσο με αυτήν την περίπτωση. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Δοκιμάζει εάν άλλη δομή `RectangleF` έχει την ίδια θέση και μέγεθος με αυτή τη δομή `RectangleF`. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Επιστρέφει έναν κωδικό κατακερματισμού για αυτήν την περίπτωση. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Μεγεθύνει αυτό το RectangleF κατά το καθορισμένο ποσό. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Μεγεθύνει αυτή τη δομή RectangleF κατά το καθορισμένο ποσό. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Αντικαθιστά αυτή τη δομή RectangleF με την τομή του εαυτού της και της καθορισμένης δομής RectangleF. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Καθορίζει εάν αυτό το rectangle τέμνει το *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του [`Rectangle`](../rectangle/) σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | Δοκιμάζει εάν δύο δομές RectangleF έχουν ίση θέση και μέγεθος. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Μετατρέπει τη συγκεκριμένη δομή Rectangle σε δομή RectangleF. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | Δοκιμάζει εάν δύο δομές RectangleF διαφέρουν σε θέση ή μέγεθος. |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Αντιπροσωπεύει μια παρουσία της κλάσης RectangleF με τα μέλη της μη αρχικοποιημένα. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


