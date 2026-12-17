---
title: "Κλάση ImageCodecInfo"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. Η κλάση ImageCodecInfo παρέχει τα απαραίτητα μέλη αποθήκευσης και μεθόδους για την ανάκτηση όλων των σχετικών πληροφοριών σχετικά με τους εγκατεστημένους κωδικοποιητές και αποκωδικοποιητές εικόνας που ονομάζονται codecs. Δεν είναι κληρονομήσιμη"
type: docs
weight: 720
url: /el/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Η κλάση ImageCodecInfo παρέχει τα απαραίτητα μέλη αποθήκευσης και μεθόδους για την ανάκτηση όλων των σχετικών πληροφοριών σχετικά με τους εγκατεστημένους κωδικοποιητές και αποκωδικοποιητές εικόνας (που ονομάζονται codecs). Δεν είναι κληρονομήσιμη.

```csharp
public sealed class ImageCodecInfo
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Λαμβάνει ή ορίζει μια δομή Guid που περιέχει ένα GUID που αναγνωρίζει ένα συγκεκριμένο codec. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Λαμβάνει ή ορίζει μια συμβολοσειρά που περιέχει το όνομα του codec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Λαμβάνει ή ορίζει τη συμβολοσειρά που περιέχει τις επεκτάσεις ονόματος αρχείου που χρησιμοποιούνται στον κωδικοποιητή. Οι επεκτάσεις διαχωρίζονται με ερωτηματικά. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Λαμβάνει ή ορίζει μια συμβολοσειρά που περιγράφει τη μορφή αρχείου του codec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Λαμβάνει ή ορίζει μια δομή Guid που περιέχει ένα GUID που αναγνωρίζει τη μορφή του codec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Λαμβάνει ή ορίζει μια συμβολοσειρά που περιέχει τον τύπο Multipurpose Internet Mail Extensions (MIME) του codec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Λαμβάνει ή ορίζει έναν δισδιάστατο πίνακα byte που μπορεί να χρησιμοποιηθεί ως φίλτρο. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Λαμβάνει ή ορίζει έναν δισδιάστατο πίνακα byte που αντιπροσωπεύει την υπογραφή του codec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό έκδοσης του codec. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Επιστρέφει έναν πίνακα αντικειμένων ImageCodecInfo που περιέχουν πληροφορίες σχετικά με τους αποκωδικοποιητές εικόνας που έχουν ενσωματωθεί στο GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Επιστρέφει έναν πίνακα αντικειμένων ImageCodecInfo που περιέχουν πληροφορίες σχετικά με τους κωδικοποιητές εικόνας που έχουν ενσωματωθεί στο GDI+. |

### Δείτε επίσης

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


