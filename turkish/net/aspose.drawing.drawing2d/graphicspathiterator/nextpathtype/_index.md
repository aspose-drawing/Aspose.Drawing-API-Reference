---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPathIterator yöntemi. Aynı tipe sahip bir sonraki veri noktası grubunun başlangıç ve bitiş indekslerini alır"
type: docs
weight: 90
url: /tr/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Aynı türe sahip bir sonraki veri noktası grubunun başlangıç ve bitiş indekslerini alır.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pathType | Byte& | [out] Gruptaki tüm noktalar tarafından paylaşılan nokta tipini alır. Olası tipler PathPointType sayımından elde edilebilir. |
| startIndex | Int32& | [out] Nokta grubunun başlangıç indeksini alır. |
| endIndex | Int32& | [out] Nokta grubunun bitiş indeksini alır. |

### Dönüş Değeri

Bu yöntem, gruptaki veri noktası sayısını döndürür. Yolda başka grup kalmadıysa, bu yöntem 0 döndürür.

### Ayrıca Bakınız

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


