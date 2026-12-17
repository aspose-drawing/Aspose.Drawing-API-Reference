---
title: "Απαρίθμηση ImageLockMode"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Απαρίθμηση System.Drawing.Imaging.ImageLockMode. Καθορίζει τις σημαίες που περνιούνται στην παράμετρο flags της μεθόδου LockBits. Η μέθοδος LockBits κλειδώνει ένα τμήμα μιας εικόνας ώστε να μπορείτε να διαβάσετε ή να γράψετε τα δεδομένα pixel."
type: docs
weight: 770
url: /el/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Καθορίζει τις σημαίες που περνιούνται στην παράμετρο flags της μεθόδου [`LockBits`](../../system.drawing/bitmap/lockbits/). Η μέθοδος [`LockBits`](../../system.drawing/bitmap/lockbits/) κλειδώνει ένα τμήμα μιας εικόνας ώστε να μπορείτε να διαβάσετε ή να γράψετε τα δεδομένα pixel.

```csharp
public enum ImageLockMode
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| ReadOnly | `1` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για ανάγνωση. |
| WriteOnly | `2` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για εγγραφή. |
| ReadWrite | `3` | Καθορίζει ότι ένα τμήμα της εικόνας είναι κλειδωμένο για ανάγνωση ή εγγραφή. |
| UserInputBuffer | `4` | Καθορίζει ότι η ενδιάμεση μνήμη που χρησιμοποιείται για την ανάγνωση ή εγγραφή δεδομένων pixel εκχωρείται από τον χρήστη. Εάν αυτή η σημαία είναι ενεργοποιημένη, η παράμετρος *flags* της μεθόδου [`LockBits`](../../system.drawing/bitmap/lockbits/) λειτουργεί ως παράμετρος εισόδου (και ενδεχομένως ως παράμετρος εξόδου). Εάν αυτή η σημαία είναι απενεργοποιημένη, η παράμετρος *flags* λειτουργεί μόνο ως παράμετρος εξόδου. |

### Δείτε επίσης

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


