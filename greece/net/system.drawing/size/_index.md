---
title: "Δομή Size"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Δομή System.Drawing.Size. Αποθηκεύει ένα ταξινομημένο ζεύγος ακεραίων, συνήθως το πλάτος και το ύψος ενός ορθογωνίου."
type: docs
weight: 1040
url: /el/net/system.drawing/size/
---
## Size structure

Αποθηκεύει ένα ταξινομημένο ζεύγος ακεραίων, συνήθως το πλάτος και το ύψος ενός ορθογωνίου.

```csharp
public struct Size : IEquatable<Size>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Αρχικοποιεί μια νέα παρουσία της δομής `Size` από το καθορισμένο Point. |
| [Size](size/#constructor)(int, int) | Αρχικοποιεί μια νέα παρουσία της δομής `Size` από τις καθορισμένες διαστάσεις. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Αποκτά ή ορίζει το κάθετο συστατικό αυτής της Size. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Αποκτά μια τιμή που υποδεικνύει εάν αυτή η Size έχει πλάτος και ύψος ίσο με 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | Αποκτά ή ορίζει το οριζόντιο συστατικό αυτής της Size. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Προσθέτει το πλάτος και το ύψος μιας δομής Size στο πλάτος και το ύψος μιας άλλης δομής Size. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Μετατρέπει τη καθορισμένη δομή SizeF σε δομή Size στρογγυλοποιώντας τις τιμές της δομής Size προς τα επόμενα υψηλότερα ακέραια. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Μετατρέπει τη καθορισμένη δομή SizeF σε δομή Size στρογγυλοποιώντας τις τιμές της δομής SizeF στα πλησιέστερα ακέραια. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Αφαιρεί το πλάτος και το ύψος μιας δομής Size από το πλάτος και το ύψος μιας άλλης δομής Size. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Μετατρέπει τη καθορισμένη δομή SizeF σε δομή Size περικοπώντας τις τιμές της δομής SizeF προς τα επόμενα χαμηλότερα ακέραια. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Δοκιμάζει για να δει εάν το καθορισμένο αντικείμενο είναι ένα Size με τις ίδιες διαστάσεις με αυτό το Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Δοκιμάζει εάν η άλλη δομή `Size` έχει το ίδιο μέγεθος με αυτή τη δομή `Size`. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Επιστρέφει έναν κωδικό κατακερματισμού για αυτή τη δομή Size. |
| override [ToString](../../system.drawing/size/tostring/)() | Μετατρέπει τα χαρακτηριστικά αυτού του `Size` σε μια αναγνώσιμη από άνθρωπο συμβολοσειρά. |
| [operator +](../../system.drawing/size/op_addition/) | Προσθέτει το πλάτος και το ύψος μιας δομής Size στο πλάτος και το ύψος μιας άλλης δομής Size. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Διαιρεί το `Size` με έναν Int32 παράγοντας `Size`. (2 τελεστές) |
| [operator ==](../../system.drawing/size/op_equality/) | Δοκιμάζει εάν δύο δομές Size είναι ίσες. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Μετατρέπει το καθορισμένο Size σε Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Μετατρέπει το καθορισμένο Size σε SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Δοκιμάζει εάν δύο δομές Size είναι διαφορετικές. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Πολλαπλασιάζει ένα `Size` με έναν Int32 παράγοντας `Size`. (4 τελεστές) |
| [operator -](../../system.drawing/size/op_subtraction/) | Αφαιρεί το πλάτος και το ύψος μιας δομής Size από το πλάτος και το ύψος μιας άλλης δομής Size. |

## Πεδία

| Όνομα | Περιγραφή |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Λαμβάνει μια δομή Size που έχει τιμές Height και Width ίσες με 0. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


