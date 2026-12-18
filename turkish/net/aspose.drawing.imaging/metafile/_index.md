---
title: "Sınıf Metafile"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Imaging.Metafile class. Grafik bir metafile tanımlar. Bir metafile, kaydedilebilen, oluşturulabilen ve geri oynatılabilen bir dizi grafik işlemini tanımlayan kayıtlar içerir. Bu sınıf kalıtılamaz."
type: docs
weight: 770
url: /tr/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Bir grafik metafili tanımlar. Bir metafil, kaydedilebilen (oluşturulan) ve geri oynatılabilen (görüntülenen) bir dizi grafik işlemini tanımlayan kayıtlar içerir. Bu sınıf kalıtılamaz.

```csharp
public sealed class Metafile : Image
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Belirtilen veri akışından `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_6)(string) | Belirtilen dosya adından `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Belirtilen tutamacı kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Belirtilen tutamacı, bir aygıt bağlamına ve Metafile biçimini belirten bir EmfType sayımına kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Belirtilen veri akışını ve bir aygıt bağlamına Windows tutamacını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Belirtilen dosya adından `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Belirtilen veri akışını, bir aygıt bağlamına Windows tutamacını ve Metafile biçimini belirten bir EmfType sayımını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Belirtilen veri akışını, bir aygıt bağlamına Windows tutamacını ve Metafile biçimini belirten bir EmfType sayımını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Bu Görüntü için [`ImageFlags`](../imageflags/) bit düzeyinde birleşimini temsil eden tam sayıyı alır. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Bu Image içindeki çerçevelerin boyutlarını temsil eden GUID dizisini alır. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Bu Metafile'ın piksel cinsinden yüksekliğini alır. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden yatay çözünürlüğünü alır. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Bu Image için kullanılan renk paletini alır veya ayarlar. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Bu görüntünün genişliğini ve yüksekliğini alır. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Bu Image'in piksel biçimini alır. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Bu Image'de depolanan özellik öğelerinin kimliklerini alır. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Bu Image'de depolanan tüm özellik öğelerini (meta veri parçaları) alır. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Bu Image'in dosya biçimini alır. |
| [Size](../../aspose.drawing/image/size/) { get; } | Bu görüntünün genişliğini ve yüksekliğini piksel cinsinden alır. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Görüntü hakkında ek veri sağlayan bir nesneyi alır veya ayarlar. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden dikey çözünürlüğünü alır. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Bu Metafile'ın piksel cinsinden genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Bu Image'in tam bir kopyasını oluşturur. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Bu Image tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Belirtilen birimde görüntünün sınırlarını alır. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Belirtilen boyuttaki çerçeve sayısını döndürür. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Gelişmiş bir Metafile'a Windows tutamacı döndürür. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Bu Metafile ile ilişkili MetafileHeader'ı döndürür. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Bu Image'den belirtilen özellik öğesini alır. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Bu Görüntü için bir küçük resim döndürür. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Tek bir metafile kaydını oynatır. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Bu Görüntüden belirtilen özellik öğesini kaldırır. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Bu yöntem Görüntüyü döndürür, çevirir veya döndürüp çevirir. |
| [Save](../../aspose.drawing/image/save/)(string) | Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. Bu yöntemi, çoklu çerçeve görüntüsünden seçilen çerçeveleri başka bir çoklu çerçeve görüntüsüne kaydetmek için kullanın. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Boyut ve indeks tarafından belirtilen çerçeveyi seçer. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Bu Görüntüde bir özellik öğesi (meta veri parçası) saklar. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Belirtilen Metafile ile ilişkili MetafileHeader'ı döndürür. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Belirtilen Metafile ile ilişkili MetafileHeader'ı döndürür. |

### Ayrıca Bakınız

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


