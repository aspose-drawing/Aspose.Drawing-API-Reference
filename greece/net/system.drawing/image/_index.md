---
title: "Κλάση Image"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Image. Μια αφηρημένη βασική κλάση που παρέχει λειτουργικότητα για τις κλάσεις Bitmap και Metafile που προέρχονται από αυτήν."
type: docs
weight: 570
url: /el/net/system.drawing/image/
---
## Image class

Μια αφηρημένη βασική κλάση που παρέχει λειτουργικότητα για τις κλάσεις που κληρονομούν από Bitmap και Metafile.

```csharp
public abstract class Image : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Image](image/)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Image`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Λαμβάνει τον ακέραιο που αντιπροσωπεύει έναν δυαδικό συνδυασμό των [`ImageFlags`](../../system.drawing.imaging/imageflags/) για αυτό το Image. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | Λαμβάνει έναν πίνακα GUID που αντιπροσωπεύουν τις διαστάσεις των πλαισίων μέσα σε αυτήν την Image. |
| abstract [Height](../../system.drawing/image/height/) { get; } | Λαμβάνει το ύψος, σε εικονοστοιχεία, αυτής της Image. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Λαμβάνει την οριζόντια ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | Λαμβάνει ή ορίζει την παλέτα χρωμάτων που χρησιμοποιείται για αυτήν την Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Λαμβάνει το πλάτος και το ύψος αυτής της εικόνας. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | Λαμβάνει τη μορφή εικονοστοιχείου για αυτήν την Image. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | Λαμβάνει τα αναγνωριστικά των στοιχείων ιδιοτήτων που αποθηκεύονται σε αυτήν την Image. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | Λαμβάνει όλα τα στοιχεία ιδιοτήτων (τμήματα μεταδεδομένων) που αποθηκεύονται σε αυτήν την Image. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | Λαμβάνει τη μορφή αρχείου αυτής της Image. |
| [Size](../../system.drawing/image/size/) { get; } | Λαμβάνει το πλάτος και το ύψος, σε εικονοστοιχεία, αυτής της εικόνας. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Λαμβάνει ή ορίζει ένα αντικείμενο που παρέχει πρόσθετα δεδομένα σχετικά με την εικόνα. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Λαμβάνει την κάθετη ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| abstract [Width](../../system.drawing/image/width/) { get; } | Λαμβάνει το πλάτος, σε εικονοστοιχεία, αυτής της Image. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | Δημιουργεί μια Image από το καθορισμένο αρχείο. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | Δημιουργεί μια Image από τη καθορισμένη ροή δεδομένων. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Δημιουργεί μια Image από τη καθορισμένη ροή δεδομένων, προαιρετικά χρησιμοποιώντας ενσωματωμένες πληροφορίες διαχείρισης χρωμάτων σε αυτή τη ροή. |
| [Clone](../../system.drawing/image/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτής της Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτήν την Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Λαμβάνει τα όρια της εικόνας στη καθορισμένη μονάδα. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Επιστρέφει τον αριθμό των πλαισίων της καθορισμένης διάστασης. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | Λαμβάνει το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Επιστρέφει μια μικρογραφία για αυτήν την Image. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | Αφαιρεί το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | Αυτή η μέθοδος περιστρέφει, αναστρέφει ή περιστρέφει και αναστρέφει την Image. |
| [Save](../../system.drawing/image/save/#save_2)(string) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο ή ροή. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα στη καθορισμένη μορφή. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο στη καθορισμένη μορφή. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή εικόνας. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή-εικόνας. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). Χρησιμοποιήστε αυτή τη μέθοδο για να αποθηκεύσετε επιλεγμένα πλαίσια από μια εικόνα πολλαπλών πλαισίων σε άλλη εικόνα πολλαπλών πλαισίων. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Επιλέγει το πλαίσιο που καθορίζεται από τη διάσταση και το ευρετήριο. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | Αποθηκεύει ένα στοιχείο ιδιότητας (τμήμα μεταδεδομένων) σε αυτήν την Image. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | Δημιουργεί ένα Bitmap από μια αναφορά σε bitmap GDI. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | Επιστρέφει το βάθος χρώματος, σε αριθμό bits ανά pixel, της καθορισμένης pixel format. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | Επιστρέφει μια τιμή που υποδεικνύει εάν η pixel format για αυτήν την Image περιέχει πληροφορίες άλφα. |

## Άλλα μέλη

| Όνομα | Περιγραφή |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | Παρέχει μια μέθοδο callback για τον καθορισμό του πότε η μέθοδος [`GetThumbnailImage`](./getthumbnailimage/) πρέπει να ακυρώσει πρόωρα την εκτέλεση. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


