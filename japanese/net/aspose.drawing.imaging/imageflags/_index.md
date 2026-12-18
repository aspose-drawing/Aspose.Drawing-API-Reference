---
title: "列挙体 ImageFlags"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.ImageFlags 列挙体。Image オブジェクトに含まれるピクセル データの属性を指定します。Flags プロパティはこの列挙体のメンバーを返します。この列挙体は FlagsAttribute 属性を持ち、メンバー値のビット単位の組み合わせを可能にします。"
type: docs
weight: 730
url: /ja/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

[`Image`](../../aspose.drawing/image/) オブジェクトに含まれるピクセル データの属性を指定します。Flags プロパティはこの列挙体のメンバーを返します。この列挙体は FlagsAttribute 属性を持ち、メンバー値のビット単位の組み合わせを可能にします。

```csharp
[Flags]
public enum ImageFlags
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| None | `0` | 形式情報がありません |
| Scalable | `1` | ピクセルデータはスケーラブルです。 |
| HasAlpha | `2` | ピクセルデータはアルファ情報を含みます。 |
| HasTranslucent | `4` | ピクセルデータが 0（透明）と 255（不透明）以外のアルファ値を持つことを指定します。 |
| PartiallyScalable | `8` | ピクセルデータは部分的にスケーラブルですが、いくつかの制限があります。 |
| ColorSpaceRgb | `10` | ピクセルデータは RGB カラースペースを使用します。 |
| ColorSpaceCmyk | `20` | ピクセルデータは CMYK カラースペースを使用します。 |
| ColorSpaceGray | `40` | ピクセルデータはグレースケールです。 |
| ColorSpaceYcbcr | `80` | 画像が YCBCR カラースペースで保存されていることを指定します。 |
| ColorSpaceYcck | `100` | 画像が YCCK カラースペースで保存されていることを指定します。 |
| HasRealDpi | `1000` | 画像に DPI（ドット毎インチ）情報が保存されていることを指定します。 |
| HasRealPixelSize | `2000` | ピクセルサイズが画像に保存されていることを指定します。 |
| ReadOnly | `10000` | ピクセルデータは読み取り専用です。 |
| Caching | `20000` | ピクセルデータは高速アクセスのためにキャッシュできます。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


