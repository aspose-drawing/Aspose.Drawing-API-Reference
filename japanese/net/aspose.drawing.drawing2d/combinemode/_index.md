---
title: "列挙体 CombineMode"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.CombineMode 列挙型。異なるクリッピング領域をどのように結合できるかを指定します"
type: docs
weight: 130
url: /ja/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

異なるクリッピング領域をどのように結合できるかを指定します。

```csharp
public enum CombineMode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| Replace | `0` | あるクリッピング領域が別の領域に置き換えられます。 |
| Intersect | `1` | 2 つのクリッピング領域は交差部分を取ることで結合されます。 |
| Union | `2` | 2 つのクリッピング領域は両方の合併集合を取ることで結合されます。 |
| Xor | `3` | 2 つのクリッピング領域は、どちらか一方にのみ囲まれた領域を取り、両方に囲まれた領域は除外することで結合されます。 |
| Exclude | `4` | 既存の領域から新しい領域を除外した結果で既存の領域が置き換えられることを指定します。言い換えれば、新しい領域が既存の領域から除外されます。 |
| Complement | `5` | 新しい領域から既存の領域を除外した結果で既存の領域が置き換えられることを指定します。言い換えれば、既存の領域が新しい領域から除外されます。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


