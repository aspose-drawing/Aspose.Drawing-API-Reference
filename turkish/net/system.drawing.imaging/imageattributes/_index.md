---
title: "Sınıf ImageAttributes"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Imaging.ImageAttributes sınıfı. Bitmap ve metafile renklerinin işleme sırasında nasıl değiştirildiğine dair bilgi içerir."
type: docs
weight: 730
url: /tr/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Bitmap ve metafile renklerinin oluşturma sırasında nasıl işlendiğine dair bilgi içerir.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Varsayılan yapıcı. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Bu ImageAttributes nesnesinin fırça renk yeniden eşleme tablosunu temizler. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Varsayılan kategori için renk anahtarını (şeffaflık aralığı) temizler. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Belirtilen kategori için renk anahtarını (şeffaflık aralığı) temizler. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Varsayılan kategori için renk ayarlama matrisini temizler. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini temizler. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Varsayılan kategori için gama düzeltmesini devre dışı bırakır. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Belirtilen kategori için gama düzeltmesini devre dışı bırakır. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Varsayılan kategori için NoOp ayarını temizler. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Belirtilen kategori için NoOp ayarını temizler. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Varsayılan kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalı ayarını temizler. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Belirtilen kategori için (camgöbeği-mor-sarı-siyah) çıkış kanalı ayarını temizler. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Varsayılan kategori için çıkış kanalı renk profili ayarını temizler. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Belirli bir kategori için çıkış kanalı renk profili ayarını temizler. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Varsayılan kategori için renk yeniden eşleme tablosunu temizler. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Belirli bir kategori için renk yeniden eşleme tablosunu temizler. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Varsayılan kategori için eşik değerini temizler. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Belirtilen kategori için eşik değerini temizler. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Bu ImageAttributes nesnesinin tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Bu ImageAttributes nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Belirli bir kategorinin ayarlarına göre bir palet içindeki renkleri ayarlar. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Fırça kategorisi için renk yeniden eşleme tablosunu ayarlar. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Varsayılan kategori için renk anahtarını ayarlar. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Belirtilen kategori için renk anahtarını (şeffaflık aralığı) ayarlar. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Varsayılan kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Varsayılan kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Varsayılan kategori için renk ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Varsayılan kategori için renk ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini ayarlar. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Varsayılan kategori için gama değerini ayarlar. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Belirtilen kategori için gama değerini ayarlar. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Varsayılan kategori için renk ayarlamasını kapatır. [`ClearNoOp`](./clearnoop/) yöntemini çağırarak, [`SetNoOp`](./setnoop/) yöntemine yapılan çağrıdan önceki renk ayarı ayarlarını yeniden etkinleştirebilirsiniz. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Belirtilen kategori için renk ayarlamasını kapatır. [`ClearNoOp`](./clearnoop/) yöntemini çağırarak, [`SetNoOp`](./setnoop/) yöntemine yapılan çağrıdan önceki renk ayarı ayarlarını yeniden etkinleştirebilirsiniz. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Varsayılan kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalını ayarlar. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Belirtilen kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalını ayarlar. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Varsayılan kategori için çıkış kanalı renk profili dosyasını ayarlar. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Belirli bir kategori için çıkış kanalı renk profili dosyasını ayarlar. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Varsayılan kategori için renk yeniden eşleme tablosunu ayarlar. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Belirli bir kategori için renk yeniden eşleme tablosunu ayarlar. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Varsayılan kategori için eşik (şeffaflık aralığı) ayarlar. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Belirtilen kategori için eşik (şeffaflık aralığı) ayarlar. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Bir doku şekil üzerinde veya şekil sınırlarında nasıl döşeneceğine karar vermek için kullanılan sarma modunu ayarlar. Doku, dolduracağı şekilden daha küçük olduğunda şekil boyunca döşenerek doldurulur. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir. |

### Ayrıca Bakınız

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


