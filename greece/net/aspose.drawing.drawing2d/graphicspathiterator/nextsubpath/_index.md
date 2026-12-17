---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPathIterator. Μετακινεί το GraphicsPathIterator στην επόμενη υποδιαδρομή της διαδρομής. Ο αρχικός δείκτης και ο τελικός δείκτης της επόμενης υποδιαδρομής περιέχονται στις παραμέτρους out."
type: docs
weight: 100
url: /el/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Μετακινεί το [`GraphicsPathIterator`](../) στην επόμενη υποδιαδρομή της διαδρομής. Ο αρχικός δείκτης και ο τελικός δείκτης της επόμενης υποδιαδρομής περιέχονται στις παραμέτρους [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| startIndex | Int32& | [out] Λαμβάνει το αρχικό δείκτη της επόμενης υποδιαδρομής. |
| endIndex | Int32& | [out] Λαμβάνει το τελικό δείκτη της επόμενης υποδιαδρομής. |
| isClosed | Boolean& | [out] Δείχνει εάν η υποδιαδρομή είναι κλειστή. |

### Τιμή Επιστροφής

Ο αριθμός των σημείων δεδομένων στη ανακτημένη μορφή (υποδιαδρομή). Εάν δεν υπάρχουν άλλες μορφές για ανάκτηση, επιστρέφεται το μηδέν.

### Δείτε επίσης

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Αποκτά την επόμενη μορφή (υποδιαδρομή) από τη σχετική διαδρομή αυτού του [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| path | GraphicsPath | Ένα [`GraphicsPath`](../../graphicspath/) του οποίου τα σημεία δεδομένων θα ρυθμιστούν ώστε να ταιριάζουν με τα σημεία δεδομένων της ανακτημένης μορφής (υποδιαδρομής) για αυτόν τον επαναλήπτη. |
| isClosed | Boolean& | [out] Δείχνει εάν η τρέχουσα υποδιαδρομή είναι κλειστή. Είναι true εάν η μορφή είναι κλειστή, διαφορετικά είναι false. |

### Τιμή Επιστροφής

Ο αριθμός των σημείων δεδομένων στη ανακτημένη μορφή (υποδιαδρομή). Εάν δεν υπάρχουν άλλες μορφές για ανάκτηση, επιστρέφεται το μηδέν.

### Δείτε επίσης

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


