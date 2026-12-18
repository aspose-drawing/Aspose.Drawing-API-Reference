---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPathIterator yöntemi. GraphicsPathIterator'ı yol içindeki bir sonraki alt yola taşır. Bir sonraki alt yolun başlangıç ve bitiş indeksleri out parametrelerinde bulunur."
type: docs
weight: 100
url: /tr/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

[`GraphicsPathIterator`](../)`'ı yol içindeki bir sonraki alt yola taşır. Bir sonraki alt yolun başlangıç ve bitiş indeksleri [out] parametrelerinde bulunur.

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| startIndex | Int32& | [out] Bir sonraki alt yolun başlangıç indeksini alır. |
| endIndex | Int32& | [out] Bir sonraki alt yolun bitiş indeksini alır. |
| isClosed | Boolean& | [out] Alt yolun kapalı olup olmadığını gösterir. |

### Dönüş Değeri

Alınan şeklin (alt yol) veri noktası sayısı. Alınacak başka şekil kalmadıysa, sıfır döndürülür.

### Ayrıca Bakınız

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Bu [`GraphicsPathIterator`](../) nesnesinin ilişkili yolundan bir sonraki şekli (alt yolu) alır.

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| path | GraphicsPath | Bu yineleyici için alınan şeklin (alt yol) veri noktalarıyla eşleşecek şekilde veri noktaları ayarlanacak bir [`GraphicsPath`](../../graphicspath/) nesnesi. |
| isClosed | Boolean& | [out] Geçerli alt yolun kapalı olup olmadığını gösterir. Şekil kapalıysa true, aksi takdirde false döner. |

### Dönüş Değeri

Alınan şeklin (alt yol) veri noktası sayısı. Alınacak başka şekil kalmadıysa, sıfır döndürülür.

### Ayrıca Bakınız

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


