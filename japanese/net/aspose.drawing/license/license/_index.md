---
title: "License.License"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "ライセンスコンストラクタ。 このクラスの新しいインスタンスを初期化します。"
type: docs
weight: 10
url: /ja/net/aspose.drawing/license/license/
---
## License constructor

このクラスの新しいインスタンスを初期化します。

```csharp
public License()
```

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出し元アセンブリが含まれるフォルダー、エントリ アセンブリのフォルダー、そして呼び出し元アセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンス ファイルを検索しようとします。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

コンポーネント jar ファイル:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### 参照

* class [License](../)
* namespace [Aspose.Drawing](../../license/)
* assembly [Aspose.Drawing.Common](../../../)


