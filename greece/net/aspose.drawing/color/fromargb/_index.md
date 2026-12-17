---
title: "Color.FromArgb"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος Color. Δημιουργεί μια δομή Color από μια 32-bit τιμή ARGB"
type: docs
weight: 1430
url: /el/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Δημιουργεί μια δομή Color από μια 32‑bit τιμή ARGB.

```csharp
public static Color FromArgb(int argb)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| argb | Int32 | Μια τιμή που καθορίζει την 32-bit τιμή ARGB. |

### Τιμή Επιστροφής

Η δομή Color που δημιουργεί αυτή η μέθοδος.

### Δείτε επίσης

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Δημιουργεί μια δομή Color από τη συγκεκριμένη δομή Color, αλλά με τη νέα καθορισμένη τιμή άλφα. Αν και αυτή η μέθοδος επιτρέπει τη μεταβίβαση μιας 32‑bit τιμής για την τιμή άλφα, η τιμή περιορίζεται στα 8 bits.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| alpha | Int32 | Η τιμή άλφα για το νέο Color. Οι έγκυρες τιμές είναι από 0 έως 255. |
| baseColor | Color | Το Color από το οποίο θα δημιουργηθεί το νέο Color. |

### Τιμή Επιστροφής

Το Color που δημιουργεί αυτή η μέθοδος.

### Δείτε επίσης

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Δημιουργεί μια δομή Color από τις καθορισμένες 8‑bit τιμές χρώματος (κόκκινο, πράσινο και μπλε). Η τιμή άλφα είναι έμμεσα 255 (πλήρως αδιαφανής). Αν και αυτή η μέθοδος επιτρέπει τη μεταβίβαση μιας 32‑bit τιμής για κάθε συστατικό χρώματος, η τιμή κάθε συστατικού περιορίζεται στα 8 bits.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κόκκινο | Int32 | Η τιμή του κόκκινου συστατικού για το νέο Color. Οι έγκυρες τιμές είναι από 0 έως 255. |
| πράσινο | Int32 | Η τιμή του πράσινου συστατικού για το νέο Color. Οι έγκυρες τιμές είναι από 0 έως 255. |
| μπλε | Int32 | Η τιμή του μπλε συστατικού για το νέο Color. Οι έγκυρες τιμές είναι από 0 έως 255. |

### Τιμή Επιστροφής

Το Color που δημιουργεί αυτή η μέθοδος.

### Δείτε επίσης

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Δημιουργεί μια δομή Color από τις τέσσερις τιμές συστατικών ARGB (άλφα, κόκκινο, πράσινο και μπλε). Αν και αυτή η μέθοδος επιτρέπει τη μεταβίβαση μιας 32-bit τιμής για κάθε συστατικό, η τιμή κάθε συστατικού περιορίζεται σε 8 bits.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| alpha | Int32 | Το συστατικό άλφα. Οι έγκυρες τιμές είναι από 0 έως 255. |
| κόκκινο | Int32 | Το κόκκινο συστατικό. Οι έγκυρες τιμές είναι από 0 έως 255. |
| πράσινο | Int32 | Το πράσινο συστατικό. Οι έγκυρες τιμές είναι από 0 έως 255. |
| μπλε | Int32 | Το μπλε συστατικό. Οι έγκυρες τιμές είναι από 0 έως 255. |

### Τιμή Επιστροφής

Το Color που δημιουργεί αυτή η μέθοδος.

### Δείτε επίσης

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


