---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος GraphicsPath. Μετατρέπει κάθε καμπύλη σε αυτή τη διαδρομή σε μια σειρά συνδεδεμένων τμημάτων γραμμής."
type: docs
weight: 250
url: /el/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Μετατρέπει κάθε καμπύλη σε αυτή τη διαδρομή σε μια ακολουθία συνδεδεμένων τμημάτων γραμμής.

```csharp
public void Flatten()
```

### Δείτε επίσης

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Εφαρμόζει τον καθορισμένο μετασχηματισμό και στη συνέχεια μετατρέπει κάθε καμπύλη σε αυτό το GraphicsPath.

```csharp
public void Flatten(Matrix matrix)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| matrix | Matrix | Μια Matrix με την οποία θα μετασχηματιστεί αυτό το GraphicsPath πριν το flatten. |

### Δείτε επίσης

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Μετατρέπει κάθε καμπύλη σε αυτό το GraphicsPath σε μια ακολουθία συνδεδεμένων τμημάτων γραμμής.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| matrix | Matrix | Μια Matrix με την οποία θα μετασχηματιστεί αυτό το GraphicsPath πριν το flatten. |
| επίπεδωση | Single | Καθορίζει το μέγιστο επιτρεπόμενο σφάλμα μεταξύ της καμπύλης και της επίπεδης προσέγγισής της. Μια τιμή 0,25 είναι η προεπιλογή. Η μείωση της τιμής flatness θα αυξήσει τον αριθμό των τμημάτων γραμμής στην προσέγγιση. |

### Δείτε επίσης

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


