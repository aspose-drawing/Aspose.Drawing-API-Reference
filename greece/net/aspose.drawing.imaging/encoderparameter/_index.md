---
title: "Κλάση EncoderParameter"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Imaging.EncoderParameter class. Χρησιμοποιείται για τη μεταφορά μιας τιμής ή ενός πίνακα τιμών σε έναν κωδικοποιητή εικόνας"
type: docs
weight: 670
url: /el/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Χρησιμοποιείται για τη μεταφορά μιας τιμής ή ενός πίνακα τιμών σε έναν κωδικοποιητή εικόνας.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν μη-υπογεγραμμένο 8-bit ακέραιο. Ορίζει την ιδιότητα ValueType σε ValueTypeByte και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν πίνακα μη-υπογεγραμμένων 8-bit ακεραίων. Ορίζει την ιδιότητα ValueType σε ValueTypeByte και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν 64-bit ακέραιο. Ορίζει την ιδιότητα ValueType σε ValueTypeLong (32 bits) και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν πίνακα 64-bit ακεραίων. Ορίζει την ιδιότητα ValueType σε ValueTypeLong (32-bit) και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν 16-bit ακέραιο. Ορίζει την ιδιότητα ValueType σε ValueTypeShort και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν πίνακα 16-bit ακεραίων. Ορίζει την ιδιότητα ValueType σε ValueTypeShort και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και μια αλφαριθμητική συμβολοσειρά. Η συμβολοσειρά μετατρέπεται σε συμβολοσειρά ASCII με τερματισμό null πριν αποθηκευτεί στο αντικείμενο EncoderParameter. Ορίζει την ιδιότητα ValueType σε ValueTypeAscii και ορίζει την ιδιότητα NumberOfValues στο μήκος της συμβολοσειράς ASCII συμπεριλαμβανομένου του τερματιστή NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και μία 8-bit τιμή. Ορίζει την ιδιότητα ValueType σε ValueTypeUndefined ή ValueTypeByte και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και έναν πίνακα byte. Ορίζει την ιδιότητα ValueType σε ValueTypeUndefined ή ValueTypeByte και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και ένα ζεύγος 32-bit ακεραίων. Το ζεύγος ακεραίων αντιπροσωπεύει ένα κλάσμα, με τον πρώτο ακέραιο να είναι ο αριθμητής και τον δεύτερο τον παρονομαστή. Ορίζει την ιδιότητα ValueType σε ValueTypeRational και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και δύο πίνακες 32-bit ακεραίων. Οι δύο πίνακες αντιπροσωπεύουν έναν πίνακα κλασμάτων. Ορίζει την ιδιότητα ValueType σε ValueTypeRational και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα *numerator*, ο οποίος πρέπει να είναι ίσος με τον αριθμό των στοιχείων του πίνακα *denominator*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και ένα ζεύγος 64-bit ακεραίων. Το ζεύγος ακεραίων αντιπροσωπεύει ένα εύρος ακεραίων, με τον πρώτο ακέραιο να είναι ο μικρότερος αριθμός στο εύρος και τον δεύτερο τον μεγαλύτερο αριθμό στο εύρος. Ορίζει την ιδιότητα ValueType σε ValueTypeLongRange και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και δύο πίνακες 64-bit ακεραίων. Οι δύο πίνακες αντιπροσωπεύουν ένα σύνολο ακεραίων εύρους. Ορίζει την ιδιότητα ValueType σε ValueTypeLongRange και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα *rangebegin*, ο οποίος πρέπει να είναι ίσος με τον αριθμό των στοιχείων του πίνακα *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και τρία ακέραια που καθορίζουν τον αριθμό των τιμών, τον τύπο δεδομένων των τιμών και έναν δείκτη στις τιμές που αποθηκεύονται στο αντικείμενο EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και τέσσερα 32-bit ακέραια. Τα τέσσερα ακέραια αντιπροσωπεύουν ένα εύρος κλασμάτων. Τα πρώτα δύο ακέραια αντιπροσωπεύουν το μικρότερο κλάσμα στο εύρος, ενώ τα υπόλοιπα δύο ακέραια αντιπροσωπεύουν το μεγαλύτερο κλάσμα στο εύρος. Ορίζει την ιδιότητα ValueType σε ValueTypeRationalRange και ορίζει την ιδιότητα NumberOfValues σε 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Αρχικοποιεί μια νέα παρουσία της κλάσης `EncoderParameter` με το καθορισμένο αντικείμενο Encoder και τέσσερις πίνακες 32-bit ακεραίων. Οι τέσσερις πίνακες αντιπροσωπεύουν ένα σύνολο λογικών εύρων. Ένα λογικό εύρος είναι το σύνολο όλων των κλασμάτων από μια ελάχιστη κλασματική τιμή έως μια μέγιστη κλασματική τιμή. Ορίζει την ιδιότητα ValueType σε ValueTypeRationalRange και ορίζει την ιδιότητα NumberOfValues στον αριθμό των στοιχείων του πίνακα *numerator1*, ο οποίος πρέπει να είναι ίσος με τον αριθμό των στοιχείων των άλλων τριών πινάκων. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Λαμβάνει ή ορίζει το αντικείμενο Encoder που συσχετίζεται με αυτό το αντικείμενο EncoderParameter. Το αντικείμενο Encoder περιλαμβάνει το παγκοσμίως μοναδικό αναγνωριστικό (GUID) που καθορίζει την κατηγορία (π.χ. Quality, ColorDepth ή Compression) της παραμέτρου που αποθηκεύεται σε αυτό το αντικείμενο EncoderParameter. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Λαμβάνει τον αριθμό των στοιχείων στον πίνακα τιμών που αποθηκεύεται σε αυτό το αντικείμενο EncoderParameter. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το αντικείμενο EncoderParameter. |

### Δείτε επίσης

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


