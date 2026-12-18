---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. LockBits yönteminin flags parametresine geçirilen bayrakları belirtir. LockBits yöntemi, bir görüntünün bir bölümünü kilitleyerek piksel verisini okuyup yazmanıza olanak tanır."
type: docs
weight: 750
url: /tr/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

[`LockBits`](../../aspose.drawing/bitmap/lockbits/) yönteminin flags parametresine geçirilen bayrakları belirtir. [`LockBits`](../../aspose.drawing/bitmap/lockbits/) yöntemi, bir görüntünün bir bölümünü kilitleyerek piksel verisini okuyup yazmanıza olanak tanır.

```csharp
public enum ImageLockMode
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| ReadOnly | `1` | Görüntünün bir bölümünün okuma için kilitlendiğini belirtir. |
| WriteOnly | `2` | Görüntünün bir bölümünün yazma için kilitlendiğini belirtir. |
| ReadWrite | `3` | Görüntünün bir bölümünün okuma veya yazma için kilitlendiğini belirtir. |
| UserInputBuffer | `4` | Piksel verisini okuma veya yazma için kullanılan tamponun kullanıcı tarafından tahsis edildiğini belirtir. Bu bayrak ayarlıysa, [`LockBits`](../../aspose.drawing/bitmap/lockbits/) yönteminin *flags* parametresi bir giriş parametresi (ve olası bir çıkış parametresi) olarak hizmet eder. Bu bayrak temizlenirse, *flags* parametresi yalnızca bir çıkış parametresi olarak hizmet eder. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


