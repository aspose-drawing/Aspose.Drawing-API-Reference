---
title: "Sınıf Image"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Image class. Bitmap ve Metafile türevi sınıflar için işlevsellik sağlayan soyut bir temel sınıf"
type: docs
weight: 550
url: /tr/net/aspose.drawing/image/
---
## Image class

Bitmap ve Metafile türevi sınıflar için işlevsellik sağlayan soyut bir temel sınıftır.

```csharp
public abstract class Image : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Image](image/)() | Yeni bir `Image` sınıfı örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Bu Image için [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) bit düzeyi birleşimini temsil eden tam sayıyı alır. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Bu Image içindeki çerçevelerin boyutlarını temsil eden GUID dizisini alır. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Bu Image'in yüksekliğini piksel cinsinden alır. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden yatay çözünürlüğünü alır. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Bu Image için kullanılan renk paletini alır veya ayarlar. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Bu görüntünün genişliğini ve yüksekliğini alır. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Bu Image'in piksel biçimini alır. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Bu Image'de depolanan özellik öğelerinin kimliklerini alır. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Bu Image'de depolanan tüm özellik öğelerini (meta veri parçaları) alır. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Bu Image'in dosya biçimini alır. |
| [Size](../../aspose.drawing/image/size/) { get; } | Bu görüntünün genişliğini ve yüksekliğini piksel cinsinden alır. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Görüntü hakkında ek veri sağlayan bir nesneyi alır veya ayarlar. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden dikey çözünürlüğünü alır. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Bu Image'in genişliğini piksel cinsinden alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Belirtilen dosyadan bir Image oluşturur. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Belirtilen veri akışından bir Image oluşturur. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Belirtilen veri akışından, isteğe bağlı olarak akışta gömülü renk yönetimi bilgilerini kullanarak bir Image oluşturur. |
| [Clone](../../aspose.drawing/image/clone/)() | Bu Image'in tam bir kopyasını oluşturur. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Bu Image tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Belirtilen birimde görüntünün sınırlarını alır. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Belirtilen boyuttaki çerçeve sayısını döndürür. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Bu Image'den belirtilen özellik öğesini alır. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Bu Görüntü için bir küçük resim döndürür. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Bu Görüntüden belirtilen özellik öğesini kaldırır. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Bu yöntem Görüntüyü döndürür, çevirir veya döndürüp çevirir. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. Bu yöntemi, çoklu çerçeve görüntüsünden seçilen çerçeveleri başka bir çoklu çerçeve görüntüsüne kaydetmek için kullanın. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Boyut ve indeks tarafından belirtilen çerçeveyi seçer. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Bu Görüntüde bir özellik öğesi (meta veri parçası) saklar. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Bir GDI bitmapine ait tutamadan bir Bitmap oluşturur. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Belirtilen piksel biçiminin piksel başına bit sayısı cinsinden renk derinliğini döndürür. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Bu Görüntünün piksel biçiminin alfa bilgisi içerip içermediğini gösteren bir değer döndürür. |

## Diğer Üyeler

| Ad | Açıklama |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | [`GetThumbnailImage`](./getthumbnailimage/) yönteminin ne zaman erken iptal edilmesi gerektiğini belirlemek için bir geri çağırma yöntemi sağlar. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


