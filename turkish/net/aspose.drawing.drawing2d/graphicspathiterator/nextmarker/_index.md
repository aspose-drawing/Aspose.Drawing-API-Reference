---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPathIterator yöntemi. GraphicsPathIterator'ı yol içindeki bir sonraki işaretçiye ilerletir ve başlangıç ve bitiş indekslerini out parametreleri aracılığıyla döndürür."
type: docs
weight: 80
url: /tr/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

[`GraphicsPathIterator`](../)`'ı yol içindeki bir sonraki işaretçiye ilerletir ve başlangıç ve bitiş indekslerini [out] parametreleri aracılığıyla döndürür.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| startIndex | Int32& | [out] Bu parametreye sağlanan tamsayı referansı, bir alt yolu başlatan noktanın indeksini alır. |
| endIndex | Int32& | [out] Bu parametreye sağlanan tamsayı referansı, startIndex'in işaret ettiği alt yolun son noktasının indeksini alır. |

### Dönüş Değeri

Bu işaretçi ile bir sonraki işaretçi arasındaki nokta sayısı.

### Ayrıca Bakınız

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Bu [`GraphicsPathIterator`](../) nesnesinin ilişkili bir [`GraphicsPath`](../../graphicspath/) nesnesi vardır. Bu yöntem, ilişkili [`GraphicsPath`](../../graphicspath/) nesnesini yolundaki bir sonraki işaretçiye ilerletir ve mevcut işaretçi ile bir sonraki işaretçi (veya yol sonu) arasındaki tüm noktaları parametre olarak verilen ikinci bir [`GraphicsPath`](../../graphicspath/) nesnesine kopyalar.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| path | GraphicsPath | Noktaların kopyalanacağı [`GraphicsPath`](../../graphicspath/) nesnesi. |

### Dönüş Değeri

Bu işaretçi ile bir sonraki işaretçi arasındaki nokta sayısı.

### Ayrıca Bakınız

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


