---
title: "PrinterSettings"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد معلومات حول كيفية طباعة المستند بما في ذلك الطابعة التي تقوم بطباعته عند الطباعة من تطبيق Windows Forms."
type: docs
weight: 16
url: /ar/java/com.aspose.drawing.printing/printersettings/
---
**Inheritance:**
java.lang.Object
```
public class PrinterSettings
```

يحدد معلومات حول كيفية طباعة المستند، بما في ذلك الطابعة التي تطبع منه، عند الطباعة من تطبيق Windows Forms.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [PrinterSettings()](#PrinterSettings--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getFromPage()](#getFromPage--) | يحصل على رقم الصفحة الأولى للطباعة. |
| [getPrintRange()](#getPrintRange--) | يحصل على أرقام الصفحات التي حددها المستخدم للطباعة. |
| [getToPage()](#getToPage--) | يحصل على رقم الصفحة الأخيرة للطباعة. |
| [getPrinterName()](#getPrinterName--) | يحصل على اسم الطابعة التي سيتم استخدامها. |
| [setPrinterName(String value)](#setPrinterName-java.lang.String-) | يضبط اسم الطابعة التي سيتم استخدامها. |
### PrinterSettings() {#PrinterSettings--}
```
public PrinterSettings()
```


### getFromPage() {#getFromPage--}
```
public static int getFromPage()
```


يحصل على رقم الصفحة الأولى للطباعة.

**Returns:**
int - رقم الصفحة الأولى للطباعة.
### getPrintRange() {#getPrintRange--}
```
public static int getPrintRange()
```


يحصل على أرقام الصفحات التي حددها المستخدم للطباعة.

**Returns:**
int - أحد قيم `PrintRange`([.getPrintRange](../../null/\#getPrintRange)).
### getToPage() {#getToPage--}
```
public static int getToPage()
```


يحصل على رقم الصفحة الأخيرة للطباعة.

**Returns:**
int - رقم الصفحة الأخيرة للطباعة.
### getPrinterName() {#getPrinterName--}
```
public final String getPrinterName()
```


يحصل على اسم الطابعة التي سيتم استخدامها.

**Returns:**
java.lang.String - اسم الطابعة التي سيتم استخدامها.
### setPrinterName(String value) {#setPrinterName-java.lang.String-}
```
public final void setPrinterName(String value)
```


يضبط اسم الطابعة التي سيتم استخدامها.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.lang.String | اسم الطابعة التي سيتم استخدامها. |

