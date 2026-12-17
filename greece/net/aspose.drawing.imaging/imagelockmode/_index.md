---
title: "Απαρίθμηση ImageLockMode"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Καθορίζει τις σημαίες που περνιούνται στην παράμετρο flags της μεθόδου LockBits. Η μέθοδος LockBits κλειδώνει ένα τμήμα μιας εικόνας ώστε να μπορείτε να διαβάζετε ή να γράφετε τα δεδομένα pixel."
type: docs
weight: 750
url: /el/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Καθορίζει τις σημαίες που περνιούνται στην παράμετρο flags της μεθόδου [`LockBits`](../../aspose.drawing/bitmap/lockbits/). Η μέθοδος [`LockBits`](../../aspose.drawing/bitmap/lockbits/) κλειδώνει ένα τμήμα μιας εικόνας ώστε να μπορείτε να διαβάζετε ή να γράφετε τα δεδομένα pixel.

```csharp
public enum ImageLockMode
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| ReadOnly | `1` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για ανάγνωση. |
| WriteOnly | `2` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για εγγραφή. |
| ReadWrite | `3` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για ανάγνωση ή εγγραφή. |
| UserInputBuffer | `4` | Καθορίζει ότι η μνήμη buffer που χρησιμοποιείται για την ανάγνωση ή εγγραφή δεδομένων pixel κατανεμημένη από τον χρήστη. Εάν αυτή η σημαία είναι ενεργοποιημένη, η παράμετρος *flags* της μεθόδου [`LockBits`](../../aspose.drawing/bitmap/lockbits/) λειτουργεί ως παράμετρος εισόδου (και πιθανώς ως παράμετρος εξόδου). Εάν αυτή η σημαία καθαριστεί, τότε η παράμετρος *flags* λειτουργεί μόνο ως παράμετρος εξόδου. |

### Δείτε επίσης

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


