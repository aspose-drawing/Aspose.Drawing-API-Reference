---
title: "MeteredExt"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "メーターキーを設定するためのメソッドを提供します。"
type: docs
weight: 33
url: /ja/java/com.aspose.drawing/meteredext/
---
**Inheritance:**
java.lang.Object, [com.aspose.drawing.dynabic.metered.Metered](../../com.aspose.drawing.dynabic.metered/metered)

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class MeteredExt extends Metered implements System.IDisposable
```

メーターキーを設定するためのメソッドを提供します。

--------------------

> ```
> In this example, an attempt will be made to set metered public and private key
>  
>  `
>  
>  [C#]
>  Metered matered = new Metered();
>  matered.SetMeteredKey("PublicKey", "PrivateKey");
>  [Visual Basic]
>  Dim matered As Metered = New Metered
>  matered.SetMeteredKey("PublicKey", "PrivateKey")
>  
>  `
>  
>  `
>  the component jar file:
>  
>  Metered matered = new Metered();
>  matered.setMeteredKey("PublicKey", "PrivateKey");
>  
>  `
> ```
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [MeteredExt()](#MeteredExt--) | [Metered](../../com.aspose.drawing.dynabic.metered/metered) クラスの新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getConsumptionQuantity()](#getConsumptionQuantity--) | 消費ファイルサイズを取得します。 |
| [getConsumptionCredit()](#getConsumptionCredit--) | 消費クレジットを取得します。 |
| [setMeteredKey(String publicKey, String privateKey)](#setMeteredKey-java.lang.String-java.lang.String-) | メータードの公開鍵と秘密鍵を設定します。 |
| [dispose()](#dispose--) | アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
### MeteredExt() {#MeteredExt--}
```
public MeteredExt()
```


[Metered](../../com.aspose.drawing.dynabic.metered/metered) クラスの新しいインスタンスを初期化します。

### getConsumptionQuantity() {#getConsumptionQuantity--}
```
public static BigDecimal getConsumptionQuantity()
```


消費ファイルサイズを取得します。

**Returns:**
java.math.BigDecimal - 消費量を返します
### getConsumptionCredit() {#getConsumptionCredit--}
```
public static BigDecimal getConsumptionCredit()
```


消費クレジットを取得します。

**Returns:**
java.math.BigDecimal - 消費量を返します
### setMeteredKey(String publicKey, String privateKey) {#setMeteredKey-java.lang.String-java.lang.String-}
```
public void setMeteredKey(String publicKey, String privateKey)
```


メータードの公開鍵と秘密鍵を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| publicKey | java.lang.String | 公開キー |
| privateKey | java.lang.String | 秘密キー |

### dispose() {#dispose--}
```
public void dispose()
```


アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。

