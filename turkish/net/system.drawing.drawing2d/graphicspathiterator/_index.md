---
title: "Sınıf GraphicsPathIterator"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Drawing2D.GraphicsPathIterator sınıfı. Bir GraphicsPath içindeki alt yolları yineleme ve her alt yolda bulunan şekil türlerini test etme yeteneği sağlar. Bu sınıf miras alınamaz."
type: docs
weight: 270
url: /tr/net/system.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Bir GraphicsPath içindeki alt yolları dolaşma ve her alt yolda bulunan şekil türlerini test etme yeteneği sağlar. Bu sınıf devralınamaz.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | `GraphicsPathIterator` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Yoldaki nokta sayısını alır. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Yoldaki alt yol sayısını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | İlgili [`GraphicsPath`](../graphicspath/) nesnesinin GraphicsPath.PathPoints özelliği ve GraphicsPath.PathTypes özelliği dizilerini belirtilen iki diziye kopyalar. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | İlgili [`GraphicsPath`](../graphicspath/) nesnesinin GraphicsPath.PathPoints özelliği ve GraphicsPath.PathTypes özelliği dizilerini belirtilen iki diziye kopyalar. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Bu `GraphicsPathIterator` ile ilişkili yolun bir eğri içerip içermediğini gösterir. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Bu `GraphicsPathIterator` nesnesi, ona ilişkilendirilmiş bir [`GraphicsPath`](../graphicspath/) nesnesine sahiptir. Bu yöntem, ilişkili [`GraphicsPath`](../graphicspath/) nesnesini yolundaki bir sonraki işaretçiye ilerletir ve mevcut işaretçi ile bir sonraki işaretçi (veya yol sonu) arasındaki tüm noktaları parametre olarak verilen ikinci bir [`GraphicsPath`](../graphicspath/) nesnesine kopyalar. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | `GraphicsPathIterator` nesnesini yoldaki bir sonraki işaretçiye ilerletir ve başlangıç ve bitiş indekslerini [out] parametreleri aracılığıyla döndürür. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Aynı türe sahip bir sonraki veri noktası grubunun başlangıç ve bitiş indekslerini alır. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Bu `GraphicsPathIterator`'ın ilişkili yolundan bir sonraki şekli (alt yolu) alır. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | `GraphicsPathIterator` nesnesini yoldaki bir sonraki alt yola taşır. Bir sonraki alt yolun başlangıç ve bitiş indeksleri [out] parametrelerinde bulunur. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Bu `GraphicsPathIterator` nesnesini ilişkili yolunun başına geri sarar. |

### Ayrıca Bakınız

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


