---
title: "列挙体 MetafileType"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.MetafileType enum. メタファイルのタイプを指定します。"
type: docs
weight: 800
url: /ja/net/aspose.drawing.imaging/metafiletype/
---
## MetafileType enumeration

メタファイルの種類を指定します。

```csharp
public enum MetafileType
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| Invalid | `0` | GDI+ で認識されないメタファイル形式を指定します。 |
| Wmf | `1` | WMF（Windows Metafile）ファイルを指定します。そのようなファイルは GDI レコードのみを含みます。 |
| WmfPlaceable | `2` | 先頭に配置可能メタファイル ヘッダーがある WMF（Windows Metafile）ファイルを指定します。 |
| Emf | `3` | 拡張メタファイル（EMF）ファイルを指定します。そのようなファイルは GDI レコードのみを含みます。 |
| EmfPlusOnly | `4` | EMF+ ファイルを指定します。このファイルは GDI+ レコードのみを含み、GDI+ を使用して表示する必要があります。GDI を使用してレコードを表示すると、予測できない結果になる可能性があります。 |
| EmfPlusDual | `5` | EMF+ Dual ファイルを指定します。このファイルは GDI+ レコードと代替の GDI レコードの両方を含み、GDI または GDI+ のいずれかを使用して表示できます。GDI を使用してレコードを表示すると、品質が若干低下する可能性があります。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


