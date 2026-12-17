---
title: "Class Bitmap"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Bitmap class. Συμπεριλαμβάνει ένα bitmap που αποτελείται από τα δεδομένα εικονοστοιχείων για μια γραφική εικόνα και τα χαρακτηριστικά της. Ένα Bitmap είναι ένα αντικείμενο που χρησιμοποιείται για εργασία με εικόνες που ορίζονται από δεδομένα εικονοστοιχείων"
type: docs
weight: 10
url: /el/net/aspose.drawing/bitmap/
---
## Bitmap class

Περιέχει ένα bitmap, το οποίο αποτελείται από τα δεδομένα εικονοστοιχείων για μια γραφική εικόνα και τις ιδιότητές του. Ένα `Bitmap` είναι ένα αντικείμενο που χρησιμοποιείται για εργασία με εικόνες που ορίζονται από δεδομένα εικονοστοιχείων.

```csharp
public class Bitmap : Image
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Bitmap` από την καθορισμένη υπάρχουσα εικόνα. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από τη συγκεκριμένη ροή δεδομένων. |
| [Bitmap](bitmap/#constructor_8)(string) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από το συγκεκριμένο αρχείο. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από την καθορισμένη υπάρχουσα εικόνα, κλιμακωμένη στο καθορισμένο μέγεθος. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` με το καθορισμένο μέγεθος. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από τη συγκεκριμένη ροή δεδομένων. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από το συγκεκριμένο αρχείο. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` από την καθορισμένη υπάρχουσα εικόνα, κλιμακωμένη στο καθορισμένο μέγεθος. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` με το καθορισμένο μέγεθος και μορφή. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Bitmap` με το καθορισμένο μέγεθος και τα δεδομένα εικονοστοιχείων. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Gets the integer representing a bitwise combination of [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) for this Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Λαμβάνει έναν πίνακα GUID που αντιπροσωπεύουν τις διαστάσεις των πλαισίων μέσα σε αυτήν την Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Αποκτά το ύψος, σε εικονοστοιχεία, αυτού του Bitmap. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Λαμβάνει την οριζόντια ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Λαμβάνει ή ορίζει την παλέτα χρωμάτων που χρησιμοποιείται για αυτήν την Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Λαμβάνει το πλάτος και το ύψος αυτής της εικόνας. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Λαμβάνει τη μορφή εικονοστοιχείου για αυτήν την Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Λαμβάνει τα αναγνωριστικά των στοιχείων ιδιοτήτων που αποθηκεύονται σε αυτήν την Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Λαμβάνει όλα τα στοιχεία ιδιοτήτων (τμήματα μεταδεδομένων) που αποθηκεύονται σε αυτήν την Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Λαμβάνει τη μορφή αρχείου αυτής της Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Λαμβάνει το πλάτος και το ύψος, σε εικονοστοιχεία, αυτής της εικόνας. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Λαμβάνει ή ορίζει ένα αντικείμενο που παρέχει πρόσθετα δεδομένα σχετικά με την εικόνα. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Λαμβάνει την κάθετη ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Αποκτά το πλάτος, σε εικονοστοιχεία, αυτού του Bitmap. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτής της Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Δημιουργεί ένα αντίγραφο του τμήματος αυτού του `Bitmap` που ορίζεται από τη δομή Rectangle και με την καθορισμένη απαρίθμηση PixelFormat. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Δημιουργεί ένα αντίγραφο του τμήματος αυτού του `Bitmap` που ορίζεται με την καθορισμένη απαρίθμηση PixelFormat. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτήν την Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Λαμβάνει τα όρια της εικόνας στη καθορισμένη μονάδα. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Επιστρέφει τον αριθμό των πλαισίων της καθορισμένης διάστασης. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Αποκτά το χρώμα του καθορισμένου εικονοστοιχείου σε αυτό το `Bitmap`. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Λαμβάνει το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Επιστρέφει μια μικρογραφία για αυτήν την Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Κλειδώνει ένα `Bitmap` στη μνήμη του συστήματος. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Κάνει το καθορισμένο χρώμα διαφανές για αυτό το `Bitmap`. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Κάνει το καθορισμένο χρώμα διαφανές για αυτό το `Bitmap`. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Διαβάζει εικονοστοιχεία bitmap σε μορφή ARGB32 σε έναν δεδομένο πίνακα. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Αφαιρεί το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Αυτή η μέθοδος περιστρέφει, αναστρέφει ή περιστρέφει και αναστρέφει την Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο ή ροή. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα στη καθορισμένη μορφή. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο στη καθορισμένη μορφή. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή εικόνας. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή-εικόνας. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). Χρησιμοποιήστε αυτή τη μέθοδο για να αποθηκεύσετε επιλεγμένα πλαίσια από μια εικόνα πολλαπλών πλαισίων σε άλλη εικόνα πολλαπλών πλαισίων. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Επιλέγει το πλαίσιο που καθορίζεται από τη διάσταση και το ευρετήριο. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Ορίζει το χρώμα του καθορισμένου εικονοστοιχείου σε αυτό το `Bitmap`. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Αποθηκεύει ένα στοιχείο ιδιότητας (τμήμα μεταδεδομένων) σε αυτήν την Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Ορίζει την ανάλυση για αυτό το `Bitmap`. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Ξεκλειδώνει αυτό το `Bitmap` από τη μνήμη του συστήματος. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Γράφει εικονοστοιχεία στο bitmap. |

### Δείτε επίσης

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


