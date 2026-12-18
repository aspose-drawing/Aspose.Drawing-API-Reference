---
title: "Sınıf Bitmap"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Bitmap sınıfı. Grafik görüntüsü için piksel verileri ve özelliklerinden oluşan bir bitmap'i kapsüller. Bitmap, piksel verileriyle tanımlanan görüntülerle çalışmak için kullanılan bir nesnedir."
type: docs
weight: 10
url: /tr/net/aspose.drawing/bitmap/
---
## Bitmap class

Bir bitmap'i kapsüller; bu bitmap, grafik görüntüsü için piksel verileri ve özniteliklerinden oluşur. Bir `Bitmap` piksel verileriyle tanımlanan görüntülerle çalışmak için kullanılan bir nesnedir.

```csharp
public class Bitmap : Image
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Belirtilen mevcut görüntüden `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Belirtilen veri akışından `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_8)(string) | Belirtilen dosyadan `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Belirtilen boyutla `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Belirtilen veri akışından `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Belirtilen dosyadan `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Belirtilen boyut ve biçimle `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Belirtilen boyut ve piksel verileriyle `Bitmap` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Bu Image için [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) bit düzeyi birleşimini temsil eden tam sayıyı alır. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Bu Image içindeki çerçevelerin boyutlarını temsil eden GUID dizisini alır. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Bu Bitmap'in yüksekliğini, piksel cinsinden alır. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden yatay çözünürlüğünü alır. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Bu Image için kullanılan renk paletini alır veya ayarlar. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Bu görüntünün genişliğini ve yüksekliğini alır. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Bu Image'in piksel biçimini alır. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Bu Image'de depolanan özellik öğelerinin kimliklerini alır. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Bu Image'de depolanan tüm özellik öğelerini (meta veri parçaları) alır. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Bu Image'in dosya biçimini alır. |
| [Size](../../aspose.drawing/image/size/) { get; } | Bu görüntünün genişliğini ve yüksekliğini piksel cinsinden alır. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Görüntü hakkında ek veri sağlayan bir nesneyi alır veya ayarlar. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden dikey çözünürlüğünü alır. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Bu Bitmap'in piksel cinsinden genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Bu Image'in tam bir kopyasını oluşturur. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Rectangle yapısı tarafından tanımlanan ve belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Bu Image tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Belirtilen birimde görüntünün sınırlarını alır. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Belirtilen boyuttaki çerçeve sayısını döndürür. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Bu Bitmap'teki belirtilen pikselin rengini alır. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Bu Image'den belirtilen özellik öğesini alır. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Bu Görüntü için bir küçük resim döndürür. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bir Bitmap'i sistem belleğine kilitler. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Belirtilen rengi bu Bitmap için şeffaf yapar. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Belirtilen rengi bu Bitmap için şeffaf yapar. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Bitmap piksellerini ARGB32 formatında verilen diziye okur. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Bu Görüntüden belirtilen özellik öğesini kaldırır. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Bu yöntem Görüntüyü döndürür, çevirir veya döndürüp çevirir. |
| [Save](../../aspose.drawing/image/save/)(string) | Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. Bu yöntemi, çoklu çerçeve görüntüsünden seçilen çerçeveleri başka bir çoklu çerçeve görüntüsüne kaydetmek için kullanın. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Boyut ve indeks tarafından belirtilen çerçeveyi seçer. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Bu Bitmap'teki belirtilen pikselin rengini ayarlar. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Bu Görüntüde bir özellik öğesi (meta veri parçası) saklar. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Bu Bitmap'in çözünürlüğünü ayarlar. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Bu Bitmap'i sistem belleğinden kilidini açar. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Pikselleri bitmap'e yazar. |

### Ayrıca Bakınız

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


