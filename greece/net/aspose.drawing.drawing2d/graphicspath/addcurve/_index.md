---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPath. Προσθέτει μια καμπύλη spline στην τρέχουσα μορφή. Χρησιμοποιείται μια καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο στον πίνακα."
type: docs
weight: 110
url: /el/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα.

```csharp
public void AddCurve(Point[] points)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημεία | Point[] | Ένας πίνακας δομών Point που αντιπροσωπεύει τα σημεία που ορίζουν την καμπύλη. |

### Δείτε επίσης

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Προσθέτει μια spline καμπύλη στο τρέχον σχήμα. Χρησιμοποιείται καμπύλη cardinal spline επειδή η καμπύλη περνά από κάθε σημείο του πίνακα.

```csharp
public void AddCurve(PointF[] points)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημεία | PointF[] | Ένας πίνακας δομών PointF που αντιπροσωπεύει τα σημεία που ορίζουν την καμπύλη. |

### Δείτε επίσης

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Προσθέτει μια spline καμπύλη στο τρέχον σχήμα.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημεία | PointF[] | Ένας πίνακας δομών PointF που αντιπροσωπεύει τα σημεία που ορίζουν την καμπύλη. |
| tension | Single | Μια τιμή που καθορίζει το πόσο λυγίζει η καμπύλη μεταξύ των σημείων ελέγχου. Τιμές μεγαλύτερες του 1 παράγουν απρόβλεπτα αποτελέσματα. |

### Δείτε επίσης

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Προσθέτει μια spline καμπύλη στο τρέχον σχήμα.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημεία | PointF[] | Ένας πίνακας δομών PointF που αντιπροσωπεύει τα σημεία που ορίζουν την καμπύλη. |
| offset | Int32 | Ο δείκτης του στοιχείου στον πίνακα *points* που χρησιμοποιείται ως πρώτο σημείο στην καμπύλη. |
| numberOfSegments | Int32 | Ο αριθμός των τμημάτων που χρησιμοποιούνται για τη σχεδίαση της καμπύλης. Ένα τμήμα μπορεί να θεωρηθεί ως μια γραμμή που συνδέει δύο σημεία. |
| tension | Single | Μια τιμή που καθορίζει το πόσο λυγίζει η καμπύλη μεταξύ των σημείων ελέγχου. Τιμές μεγαλύτερες του 1 παράγουν απρόβλεπτα αποτελέσματα. |

### Δείτε επίσης

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


