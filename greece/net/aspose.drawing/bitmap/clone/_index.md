---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος Bitmap. Δημιουργεί ένα αντίγραφο του τμήματος αυτού του Bitmap που ορίζεται από τη δομή Rectangle και με μια καθορισμένη απαρίθμηση PixelFormat."
type: docs
weight: 100
url: /el/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Δημιουργεί ένα αντίγραφο του τμήματος αυτού του `Bitmap` που ορίζεται από τη δομή Rectangle και με την καθορισμένη απαρίθμηση PixelFormat.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | Rectangle | Ορίζει το τμήμα αυτού του Bitmap για αντιγραφή. Οι συντεταγμένες είναι σχετικές με αυτό το Bitmap. |
| μορφή | PixelFormat | Καθορίζει την απαρίθμηση PixelFormat για το Bitmap προορισμού. |

### Τιμή Επιστροφής

Το νέο Bitmap που δημιουργεί αυτή η μέθοδος.

### Δείτε επίσης

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Δημιουργεί ένα αντίγραφο του τμήματος αυτού του `Bitmap` που ορίζεται με την καθορισμένη απαρίθμηση PixelFormat.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | RectangleF | Ορίζει το τμήμα αυτού του Bitmap για αντιγραφή. |
| μορφή | PixelFormat | Καθορίζει την απαρίθμηση PixelFormat για το Bitmap προορισμού. |

### Τιμή Επιστροφής

Το Bitmap που δημιουργεί αυτή η μέθοδος.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| OutOfMemoryException | *rect* είναι εκτός των ορίων του πηγαίου bitmap. |
| ArgumentException | Το ύψος ή το πλάτος του *rect* είναι 0. |

### Δείτε επίσης

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


