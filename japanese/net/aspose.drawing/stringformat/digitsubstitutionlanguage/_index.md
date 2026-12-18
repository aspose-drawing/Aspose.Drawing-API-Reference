---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "StringFormat プロパティ。ローカル数字が西洋数字に置き換えられる際に使用される言語を取得します。"
type: docs
weight: 50
url: /ja/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

ローカル数字が西洋数字に置き換えられる際に使用される言語を取得します。

```csharp
public int DigitSubstitutionLanguage { get; }
```

### 戻り値

ローカル数字が西洋数字に置き換えられる際に使用される言語を識別する、National Language Support (NLS) 言語識別子です。NLS 言語識別子として、CultureInfo オブジェクトの LCID プロパティを渡すことができます。例えば、文字列 \"ar-EG\" を CultureInfo コンストラクタに渡して CultureInfo オブジェクトを作成したとします。その CultureInfo オブジェクトの LCID プロパティを `Traditional` と共に [`SetDigitSubstitution`](../setdigitsubstitution/) メソッドに渡すと、表示時にアラビア・インディック数字が西洋数字に置き換えられます。

### 参照

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


