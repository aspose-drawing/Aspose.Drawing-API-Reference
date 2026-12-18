---
title: "License.SetLicense"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "License メソッド。 コンポーネントにライセンスを付与します"
type: docs
weight: 20
url: /ja/net/system.drawing.asposedrawing/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

コンポーネントにライセンスを付与します。

```csharp
public void SetLicense(string licenseName)
```

## 備考

次の場所でライセンスを検索しようとします:

1. 明示的なパス。

2. Aspose コンポーネント アセンブリを含むフォルダー。

3. クライアントの呼び出しアセンブリを含むフォルダー。

4. エントリ（スタートアップ）アセンブリを含むフォルダー。

5. クライアントの呼び出しアセンブリ内の埋め込みリソース。

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. 明示的なパス。

2. クライアントの呼び出しアセンブリ内の埋め込みリソース。

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出しアセンブリが含まれるフォルダー、エントリアセンブリのフォルダー、そして呼び出しアセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンスファイルを検索しようとします。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

完全または短いファイル名、または埋め込みリソースの名前にできます。空文字列を使用して評価モードに切り替えます。

### 参照

* class [License](../)
* namespace [System.Drawing.AsposeDrawing](../../license/)
* assembly [Aspose.Drawing](../../../)

---

## SetLicense(Stream) {#setlicense}

コンポーネントにライセンスを付与します。

```csharp
public void SetLicense(Stream stream)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | ライセンスを含むストリーム。 |

## 備考

このメソッドを使用してストリームからライセンスをロードします。

## 例

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)
```

### 参照

* class [License](../)
* namespace [System.Drawing.AsposeDrawing](../../license/)
* assembly [Aspose.Drawing](../../../)


