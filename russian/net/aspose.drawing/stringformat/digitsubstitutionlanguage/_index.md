---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Свойство StringFormat. Возвращает язык, который используется, когда локальные цифры заменяются на западные цифры"
type: docs
weight: 50
url: /ru/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Получает язык, который используется, когда локальные цифры заменяются западными цифрами.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Возвращаемое значение

Идентификатор языка National Language Support (NLS), который определяет язык, используемый при замене локальных цифр на западные цифры. Вы можете передать свойство LCID объекта CultureInfo в качестве идентификатора языка NLS. Например, предположим, что вы создаёте объект CultureInfo, передавая строку "ar-EG" конструктору CultureInfo. Если вы передадите свойство LCID этого объекта CultureInfo вместе с .Traditional в метод [`SetDigitSubstitution`](../setdigitsubstitution/), то арабско‑индийские цифры будут заменены на западные цифры во время отображения.

### См. также

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


