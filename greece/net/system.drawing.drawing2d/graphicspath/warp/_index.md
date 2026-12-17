---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPath. Εφαρμόζει μια παραμόρφωση που ορίζεται από ένα ορθογώνιο και ένα παραλληλόγραμμο σε αυτό το GraphicsPath"
type: docs
weight: 350
url: /el/net/system.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Εφαρμόζει μια παραμόρφωση, ορισμένη από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτή τη [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destPoints | PointF[] | Ένας πίνακας δομών PointF που ορίζει ένα παραλληλόγραμμο στο οποίο μετασχηματίζεται το ορθογώνιο που ορίζεται από το *srcRect*. Ο πίνακας μπορεί να περιέχει τρία ή τέσσερα στοιχεία. Εάν ο πίνακας περιέχει τρία στοιχεία, η κάτω δεξιά γωνία του παραλληλογράμμου προκύπτει από τα πρώτα τρία σημεία. |
| srcRect | RectangleF | Ένα RectangleF που αντιπροσωπεύει το ορθογώνιο που μετασχηματίζεται στο παραλληλόγραμμο που ορίζεται από το *destPoints*. |

### Δείτε επίσης

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Εφαρμόζει μια παραμόρφωση, ορισμένη από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτή τη [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destPoints | PointF[] | Ένας πίνακας δομών PointF που ορίζει ένα παραλληλόγραμμο στο οποίο μετασχηματίζεται το ορθογώνιο που ορίζεται από το *srcRect*. Ο πίνακας μπορεί να περιέχει τρία ή τέσσερα στοιχεία. Εάν ο πίνακας περιέχει τρία στοιχεία, η κάτω δεξιά γωνία του παραλληλογράμμου προκύπτει από τα πρώτα τρία σημεία. |
| srcRect | RectangleF | Ένα RectangleF που αντιπροσωπεύει το ορθογώνιο που μετασχηματίζεται στο παραλληλόγραμμο που ορίζεται από το *destPoints*. |
| matrix | Matrix | Ένα [`Matrix`](../../matrix/) που καθορίζει μια γεωμετρική μεταστροφή προς εφαρμογή στη διαδρομή. |

### Δείτε επίσης

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Εφαρμόζει μια παραμόρφωση, ορισμένη από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτή τη [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destPoints | PointF[] | Ένας πίνακας δομών PointF που ορίζει ένα παραλληλόγραμμο στο οποίο μετασχηματίζεται το ορθογώνιο που ορίζεται από το *srcRect*. Ο πίνακας μπορεί να περιέχει τρία ή τέσσερα στοιχεία. Εάν ο πίνακας περιέχει τρία στοιχεία, η κάτω δεξιά γωνία του παραλληλογράμμου προκύπτει από τα πρώτα τρία σημεία. |
| srcRect | RectangleF | Ένα RectangleF που αντιπροσωπεύει το ορθογώνιο που μετασχηματίζεται στο παραλληλόγραμμο που ορίζεται από το *destPoints*. |
| matrix | Matrix | Ένα [`Matrix`](../../matrix/) που καθορίζει μια γεωμετρική μεταστροφή προς εφαρμογή στη διαδρομή. |
| warpMode | WarpMode | Μια απαρίθμηση [`WarpMode`](../../warpmode/) που καθορίζει αν αυτή η λειτουργία παραμόρφωσης χρησιμοποιεί προοπτική ή διγραμμική λειτουργία. |

### Δείτε επίσης

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Εφαρμόζει μια παραμόρφωση, ορισμένη από ένα ορθογώνιο και ένα παραλληλόγραμμο, σε αυτή τη [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destPoints | PointF[] | Ένας πίνακας δομών PointF που ορίζει ένα παραλληλόγραμμο στο οποίο μετασχηματίζεται το ορθογώνιο που ορίζεται από το *srcRect*. Ο πίνακας μπορεί να περιέχει τρία ή τέσσερα στοιχεία. Εάν ο πίνακας περιέχει τρία στοιχεία, η κάτω δεξιά γωνία του παραλληλογράμμου προκύπτει από τα πρώτα τρία σημεία. |
| srcRect | RectangleF | Ένα RectangleF που αντιπροσωπεύει το ορθογώνιο που μετασχηματίζεται στο παραλληλόγραμμο που ορίζεται από το *destPoints*. |
| matrix | Matrix | Ένα [`Matrix`](../../matrix/) που καθορίζει μια γεωμετρική μεταστροφή προς εφαρμογή στη διαδρομή. |
| warpMode | WarpMode | Μια απαρίθμηση [`WarpMode`](../../warpmode/) που καθορίζει αν αυτή η λειτουργία παραμόρφωσης χρησιμοποιεί προοπτική ή διγραμμική λειτουργία. |
| flatness | Single | Μια τιμή από 0 έως 1 που καθορίζει πόσο επίπεδο είναι το τελικό μονοπάτι. Για περισσότερες πληροφορίες, δείτε τις μεθόδους [`Flatten`](../flatten/). |

### Δείτε επίσης

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)


