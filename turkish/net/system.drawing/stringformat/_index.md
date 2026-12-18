---
title: "Sınıf StringFormat"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.StringFormat sınıfı. Hizalama yönü, sekme durakları, üç nokta ekleme, ulusal rakam ikamesi ve OpenType özellikleri gibi metin yerleşim bilgilerini kapsüller. Bu sınıf kalıtılamaz."
type: docs
weight: 1090
url: /tr/net/system.drawing/stringformat/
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
| static [GenericDefault](../../system.drawing/stringformat/genericdefault/) { get; } | Genel bir varsayılan StringFormat nesnesi alır. |
| static [GenericTypographic](../../system.drawing/stringformat/generictypographic/) { get; } | Genel bir tipografik StringFormat nesnesi alır. |
| [Alignment](../../system.drawing/stringformat/alignment/) { get; set; } | Dikey düzlemde metin hizalama bilgisini alır veya ayarlar. |
| [DigitSubstitutionLanguage](../../system.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Yerel rakamların batı rakamlarıyla değiştirildiği durumda kullanılan dili alır. |
| [DigitSubstitutionMethod](../../system.drawing/stringformat/digitsubstitutionmethod/) { get; } | Rakam değişimi için kullanılacak yöntemi alır. |
| [FormatFlags](../../system.drawing/stringformat/formatflags/) { get; set; } | Biçimlendirme bilgilerini içeren bir StringFormatFlags enum değerini alır veya ayarlar. |
| [HotkeyPrefix](../../system.drawing/stringformat/hotkeyprefix/) { get; set; } | Bu StringFormat nesnesi için HotkeyPrefix nesnesini alır veya ayarlar. |
| [LineAlignment](../../system.drawing/stringformat/linealignment/) { get; set; } | Yatay düzlemde satır hizalamasını alır veya ayarlar. |
| [Trimming](../../system.drawing/stringformat/trimming/) { get; set; } | Bu StringFormat nesnesi için StringTrimming sayımını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing/stringformat/clone/)() | `StringFormat` nesnesinin tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing/stringformat/dispose/)() | Bu StringFormat nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetTabStops](../../system.drawing/stringformat/gettabstops/)(out float) | Bu StringFormat nesnesi için sekme duraklarını alır. |
| [SetDigitSubstitution](../../system.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Yerel rakamların batı rakamlarıyla değiştirildiği durumda kullanılacak dili ve yöntemi belirtir. |
| [SetMeasurableCharacterRanges](../../system.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | MeasureCharacterRanges yöntemine yapılan bir çağrı ile ölçülen karakter aralıklarını temsil eden CharacterRange yapıların bir dizisini belirtir. |
| [SetTabStops](../../system.drawing/stringformat/settabstops/)(float, float[]) | Bu StringFormat nesnesi için sekme duraklarını ayarlar. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


