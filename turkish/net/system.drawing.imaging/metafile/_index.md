---
title: "Sınıf Metafile"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Imaging.Metafile sınıfı. Grafik metafilesini tanımlar. Bir metafile, kaydedilebilen, oluşturulabilen ve geri oynatılıp görüntülenebilen bir dizi grafik işlemini tanımlayan kayıtlar içerir. Bu sınıf kalıtılamaz."
type: docs
weight: 790
url: /tr/net/system.drawing.imaging/metafile/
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
| [Metafile](metafile/#constructor)(IntPtr, bool) | Belirtilen tutamacı kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Belirtilen tutamacı, bir aygıt bağlamına ve Metafile biçimini belirten bir EmfType sayımına kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Belirtilen veri akışını ve bir aygıt bağlamına Windows tutamacını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Belirtilen dosya adından `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Belirtilen veri akışını, bir aygıt bağlamına Windows tutamacını ve Metafile biçimini belirten bir EmfType sayımını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Belirtilen veri akışını, bir aygıt bağlamına Windows tutamacını ve Metafile biçimini belirten bir EmfType sayımını kullanarak `Metafile` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Bu Görüntü için [`ImageFlags`](../imageflags/) bit düzeyinde birleşimini temsil eden tam sayıyı alır. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Bu Image içindeki çerçevelerin boyutlarını temsil eden GUID dizisini alır. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Bu Metafile'ın piksel cinsinden yüksekliğini alır. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden yatay çözünürlüğünü alır. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Bu Image için kullanılan renk paletini alır veya ayarlar. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Bu görüntünün genişliğini ve yüksekliğini alır. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Bu Image'in piksel biçimini alır. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Bu Image'de depolanan özellik öğelerinin kimliklerini alır. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Bu Image'de depolanan tüm özellik öğelerini (meta veri parçaları) alır. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Bu Image'in dosya biçimini alır. |
| [Size](../../system.drawing/image/size/) { get; } | Bu görüntünün genişliğini ve yüksekliğini piksel cinsinden alır. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Görüntü hakkında ek veri sağlayan bir nesneyi alır veya ayarlar. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden dikey çözünürlüğünü alır. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Bu Metafile'ın piksel cinsinden genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Bu Image'in tam bir kopyasını oluşturur. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Bu Image tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Belirtilen birimde görüntünün sınırlarını alır. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Belirtilen boyuttaki çerçeve sayısını döndürür. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Gelişmiş bir Metafile'a Windows tutamacı döndürür. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Bu Metafile ile ilişkili MetafileHeader'ı döndürür. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Bu Image'den belirtilen özellik öğesini alır. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Bu Görüntü için bir küçük resim döndürür. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Tek bir metafile kaydını oynatır. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Bu Görüntüden belirtilen özellik öğesini kaldırır. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Bu yöntem Görüntüyü döndürür, çevirir veya döndürüp çevirir. |
| [Save](../../system.drawing/image/save/)(string) | Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. Bu yöntemi, çoklu çerçeve görüntüsünden seçilen çerçeveleri başka bir çoklu çerçeve görüntüsüne kaydetmek için kullanın. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Boyut ve indeks tarafından belirtilen çerçeveyi seçer. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Bu Görüntüde bir özellik öğesi (meta veri parçası) saklar. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Belirtilen Metafile ile ilişkili MetafileHeader'ı döndürür. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Belirtilen Metafile ile ilişkili MetafileHeader'ı döndürür. |

### Ayrıca Bakınız

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


