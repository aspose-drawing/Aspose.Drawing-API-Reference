---
title: "クラス ライセンス"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.License クラス。コンポーネントのライセンスを付与するメソッドを提供します。"
type: docs
weight: 860
url: /ja/net/aspose.drawing/license/
---
## License class

コンポーネントをライセンスするためのメソッドを提供します。

```csharp
public class License
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [License](license/)() | このクラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | コンポーネントにライセンスを付与します。 |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | コンポーネントにライセンスを付与します。 |

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出し元アセンブリが含まれるフォルダー、エントリ アセンブリのフォルダー、そして呼び出し元アセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンス ファイルを検索しようとします。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


