---
title: "クラス ライセンス"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.AsposeDrawing.License クラス。コンポーネントにライセンスを付与するメソッドを提供します"
type: docs
weight: 20
url: /ja/net/system.drawing.asposedrawing/license/
---
## License class

コンポーネントをライセンスするためのメソッドを提供します。

```csharp
public class License
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [License](license/)() | デフォルト コンストラクタです。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | コンポーネントにライセンスを付与します。 |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | コンポーネントにライセンスを付与します。 |

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出しアセンブリが含まれるフォルダー、エントリアセンブリのフォルダー、そして呼び出しアセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンスファイルを検索しようとします。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### 参照

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


