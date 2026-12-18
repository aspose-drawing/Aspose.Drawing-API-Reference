---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Imaging.ImageLockMode enum. Bayrakları, LockBits yönteminin flags parametresine geçen bayrakları belirtir. LockBits yöntemi, bir görüntünün bir bölümünü kilitleyerek piksel verilerini okuyabilir veya yazabilirsiniz."
type: docs
weight: 770
url: /tr/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Bayrakları, [`LockBits`](../../system.drawing/bitmap/lockbits/) yönteminin flags parametresine geçen bayrakları belirtir. [`LockBits`](../../system.drawing/bitmap/lockbits/) yöntemi, bir görüntünün bir bölümünü kilitleyerek piksel verilerini okuyabilir veya yazabilirsiniz.

```csharp
public enum ImageLockMode
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| ReadOnly | `1` | Görüntünün bir bölümünün okuma için kilitlendiğini belirtir. |
| WriteOnly | `2` | Görüntünün bir bölümünün yazma için kilitlendiğini belirtir. |
| ReadWrite | `3` | Görüntünün bir bölümünün okuma veya yazma için kilitlendiğini belirtir. |
| UserInputBuffer | `4` | Piksel verilerini okuma veya yazma için kullanılan tamponun kullanıcı tarafından tahsis edildiğini belirtir. Bu bayrak ayarlıysa, [`LockBits`](../../system.drawing/bitmap/lockbits/) yönteminin *flags* parametresi bir giriş parametresi (ve olası bir çıkış parametresi) olarak hizmet eder. Bu bayrak temizlenirse, *flags* parametresi yalnızca bir çıkış parametresi olarak hizmet eder. |

### Ayrıca Bakınız

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


