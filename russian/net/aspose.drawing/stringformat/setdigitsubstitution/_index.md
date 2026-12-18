---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод StringFormat. Указывает язык и метод, используемые при замене локальных цифр на западные."
type: docs
weight: 140
url: /ru/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Указывает язык и метод, которые будут использоваться, когда локальные цифры заменяются западными цифрами.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| язык | Int32 | Идентификатор языка National Language Support (NLS), который определяет язык, используемый при замене локальных цифр на западные. Вы можете передать свойство LCID объекта CultureInfo в качестве идентификатора языка NLS. Например, предположим, что вы создаёте объект CultureInfo, передавая строку `\"ar-EG\"` в конструктор CultureInfo. Если вы передадите свойство LCID этого объекта CultureInfo вместе с параметром Traditional в метод Int32,StringDigitSubstitute), то арабско‑индикские цифры будут заменены на западные цифры во время отображения. |
| заменять | StringDigitSubstitute | Элемент перечисления StringDigitSubstitute, определяющий способ отображения цифр. |

### См. также

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


