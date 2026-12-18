---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "StringFormat メソッド。ローカル数字が西洋数字に置き換えられる際に使用される言語と方法を指定します。"
type: docs
weight: 140
url: /ja/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

ローカル数字が西洋数字に置き換えられる際に使用される言語と方法を指定します。

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| language | Int32 | NLS（National Language Support）言語識別子で、ローカル数字が西洋数字に置き換えられる際に使用される言語を指定します。CultureInfo オブジェクトの LCID プロパティを NLS 言語識別子として渡すことができます。例として、文字列 `\"ar-EG\"` を CultureInfo コンストラクタに渡して CultureInfo オブジェクトを作成したとします。その CultureInfo オブジェクトの LCID プロパティを Traditional と共に Int32,StringDigitSubstitute) メソッドに渡すと、表示時にアラビア数字（インディック数字）が西洋数字に置き換えられます。 |
| 置換 | StringDigitSubstitute | StringDigitSubstitute 列挙体の要素で、数字の表示方法を指定します。 |

### 参照

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


