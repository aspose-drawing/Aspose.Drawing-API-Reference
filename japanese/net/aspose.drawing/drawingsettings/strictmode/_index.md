---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "DrawingSettings プロパティ。 実装されていない機能のより厳格な検出が有効かどうかを示す値を取得または設定します。"
type: docs
weight: 10
url: /ja/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

実装されていない機能のより厳格な捕捉が有効かどうかを示す値を取得または設定します。

```csharp
public static bool StrictMode { get; set; }
```

## 備考

true に設定すると、現在の実装で正しく動作しない機能やパラメータを使用した場合、ライブラリは NotImplementedException をスローします。false に設定すると、ユーザー プログラムが動作できるように一部のパラメータが無視される場合があります。その場合、描画結果は GDI+ と比較して異なる見た目になることがあります。

### 参照

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


