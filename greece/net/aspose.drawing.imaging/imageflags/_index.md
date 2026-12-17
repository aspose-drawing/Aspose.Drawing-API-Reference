---
title: "Απαρίθμηση ImageFlags"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Imaging.ImageFlags enum. Καθορίζει τα χαρακτηριστικά των δεδομένων pixel που περιέχονται σε ένα αντικείμενο Image. Η ιδιότητα Flags επιστρέφει ένα μέλος αυτής της απαρίθμησης. Αυτή η απαρίθμηση διαθέτει το χαρακτηριστικό FlagsAttribute που επιτρέπει συνδυασμό bitwise των τιμών των μελών της."
type: docs
weight: 730
url: /el/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Καθορίζει τα χαρακτηριστικά των δεδομένων pixel που περιέχονται σε ένα αντικείμενο [`Image`](../../aspose.drawing/image/). Η ιδιότητα Flags επιστρέφει ένα μέλος αυτής της απαρίθμησης. Αυτή η απαρίθμηση διαθέτει το χαρακτηριστικό FlagsAttribute που επιτρέπει συνδυασμό bitwise των τιμών των μελών της.

```csharp
[Flags]
public enum ImageFlags
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| None | `0` | Δεν υπάρχουν πληροφορίες μορφής |
| Scalable | `1` | Τα δεδομένα pixel είναι κλιμακώσιμα. |
| HasAlpha | `2` | Τα δεδομένα pixel περιέχουν πληροφορίες alpha. |
| HasTranslucent | `4` | Καθορίζει ότι τα δεδομένα pixel έχουν τιμές alpha διαφορετικές από 0 (διαφανές) και 255 (αδιαφανές) |
| PartiallyScalable | `8` | Τα δεδομένα pixel είναι μερικώς κλιμακώσιμα, αλλά υπάρχουν ορισμένοι περιορισμοί. |
| ColorSpaceRgb | `10` | Τα δεδομένα pixel χρησιμοποιούν χώρο χρώματος RGB. |
| ColorSpaceCmyk | `20` | Τα δεδομένα pixel χρησιμοποιούν χώρο χρώματος CMYK. |
| ColorSpaceGray | `40` | Τα δεδομένα pixel είναι σε κλίμακα του γκρι. |
| ColorSpaceYcbcr | `80` | Καθορίζει ότι η εικόνα αποθηκεύεται χρησιμοποιώντας χώρο χρώματος YCBCR. |
| ColorSpaceYcck | `100` | Καθορίζει ότι η εικόνα αποθηκεύεται χρησιμοποιώντας χώρο χρώματος YCCK. |
| HasRealDpi | `1000` | Καθορίζει ότι οι πληροφορίες κουκίδων ανά ίντσα αποθηκεύονται στην εικόνα. |
| HasRealPixelSize | `2000` | Καθορίζει ότι το μέγεθος pixel αποθηκεύεται στην εικόνα. |
| ReadOnly | `10000` | Τα δεδομένα pixel είναι μόνο για ανάγνωση. |
| Caching | `20000` | Τα δεδομένα pixel μπορούν να αποθηκευτούν στην κρυφή μνήμη για ταχύτερη πρόσβαση. |

### Δείτε επίσης

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


