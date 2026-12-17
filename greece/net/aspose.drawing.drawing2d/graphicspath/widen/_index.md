---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPath. Προσθέτει ένα επιπλέον περίγραμμα στη διαδρομή."
type: docs
weight: 360
url: /el/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Προσθέτει ένα επιπλέον περίγραμμα στη διαδρομή.

```csharp
public void Widen(Pen pen)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pen | Pen | Ένα Pen που καθορίζει το πλάτος μεταξύ του αρχικού περιγράμματος της διαδρομής και του νέου περιγράμματος που δημιουργεί αυτή η μέθοδος. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotImplementedException | Η μέθοδος δεν έχει υλοποιηθεί. |

### Δείτε επίσης

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Προσθέτει ένα επιπλέον περίγραμμα στο GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pen | Pen | Ένα Pen που καθορίζει το πλάτος μεταξύ του αρχικού περιγράμματος της διαδρομής και του νέου περιγράμματος που δημιουργεί αυτή η μέθοδος. |
| matrix | Matrix | Μια Μήτρα που καθορίζει έναν μετασχηματισμό προς εφαρμογή στη διαδρομή πριν το διεύρυνμα. |

### Δείτε επίσης

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Αντικαθιστά αυτό το GraphicsPath με καμπύλες που περιβάλλουν την περιοχή που γεμίζει όταν αυτή η διαδρομή σχεδιάζεται με το καθορισμένο pen.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pen | Pen | Ένα Pen που καθορίζει το πλάτος μεταξύ του αρχικού περιγράμματος της διαδρομής και του νέου περιγράμματος που δημιουργεί αυτή η μέθοδος. |
| matrix | Matrix | Μια Μήτρα που καθορίζει έναν μετασχηματισμό προς εφαρμογή στη διαδρομή πριν το διεύρυνμα. |
| επίπεδωση | Single | Μια τιμή που καθορίζει την επίπεδωση για τις καμπύλες. |

## Παρατηρήσεις

Η υλοποίηση του MS System.Drawing καλεί τη Flatten() μέσα στη Widen() ή χρησιμοποιεί τον ίδιο αλγόριθμο. Η υλοποίηση του Aspose.Drawing χρησιμοποιεί τον αλγόριθμο Skia χωρίς αντικατάσταση των καμπυλών σε τμήματα γραμμής. Αγνοεί την παράμετρο `flatness`.

### Δείτε επίσης

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


