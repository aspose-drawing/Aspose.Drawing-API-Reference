---
title: "クラス ImageAttributes"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Imaging.ImageAttributes クラス。レンダリング中にビットマップとメタファイルの色がどのように操作されるかに関する情報を含みます。"
type: docs
weight: 730
url: /ja/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

レンダリング中にビットマップとメタファイルの色がどのように操作されるかに関する情報を含みます。

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [ImageAttributes](imageattributes/)() | デフォルト コンストラクタです。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | この ImageAttributes オブジェクトのブラシ カラーリマップ テーブルをクリアします。 |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | デフォルト カテゴリのカラキー（透過範囲）をクリアします。 |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | 指定されたカテゴリのカラキー（透過範囲）をクリアします。 |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | デフォルト カテゴリのカラー調整マトリックスをクリアします。 |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | 指定されたカテゴリのカラー調整マトリックスをクリアします。 |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | デフォルト カテゴリのガンマ補正を無効にします。 |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | 指定されたカテゴリのガンマ補正を無効にします。 |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | デフォルト カテゴリの NoOp 設定をクリアします。 |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | 指定されたカテゴリの NoOp 設定をクリアします。 |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | デフォルト カテゴリの CMYK（シアン・マゼンタ・イエロー・ブラック）出力チャンネル設定をクリアします。 |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | 指定されたカテゴリの（シアン・マゼンタ・イエロー・ブラック）出力チャンネル設定をクリアします。 |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | デフォルトカテゴリの出力チャンネルのカラープロファイル設定をクリアします。 |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | 指定されたカテゴリの出力チャンネルのカラープロファイル設定をクリアします。 |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | デフォルトカテゴリのカラーリマップテーブルをクリアします。 |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | 指定されたカテゴリのカラーリマップテーブルをクリアします。 |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | デフォルトカテゴリのしきい値をクリアします。 |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | 指定されたカテゴリのしきい値をクリアします。 |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | この ImageAttributes オブジェクトの正確なコピーを作成します。 |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | この ImageAttributes オブジェクトが使用しているすべてのリソースを解放します。 |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | 指定されたカテゴリの調整設定に従って、パレット内の色を調整します。 |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | ブラシカテゴリのカラーリマップテーブルを設定します。 |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | デフォルトカテゴリのカラーキーを設定します。 |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | 指定されたカテゴリのカラーキー（透明度範囲）を設定します。 |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | デフォルトカテゴリのカラー調整マトリックスとグレースケール調整マトリックスを設定します。 |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | デフォルトカテゴリのカラー調整マトリックスとグレースケール調整マトリックスを設定します。 |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 指定されたカテゴリのカラー調整マトリックスとグレースケール調整マトリックスを設定します。 |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | デフォルトカテゴリのカラー調整マトリックスを設定します。 |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | デフォルトカテゴリのカラー調整マトリックスを設定します。 |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 指定されたカテゴリのカラー調整マトリックスを設定します。 |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | デフォルトカテゴリのガンマ値を設定します。 |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | 指定されたカテゴリのガンマ値を設定します。 |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | デフォルトカテゴリのカラー調整をオフにします。[`ClearNoOp`](./clearnoop/) メソッドを呼び出すことで、[`SetNoOp`](./setnoop/) メソッドを呼び出す前に設定されていたカラー調整設定を復元できます。 |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | 指定されたカテゴリのカラー調整をオフにします。[`ClearNoOp`](./clearnoop/) メソッドを呼び出すことで、[`SetNoOp`](./setnoop/) メソッドを呼び出す前に設定されていたカラー調整設定を復元できます。 |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | デフォルトカテゴリのCMYK（シアン・マゼンタ・イエロー・ブラック）出力チャンネルを設定します。 |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | 指定されたカテゴリのCMYK（シアン・マゼンタ・イエロー・ブラック）出力チャンネルを設定します。 |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | デフォルトカテゴリの出力チャンネルのカラープロファイルファイルを設定します。 |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | 指定されたカテゴリの出力チャンネルのカラープロファイルファイルを設定します。 |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | デフォルトカテゴリのカラーリマップテーブルを設定します。 |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | 指定されたカテゴリのカラーリマップテーブルを設定します。 |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | デフォルトカテゴリのしきい値（透明度範囲）を設定します。 |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | 指定されたカテゴリのしきい値（透明度範囲）を設定します。 |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。 |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードとカラーを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。 |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードとカラーを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。 |

### 参照

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


