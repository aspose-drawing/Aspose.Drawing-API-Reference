---
title: "Sınıf StringFormat"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.StringFormat class. Hizalama, yönelim ve sekme durakları gibi metin düzenleme bilgilerini, üç nokta ekleme ve ulusal rakam ikamesi ve OpenType özellikleri gibi görüntü manipülasyonlarını kapsar. Bu sınıf miras alınamaz"
type: docs
weight: 1090
url: /tr/net/aspose.drawing/stringformat/
---
## StringFormat class

Metin yerleşim bilgilerini (hizalama, yönelim ve sekme durakları gibi) ve görüntü manipülasyonlarını (üç nokta ekleme ve ulusal rakam ikamesi gibi) ve OpenType özelliklerini kapsar. Bu sınıf miras alınamaz.

```csharp
public sealed class StringFormat : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | `StringFormat` sınıfının yeni bir örneğini başlatır. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Belirtilen mevcut StringFormat nesnesinden `StringFormat` sınıfının yeni bir örneğini başlatır. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Belirtilen StringFormatFlags enum değerleriyle `StringFormat` sınıfının yeni bir örneğini başlatır. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Belirtilen [`StringFormatFlags`](../stringformatflags/) enum ve dil ile `StringFormat` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Genel bir varsayılan StringFormat nesnesi alır. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Genel bir tipografik StringFormat nesnesi alır. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Dikey düzlemde metin hizalama bilgisini alır veya ayarlar. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Yerel rakamların batı rakamlarıyla değiştirildiği durumda kullanılan dili alır. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Rakam değişimi için kullanılacak yöntemi alır. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Biçimlendirme bilgilerini içeren bir StringFormatFlags enum değerini alır veya ayarlar. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Bu StringFormat nesnesi için HotkeyPrefix nesnesini alır veya ayarlar. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Yatay düzlemde satır hizalamasını alır veya ayarlar. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Bu StringFormat nesnesi için StringTrimming sayımını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | `StringFormat` nesnesinin tam bir kopyasını oluşturur. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Bu StringFormat nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Bu StringFormat nesnesi için sekme duraklarını alır. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Yerel rakamların batı rakamlarıyla değiştirildiği durumda kullanılacak dili ve yöntemi belirtir. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | MeasureCharacterRanges yöntemine yapılan bir çağrı ile ölçülen karakter aralıklarını temsil eden CharacterRange yapıların bir dizisini belirtir. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Bu StringFormat nesnesi için sekme duraklarını ayarlar. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


