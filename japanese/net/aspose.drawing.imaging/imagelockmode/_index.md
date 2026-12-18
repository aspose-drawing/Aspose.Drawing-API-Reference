---
title: "列挙体 ImageLockMode"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.ImageLockMode 列挙体。LockBits メソッドの flags パラメータに渡されるフラグを指定します。LockBits メソッドは画像の一部をロックし、ピクセル データの読み取りまたは書き込みができるようにします。"
type: docs
weight: 750
url: /ja/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

[`LockBits`](../../aspose.drawing/bitmap/lockbits/) メソッドの flags パラメータに渡されるフラグを指定します。[`LockBits`](../../aspose.drawing/bitmap/lockbits/) メソッドは画像の一部をロックし、ピクセル データの読み取りまたは書き込みができるようにします。

```csharp
public enum ImageLockMode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| ReadOnly | `1` | 画像の一部が読み取り用にロックされていることを指定します。 |
| WriteOnly | `2` | 画像の一部が書き込み用にロックされていることを指定します。 |
| ReadWrite | `3` | 画像の一部が読み取りまたは書き込み用にロックされていることを指定します。 |
| UserInputBuffer | `4` | ピクセル データの読み取りまたは書き込みに使用されるバッファがユーザーによって割り当てられることを指定します。このフラグが設定されている場合、[`LockBits`](../../aspose.drawing/bitmap/lockbits/) メソッドの *flags* パラメータは入力パラメータとして機能します（場合によっては出力パラメータとしても機能します）。このフラグがクリアされている場合、*flags* パラメータは出力パラメータとしてのみ機能します。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


