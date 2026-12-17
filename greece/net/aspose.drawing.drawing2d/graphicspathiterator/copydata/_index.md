---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPathIterator. Αντιγράφει τις ιδιότητες GraphicsPath.PathPoints και GraphicsPath.PathTypes του συσχετισμένου GraphicsPath σε δύο καθορισμένους πίνακες."
type: docs
weight: 40
url: /el/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Αντιγράφει τις ιδιότητες GraphicsPath.PathPoints και GraphicsPath.PathTypes του συσχετισμένου [`GraphicsPath`](../../graphicspath/) σε δύο καθορισμένους πίνακες.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημεία | PointF[]& | Κατά την επιστροφή, περιέχει έναν πίνακα δομών System.Drawing.PointF που αντιπροσωπεύει τα σημεία στη διαδρομή. |
| τύποι | Byte[]& | Κατά την επιστροφή, περιέχει έναν πίνακα byte που αντιπροσωπεύει τους τύπους των σημείων στη διαδρομή. |
| startIndex | Int32 | Καθορίζει το αρχικό ευρετήριο των πινάκων. |
| endIndex | Int32 | Καθορίζει το τελικό ευρετήριο των πινάκων. |

### Τιμή Επιστροφής

Ο αριθμός των αντιγραμμένων σημείων.

### Δείτε επίσης

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


