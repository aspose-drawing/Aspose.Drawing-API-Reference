---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "GraphicsPathIterator μέθοδος. Λαμβάνει τον αρχικό δείκτη και τον τελικό δείκτη της επόμενης ομάδας σημείων δεδομένων που έχουν όλοι τον ίδιο τύπο"
type: docs
weight: 90
url: /el/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Λαμβάνει το αρχικό και το τελικό ευρετήριο της επόμενης ομάδας σημείων δεδομένων που έχουν όλοι τον ίδιο τύπο.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pathType | Byte& | [out] Λαμβάνει τον τύπο σημείου που μοιράζεται από όλα τα σημεία στην ομάδα. Οι πιθανές τιμές μπορούν να ληφθούν από την απαρίθμηση PathPointType. |
| startIndex | Int32& | [out] Λαμβάνει το αρχικό δείκτη της ομάδας σημείων. |
| endIndex | Int32& | [out] Λαμβάνει το τελικό δείκτη της ομάδας σημείων. |

### Τιμή Επιστροφής

Αυτή η μέθοδος επιστρέφει τον αριθμό των σημείων δεδομένων στην ομάδα. Εάν δεν υπάρχουν άλλες ομάδες στη διαδρομή, αυτή η μέθοδος επιστρέφει 0.

### Δείτε επίσης

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


