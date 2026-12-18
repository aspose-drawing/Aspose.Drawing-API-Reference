---
title: "クラス ImageCodecInfo"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.ImageCodecInfo クラス。ImageCodecInfo クラスは、インストールされている画像エンコーダーおよびデコーダー（コーデックと呼ばれる）に関するすべての関連情報を取得するために必要なストレージ メンバーとメソッドを提供します。継承できません。"
type: docs
weight: 720
url: /ja/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo クラスは、インストールされた画像エンコーダーおよびデコーダー（コーデックと呼ばれる）に関するすべての関連情報を取得するために必要なストレージ メンバーとメソッドを提供します。継承できません。

```csharp
public sealed class ImageCodecInfo
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | 特定のコーデックを識別する GUID を含む Guid 構造体を取得または設定します。 |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | コーデックの名前を含む文字列を取得または設定します。 |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | コーデックで使用されるファイル名拡張子を含む文字列を取得または設定します。拡張子はセミコロンで区切られます。 |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | コーデックのファイル形式を説明する文字列を取得または設定します。 |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | コーデックの形式を識別する GUID を含む Guid 構造体を取得または設定します。 |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | コーデックのマルチパーパスインターネットメール拡張 (MIME) タイプを含む文字列を取得または設定します。 |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | フィルタとして使用できるバイトの二次元配列を取得または設定します。 |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | コーデックのシグネチャを表すバイトの二次元配列を取得または設定します。 |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | コーデックのバージョン番号を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | GDI+ に組み込まれた画像デコーダに関する情報を含む ImageCodecInfo オブジェクトの配列を返します。 |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | GDI+ に組み込まれた画像エンコーダに関する情報を含む ImageCodecInfo オブジェクトの配列を返します。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


