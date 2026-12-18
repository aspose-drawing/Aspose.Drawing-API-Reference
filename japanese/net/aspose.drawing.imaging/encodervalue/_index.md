---
title: "列挙体 EncoderValue"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.EncoderValue enum. EncoderParameters または EncoderParameters メソッドを使用する際に、JPEG または TIFF 画像エンコーダーに渡されるパラメータ値を指定するために使用されます。"
type: docs
weight: 690
url: /ja/net/aspose.drawing.imaging/encodervalue/
---
## EncoderValue enumeration

JPEG または TIFF 画像エンコーダに渡すパラメータ値を、EncoderParameters) または EncoderParameters) メソッドを使用する際に指定します。

```csharp
public enum EncoderValue
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| ColorTypeCMYK | `0` | GDI+ バージョン 1.0 では使用されません。 |
| ColorTypeYCCK | `1` | GDI+ バージョン 1.0 では使用されません。 |
| CompressionLZW | `2` | LZW 圧縮方式を指定します。Compression カテゴリに属するパラメータとして TIFF エンコーダーに渡すことができます。 |
| CompressionCCITT3 | `3` | CCITT3 圧縮方式を指定します。Compression カテゴリに属するパラメータとして TIFF エンコーダーに渡すことができます。 |
| CompressionCCITT4 | `4` | CCITT4 圧縮方式を指定します。Compression カテゴリに属するパラメータとして TIFF エンコーダーに渡すことができます。 |
| CompressionRle | `5` | RLE 圧縮方式を指定します。Compression カテゴリに属するパラメータとして TIFF エンコーダーに渡すことができます。 |
| CompressionNone | `6` | 圧縮なしを指定します。圧縮カテゴリに属するパラメータとして TIFF エンコーダに渡すことができます。 |
| ScanMethodInterlaced | `7` | GDI+ バージョン 1.0 では使用されません。 |
| ScanMethodNonInterlaced | `8` | GDI+ バージョン 1.0 では使用されません。 |
| VersionGif87 | `9` | GDI+ バージョン 1.0 では使用されません。 |
| VersionGif89 | `10` | GDI+ バージョン 1.0 では使用されません。 |
| RenderProgressive | `11` | GDI+ バージョン 1.0 では使用されません。 |
| RenderNonProgressive | `12` | GDI+ バージョン 1.0 では使用されません。 |
| TransformRotate90 | `13` | 画像を中心を基点に時計回りに 90 度回転させることを指定します。変換カテゴリに属するパラメータとして JPEG エンコーダに渡すことができます。 |
| TransformRotate180 | `14` | 画像を中心を基点に 180 度回転させることを指定します。変換カテゴリに属するパラメータとして JPEG エンコーダに渡すことができます。 |
| TransformRotate270 | `15` | 画像を中心を基点に時計回りに 270 度回転させることを指定します。変換カテゴリに属するパラメータとして JPEG エンコーダに渡すことができます。 |
| TransformFlipHorizontal | `16` | 画像を水平に反転（垂直軸について）することを指定します。変換カテゴリに属するパラメータとして JPEG エンコーダに渡すことができます。 |
| TransformFlipVertical | `17` | 画像を垂直に反転（水平軸について）することを指定します。変換カテゴリに属するパラメータとして JPEG エンコーダに渡すことができます。 |
| MultiFrame | `18` | 画像に複数のフレーム（ページ）があることを指定します。保存フラグカテゴリに属するパラメータとして TIFF エンコーダに渡すことができます。 |
| LastFrame | `19` | 複数フレーム画像の最後のフレームを指定します。保存フラグカテゴリに属するパラメータとして TIFF エンコーダに渡すことができます。 |
| Flush | `20` | 複数フレームのファイルまたはストリームを閉じることを指定します。保存フラグカテゴリに属するパラメータとして TIFF エンコーダに渡すことができます。 |
| FrameDimensionTime | `21` | GDI+ バージョン 1.0 では使用されません。 |
| FrameDimensionResolution | `22` | GDI+ バージョン 1.0 では使用されません。 |
| FrameDimensionPage | `23` | フレームを画像のページ寸法に追加することを指定します。保存フラグカテゴリに属するパラメータとして TIFF エンコーダに渡すことができます。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


