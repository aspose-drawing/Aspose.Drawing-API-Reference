---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κατασκευαστής Bitmap. Αρχικοποιεί μια νέα παρουσία της κλάσης Bitmap με το καθορισμένο μέγεθος."
type: docs
weight: 10
url: /el/net/system.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) με το καθορισμένο μέγεθος.

```csharp
public Bitmap(int width, int height)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πλάτος | Int32 | Το πλάτος, σε εικονοστοιχεία, του νέου Bitmap. |
| ύψος | Int32 | Το ύψος, σε εικονοστοιχεία, του νέου Bitmap. |

## Παρατηρήσεις

Η μόνη υποστηριζόμενη εσωτερική μορφή bitmap αυτή τη στιγμή είναι ισοδύναμη με `PixelFormat.Format32bppPArgb`.

### Δείτε επίσης

* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(string) {#constructor_8}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από το καθορισμένο αρχείο.

```csharp
public Bitmap(string filename)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filename | String | Το όνομα του αρχείου bitmap. |

### Δείτε επίσης

* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από το καθορισμένο αρχείο.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filename | String | Το όνομα του αρχείου bitmap. |
| useIcm | Boolean | true για χρήση διόρθωσης χρώματος σε αυτό το Bitmap· διαφορετικά, false. |

### Δείτε επίσης

* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(Stream) {#constructor_6}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από το καθορισμένο ρεύμα δεδομένων.

```csharp
public Bitmap(Stream stream)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | Stream | Η ροή δεδομένων που χρησιμοποιείται για τη φόρτωση της εικόνας. |

### Δείτε επίσης

* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από το καθορισμένο ρεύμα δεδομένων.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | Stream | Η ροή δεδομένων που χρησιμοποιείται για τη φόρτωση της εικόνας. |
| useIcm | Boolean | `true` για χρήση διόρθωσης χρώματος σε αυτό το Bitmap· διαφορετικά, `false`. |

### Δείτε επίσης

* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_2}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) με το καθορισμένο μέγεθος και μορφή.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πλάτος | Int32 | Το πλάτος, σε εικονοστοιχεία, του νέου Bitmap. |
| ύψος | Int32 | Το ύψος, σε εικονοστοιχεία, του νέου Bitmap. |
| μορφή | PixelFormat | Η απαρίθμηση PixelFormat για το νέο Bitmap. |

### Δείτε επίσης

* enum [PixelFormat](../../../system.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_1}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) με το καθορισμένο μέγεθος και δεδομένα pixel.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πλάτος | Int32 | Το πλάτος, σε εικονοστοιχεία, του νέου Bitmap. |
| ύψος | Int32 | Το ύψος, σε εικονοστοιχεία, του νέου Bitmap. |
| stride | Int32 | Η μετατόπιση σε bytes μεταξύ της αρχής μιας γραμμής σάρωσης και της επόμενης, πρέπει να είναι πολλαπλάσιο του τέσσερα. |
| μορφή | PixelFormat | Η απαρίθμηση PixelFormat για το νέο Bitmap. |
| δεδομένα | Int32[] | Τα δεδομένα εικονοστοιχείων. |

### Δείτε επίσης

* enum [PixelFormat](../../../system.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(Image) {#constructor_3}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από την καθορισμένη υπάρχουσα εικόνα.

```csharp
public Bitmap(Image original)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| αρχικό | Image | Η Image από την οποία δημιουργείται το νέο Bitmap. |

### Δείτε επίσης

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(Image, Size) {#constructor_5}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από την καθορισμένη υπάρχουσα εικόνα, κλιμακωμένη στο καθορισμένο μέγεθος.

```csharp
public Bitmap(Image original, Size newSize)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| αρχικό | Image | Η εικόνα από την οποία θα δημιουργηθεί το νέο Bitmap |
| newSize | Μέγεθος | Η δομή Size που αντιπροσωπεύει το μέγεθος του νέου Bitmap. |

### Δείτε επίσης

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)

---

## Bitmap(Image, int, int) {#constructor_4}

Αρχικοποιεί μια νέα παρουσία της κλάσης [`Bitmap`](../) από την καθορισμένη υπάρχουσα εικόνα, κλιμακωμένη στο καθορισμένο μέγεθος.

```csharp
public Bitmap(Image original, int width, int height)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| αρχικό | Image | Η Image από την οποία δημιουργείται το νέο Bitmap. |
| πλάτος | Int32 | Το πλάτος, σε εικονοστοιχεία, του νέου Bitmap. |
| ύψος | Int32 | Το ύψος, σε εικονοστοιχεία, του νέου Bitmap. |

### Δείτε επίσης

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)


