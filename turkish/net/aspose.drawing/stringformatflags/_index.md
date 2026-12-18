---
title: "Enum StringFormatFlags"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.StringFormatFlags enum. Metin dizgileri için görüntüleme ve yerleşim bilgilerini belirtir."
type: docs
weight: 1100
url: /tr/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Metin dizeleri için görüntüleme ve yerleşim bilgilerini belirtir.

```csharp
[Flags]
public enum StringFormatFlags
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| DirectionRightToLeft | `1` | Metin sağdan sola görüntülenir. |
| DirectionVertical | `2` | Metin dikey olarak hizalanır. |
| FitBlackBox | `4` | Karakterlerin bazı bölümlerinin dize yerleşim dikdörtgeninin dışına taşmasına izin verilir. Varsayılan olarak, karakterler taşmayı önlemek için yeniden konumlandırılır. |
| DisplayFormatControl | `20` | Soldan sağa işaret gibi kontrol karakterleri, çıktıda temsil edici bir glif ile gösterilir. |
| NoFontFallback | `400` | İstenen yazı tipinde desteklenmeyen karakterler için alternatif yazı tiplerine geri dönme devre dışı bırakıldı. Eksik karakterler, genellikle açık bir kare olan eksik glif ile gösterilir. |
| MeasureTrailingSpaces | `800` | Her satırın sonundaki boşluk karakterini içerir. Varsayılan olarak MeasureString yöntemi tarafından döndürülen sınır dikdörtgeni, her satırın sonundaki boşluğu dışarı bırakır. Bu bayrağı ayarlayarak ölçümde bu boşluğu dahil edin. |
| NoWrap | `1000` | Bir dikdörtgen içinde biçimlendirme yapılırken satırlar arasındaki metin kaydırma devre dışı bırakılır. Bu bayrak, bir dikdörtgen yerine bir nokta geçirildiğinde veya belirtilen dikdörtgenin satır uzunluğu sıfır olduğunda otomatik olarak uygulanır. |
| LineLimit | `2000` | Biçimlendirme dikdörtgeninde yalnızca tam satırlar yerleştirilir. Varsayılan olarak yerleşim, metnin sonuna kadar veya kırpma sonucu daha fazla satır görünmez hale gelene kadar, hangisi önce gelirse o kadar devam eder. Varsayılan ayarların, satır yüksekliğinin tam katı olmayan bir biçimlendirme dikdörtgeni tarafından son satırın kısmen gizlenmesine izin verdiğini unutmayın. Yalnızca tam satırların görünmesini sağlamak için bu değeri belirtin ve biçimlendirme dikdörtgeninin en az bir satır yüksekliğinde olmasına dikkat edin. |
| NoClip | `4000` | Gliflerin taşan bölümleri ve biçimlendirme dikdörtgeninin dışına ulaşan kaydırılmamış metin gösterime izin verilir. Varsayılan olarak, biçimlendirme dikdörtgeninin dışına çıkan tüm metin ve glif bölümleri kırpılır. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


