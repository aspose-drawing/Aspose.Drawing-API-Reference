---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPathIterator. Αυξάνει το GraphicsPathIterator στην επόμενη σήμανση στη διαδρομή και επιστρέφει τους δείκτες έναρξης και λήξης μέσω των out παραμέτρων."
type: docs
weight: 80
url: /el/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Αυξάνει το [`GraphicsPathIterator`](../) στην επόμενη σήμανση στη διαδρομή και επιστρέφει τους δείκτες έναρξης και λήξης μέσω των [out] παραμέτρων.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| startIndex | Int32& | [out] Η αναφορά ακέραιου που παρέχεται σε αυτήν την παράμετρο λαμβάνει το δείκτη του σημείου που ξεκινά μια υποδιαδρομή. |
| endIndex | Int32& | [out] Η αναφορά ακέραιου που παρέχεται σε αυτήν την παράμετρο λαμβάνει το δείκτη του σημείου που τελειώνει την υποδιαδρομή στην οποία δείχνει το startIndex. |

### Τιμή Επιστροφής

Ο αριθμός των σημείων μεταξύ αυτής της σήμανσης και της επόμενης.

### Δείτε επίσης

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Αυτό το αντικείμενο [`GraphicsPathIterator`](../) διαθέτει ένα αντικείμενο [`GraphicsPath`](../../graphicspath/) που του είναι συσχετισμένο. Αυτή η μέθοδος αυξάνει το συσχετισμένο [`GraphicsPath`](../../graphicspath/) στην επόμενη σήμανση στη διαδρομή του και αντιγράφει όλα τα σημεία που περιέχονται μεταξύ της τρέχουσας σήμανσης και της επόμενης σήμανσης (ή του τέλους της διαδρομής) σε ένα δεύτερο αντικείμενο [`GraphicsPath`](../../graphicspath/) που παρέχεται ως παράμετρος.

```csharp
public int NextMarker(GraphicsPath path)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| path | GraphicsPath | Το αντικείμενο [`GraphicsPath`](../../graphicspath/) στο οποίο θα αντιγραφούν τα σημεία. |

### Τιμή Επιστροφής

Ο αριθμός των σημείων μεταξύ αυτής της σήμανσης και της επόμενης.

### Δείτε επίσης

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


