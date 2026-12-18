---
title: "クラス Metered"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.AsposeDrawing.Metered クラス。メータキーを設定するメソッドを提供します"
type: docs
weight: 30
url: /ja/net/system.drawing.asposedrawing/metered/
---
## Metered class

メーターキーを設定するためのメソッドを提供します。

```csharp
public sealed class Metered : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Metered](metered/)() | `Metered` クラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | メータの公開キーと秘密キーを設定します |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | 消費クレジットを取得します。 |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | 消費ファイルサイズを取得します。 |

## 例

この例では、メータの公開キーと秘密キーを設定しようとします。

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### 参照

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


