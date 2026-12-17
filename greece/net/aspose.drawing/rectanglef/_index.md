---
title: "Δομή RectangleF"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.RectangleF struct. Αποθηκεύει ένα σύνολο τεσσάρων αριθμών κινητής υποδιαστολής που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου. Για πιο προχωρημένες λειτουργίες περιοχής χρησιμοποιήστε ένα αντικείμενο Region."
type: docs
weight: 1010
url: /el/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Αποθηκεύει ένα σύνολο τεσσάρων αριθμών κινητής υποδιαστολής που αντιπροσωπεύουν τη θέση και το μέγεθος ενός ορθογωνίου. Για πιο προχωρημένες λειτουργίες περιοχής, χρησιμοποιήστε ένα αντικείμενο Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Αρχικοποιεί ένα νέο στιγμιότυπο της δομής RectangleF με τη συγκεκριμένη θέση και μέγεθος. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Αρχικοποιεί ένα νέο στιγμιότυπο της δομής RectangleF με τη συγκεκριμένη θέση και μέγεθος. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Λαμβάνει τη συντεταγμένη y που είναι το άθροισμα του Y και του Height αυτής της δομής RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Λαμβάνει ή ορίζει το ύψος αυτής της δομής RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν η ιδιότητα Width ή Height αυτής της RectangleF έχει τιμή μηδέν. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Λαμβάνει τη συντεταγμένη x της αριστερής άκρης αυτής της δομής RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Λαμβάνει ή ορίζει τις συντεταγμένες της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Λαμβάνει τη συντεταγμένη x που είναι το άθροισμα του X και του Width αυτής της δομής RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος αυτής της RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Λαμβάνει τη συντεταγμένη y της άνω άκρης αυτής της δομής RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Λαμβάνει ή ορίζει το πλάτος αυτής της δομής RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Λαμβάνει ή ορίζει τη συντεταγμένη x της επάνω αριστερής γωνίας αυτής της δομής RectangleF. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Δημιουργεί μια δομή RectangleF με την πάνω αριστερή γωνία και την κάτω δεξιά γωνία στις καθορισμένες θέσεις. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Δημιουργεί και επιστρέφει ένα διογκωμένο αντίγραφο της συγκεκριμένης δομής RectangleF. Το αντίγραφο διογκώνεται κατά το καθορισμένο ποσό. Το αρχικό ορθογώνιο παραμένει αμετάβλητο. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Επιστρέφει μια δομή RectangleF που αντιπροσωπεύει την τομή δύο ορθογωνίων. Εάν δεν υπάρχει τομή, επιστρέφεται μια κενή RectangleF. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Δημιουργεί το μικρότερο δυνατό τρίτο ορθογώνιο που μπορεί να περιέχει και τα δύο ορθογώνια που σχηματίζουν ένωση. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Καθορίζει εάν το συγκεκριμένο σημείο περιέχεται μέσα σε αυτή τη δομή RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Καθορίζει εάν η ορθογώνια περιοχή που αντιπροσωπεύεται από *rect* περιέχεται πλήρως μέσα σε αυτή τη δομή RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Καθορίζει εάν το συγκεκριμένο σημείο περιέχεται μέσα σε αυτή τη δομή RectangleF. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Καθορίζει εάν το καθορισμένο Object είναι ίσο με αυτήν την περίπτωση. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Δοκιμάζει εάν άλλη δομή `RectangleF` έχει την ίδια θέση και μέγεθος με αυτή τη δομή `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Επιστρέφει έναν κωδικό κατακερματισμού για αυτήν την περίπτωση. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Μεγεθύνει αυτό το RectangleF κατά το καθορισμένο ποσό. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Μεγεθύνει αυτή τη δομή RectangleF κατά το καθορισμένο ποσό. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Αντικαθιστά αυτή τη δομή RectangleF με την τομή του εαυτού της και της καθορισμένης δομής RectangleF. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Καθορίζει εάν αυτό το rectangle τέμνει το *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Ρυθμίζει τη θέση αυτού του ορθογωνίου κατά το καθορισμένο ποσό. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του [`Rectangle`](../rectangle/) σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Δοκιμάζει εάν δύο δομές RectangleF έχουν ίση θέση και μέγεθος. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Μετατρέπει τη συγκεκριμένη δομή Rectangle σε δομή RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Δοκιμάζει εάν δύο δομές RectangleF διαφέρουν σε θέση ή μέγεθος. |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Αντιπροσωπεύει μια παρουσία της κλάσης RectangleF με τα μέλη της μη αρχικοποιημένα. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


