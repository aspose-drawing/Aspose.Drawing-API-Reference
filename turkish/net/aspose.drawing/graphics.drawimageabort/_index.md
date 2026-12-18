---
title: "Delege Graphics.DrawImageAbort"
second_title: "Aspose.Drawing .NET API Referansı"
description: "DrawImage yönteminin ne zaman erken iptal edilmesi ve bir görüntünün çizmeyi durdurması gerektiğine karar vermek için bir geri çağırma yöntemi sağlar."
type: docs
weight: 510
url: /tr/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

[`DrawImage`](../graphics/drawimage/) yönteminin ne zaman erken iptal edilmesi ve bir görüntünün çizmeyi durdurması gerektiğine karar vermek için bir geri çağırma yöntemi sağlar.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| callbackdata | IntPtr | Geri çağırma yöntemi için verileri belirten dahili bir işaretçi. Bu parametre tüm [`DrawImage`](../graphics/drawimage/) aşırı yüklemeleri tarafından iletilmez. Yokluğunu, değerin Sıfır olup olmadığını kontrol ederek test edebilirsiniz. |

### Dönüş Değeri

Bu yöntem, [`DrawImage`](../graphics/drawimage/) yönteminin erken durdurulması gerektiğine karar verirse true döndürür. Aksi takdirde, [`DrawImage`](../graphics/drawimage/) yönteminin çalışmaya devam etmesi gerektiğini göstermek için false döndürür.

### Ayrıca Bakınız

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


