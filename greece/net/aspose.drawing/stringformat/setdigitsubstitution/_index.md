---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "StringFormat μέθοδος. Καθορίζει τη γλώσσα και τη μέθοδο που θα χρησιμοποιηθούν όταν τα τοπικά ψηφία αντικαθίστανται από δυτικά ψηφία"
type: docs
weight: 140
url: /el/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Καθορίζει τη γλώσσα και τη μέθοδο που θα χρησιμοποιηθούν όταν οι τοπικοί αριθμοί αντικαθίστανται από δυτικούς αριθμούς.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γλώσσα | Int32 | Ένα αναγνωριστικό γλώσσας National Language Support (NLS) που προσδιορίζει τη γλώσσα που θα χρησιμοποιηθεί όταν τα τοπικά ψηφία αντικαθίστανται από δυτικά ψηφία. Μπορείτε να περάσετε την ιδιότητα LCID ενός αντικειμένου CultureInfo ως το αναγνωριστικό γλώσσας NLS. Για παράδειγμα, υποθέστε ότι δημιουργείτε ένα αντικείμενο CultureInfo περνώντας τη συμβολοσειρά `"ar-EG"` σε έναν κατασκευαστή CultureInfo. Εάν περάσετε την ιδιότητα LCID εκείνου του αντικειμένου CultureInfo μαζί με Traditional στη μέθοδο Int32,StringDigitSubstitute), τότε τα αραβικά-ινδικά ψηφία θα αντικατασταθούν από δυτικά ψηφία κατά την εμφάνιση. |
| αντικατάσταση | StringDigitSubstitute | Ένα στοιχείο της απαρίθμησης StringDigitSubstitute που καθορίζει πώς εμφανίζονται τα ψηφία. |

### Δείτε επίσης

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


