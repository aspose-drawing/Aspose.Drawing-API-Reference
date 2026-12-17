---
title: "Κλάση Pen"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Pen. Ορίζει ένα αντικείμενο που χρησιμοποιείται για τη σχεδίαση γραμμών και καμπυλών."
type: docs
weight: 880
url: /el/net/system.drawing/pen/
---
## Pen class

Ορίζει ένα αντικείμενο που χρησιμοποιείται για τη σχεδίαση γραμμών και καμπυλών.

```csharp
public class Pen : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Pen` με το καθορισμένο Brush. |
| [Pen](pen/#constructor_2)(Color) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Pen` με το καθορισμένο Color. |
| [Pen](pen/#constructor_1)(Brush, float) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης Pen με το καθορισμένο Brush και Width. |
| [Pen](pen/#constructor_3)(Color, float) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης Pen με τις καθορισμένες ιδιότητες Color και Width. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Αποκτά ή ορίζει την ευθυγράμμιση για αυτό το Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Αποκτά ή ορίζει το Brush που καθορίζει τα χαρακτηριστικά αυτού του Pen. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Αποκτά ή ορίζει το χρώμα αυτού του Pen. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Αποκτά ή ορίζει έναν πίνακα τιμών που καθορίζει ένα σύνθετο Pen. Ένα σύνθετο Pen σχεδιάζει μια σύνθετη γραμμή που αποτελείται από παράλληλες γραμμές και κενά. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Αποκτά ή ορίζει μια προσαρμοσμένη άκρη (cap) για χρήση στο τέλος των γραμμών που σχεδιάζονται με αυτό το Pen. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Αποκτά ή ορίζει μια προσαρμοσμένη άκρη (cap) για χρήση στην αρχή των γραμμών που σχεδιάζονται με αυτό το Pen. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Αποκτά ή ορίζει το στυλ άκρης (cap) που χρησιμοποιείται στο τέλος των παύλων που σχηματίζουν τις διακεκομμένες γραμμές που σχεδιάζονται με αυτό το Pen. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Αποκτά ή ορίζει την απόσταση από την αρχή μιας γραμμής μέχρι την αρχή του μοτίβου παύλας. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Αποκτά ή ορίζει έναν πίνακα προσαρμοσμένων παύλων και κενών. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Αποκτά ή ορίζει το στυλ που χρησιμοποιείται για τις διακεκομμένες γραμμές που σχεδιάζονται με αυτό το Pen. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Αποκτά ή ορίζει το στυλ άκρης (cap) που χρησιμοποιείται στο τέλος των γραμμών που σχεδιάζονται με αυτό το Pen. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Αποκτά ή ορίζει το στυλ σύνδεσης (join) για τα άκρα δύο διαδοχικών γραμμών που σχεδιάζονται με αυτό το Pen. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Αποκτά ή ορίζει το όριο του πάχους της σύνδεσης σε μια γωνία μύτης (mitered). |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Αποκτά το στυλ των γραμμών που σχεδιάζονται με αυτό το Pen. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Αποκτά ή ορίζει το στυλ άκρης (cap) που χρησιμοποιείται στην αρχή των γραμμών που σχεδιάζονται με αυτό το Pen. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Αποκτά ή ορίζει ένα αντίγραφο του γεωμετρικού μετασχηματισμού για αυτό το Pen. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Αποκτά ή ορίζει το πλάτος αυτού του Pen, σε μονάδες του αντικειμένου Graphics που χρησιμοποιείται για τη σχεδίαση. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του Pen. |
| [Dispose](../../system.drawing/pen/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το `Pen`. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Πολλαπλασιάζει τον πίνακα μετασχηματισμού για αυτό το `Pen` με τον καθορισμένο Matrix. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Πολλαπλασιάζει τον πίνακα μετασχηματισμού για αυτό το `Pen` με τον καθορισμένο Matrix με τη συγκεκριμένη σειρά. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Επαναφέρει τον γεωμετρικό πίνακα μετασχηματισμού για αυτό το `Pen` στην ταυτότητα. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Περιστρέφει τον τοπικό γεωμετρικό μετασχηματισμό κατά τη συγκεκριμένη γωνία. Αυτή η μέθοδος προσθέτει την περιστροφή στην αρχή του μετασχηματισμού. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Περιστρέφει τον τοπικό γεωμετρικό μετασχηματισμό κατά τη συγκεκριμένη γωνία με τη συγκεκριμένη σειρά. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Κλιμακώνει τον τοπικό γεωμετρικό μετασχηματισμό με τους καθορισμένους παράγοντες. Αυτή η μέθοδος προσθέτει τον πίνακα κλιμάκωσης στην αρχή του μετασχηματισμού. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Κλιμακώνει τον τοπικό γεωμετρικό μετασχηματισμό με τους καθορισμένους παράγοντες με τη συγκεκριμένη σειρά. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Ορίζει τις τιμές που καθορίζουν το στυλ του καπάκιου που χρησιμοποιείται για το τέλος των γραμμών που σχεδιάζονται από αυτό το `Pen`. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Μετατοπίζει τον τοπικό γεωμετρικό μετασχηματισμό κατά τις καθορισμένες διαστάσεις. Αυτή η μέθοδος προσθέτει τη μετάφραση στην αρχή του μετασχηματισμού. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Μετατοπίζει τον τοπικό γεωμετρικό μετασχηματισμό κατά τις καθορισμένες διαστάσεις με τη συγκεκριμένη σειρά. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


