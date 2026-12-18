---
title: "列挙体 ImageLockMode"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Imaging.ImageLockMode 列挙体。LockBits メソッドの flags パラメーターに渡されるフラグを指定します。LockBits メソッドは画像の一部をロックし、ピクセルデータを読み書きできるようにします。"
type: docs
weight: 770
url: /ja/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

[`LockBits`](../../system.drawing/bitmap/lockbits/) メソッドの flags パラメーターに渡されるフラグを指定します。[`LockBits`](../../system.drawing/bitmap/lockbits/) メソッドは画像の一部をロックし、ピクセルデータを読み書きできるようにします。

```csharp
public enum ImageLockMode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| ReadOnly | `1` | 画像の一部が読み取り用にロックされていることを指定します。 |
| WriteOnly | `2` | 画像の一部が書き込み用にロックされていることを指定します。 |
| ReadWrite | `3` | 画像の一部が読み取りまたは書き込み用にロックされていることを指定します。 |
| UserInputBuffer | `4` | ピクセルデータの読み取りまたは書き込みに使用されるバッファがユーザーによって割り当てられることを指定します。このフラグが設定されている場合、[`LockBits`](../../system.drawing/bitmap/lockbits/) メソッドの *flags* パラメーターは入力パラメーターとして機能します（場合によっては出力パラメーターとしても機能します）。このフラグがクリアされている場合、*flags* パラメーターは出力パラメーターとしてのみ機能します。 |

### 参照

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


