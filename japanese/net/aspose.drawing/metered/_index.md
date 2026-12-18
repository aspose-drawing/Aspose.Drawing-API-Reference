---
title: "クラス Metered"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Metered クラス。メーターキーを設定するメソッドを提供します。"
type: docs
weight: 870
url: /ja/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | メータの公開キーと秘密キーを設定します |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | 消費クレジットを取得します。 |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | 消費ファイルサイズを取得します。 |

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

コンポーネント jar ファイル:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


