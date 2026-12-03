---
title: "EncoderParameter"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يُستخدم لتمرير قيمة أو مصفوفة من القيم إلى مُشفّر الصورة."
type: docs
weight: 20
url: /ar/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

يُستخدم لتمرير قيمة أو مصفوفة من القيم إلى مشفر الصورة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح غير موقع 8‑بت واحد. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وقيمة 8‑بت واحدة. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح 16‑بت واحد. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح 64‑بت واحد. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن \{@link \#\#System\} المحدد وزوج من الأعداد الصحيحة 32‑بت. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وزوج من الأعداد الصحيحة 64‑بت. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | ينشئ مثيلاً جديداً من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وأربعة أعداد صحيحة 32‑بت. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وسلسلة أحرف. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة غير موقّعة 8‑بت. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من البايتات. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة 16‑بت. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة 64‑بت. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفتين من أعداد صحيحة 32‑بت. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفتين من أعداد صحيحة 64‑بت. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وأربع مصفوفات من أعداد صحيحة 32‑بت. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وثلاثة أعداد صحيحة تحدد عدد القيم، ونوع بيانات القيم، ومؤشر إلى القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getEncoder()](#getEncoder--) | يحصل أو يعيّن كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المرتبط بهذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | يحصل أو يعيّن كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المرتبط بهذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [getNumberOfValues()](#getNumberOfValues--) | يحصل على عدد العناصر في مصفوفة القيم المخزنة في هذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [dispose()](#dispose--) | يطلق جميع الموارد المستخدمة من قبل هذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح غير موقّع 8‑بت واحد. يضبط الخاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeByte`، ويضبط الخاصية `EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | byte | عدد صحيح غير موقّع 8‑بت يحدد القيمة المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وقيمة 8‑بت واحدة. يضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeUndefined` أو `EncoderParameterValueType.ValueTypeByte`، ويضبط خاصية `EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | byte | بايت يحدد القيمة المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| غير معرف | boolean | إذا كان true، تُضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeUndefined`؛ وإلا تُضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح 16‑بت واحد. يضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeShort`، ويضبط خاصية `EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | short | عدد صحيح 16‑بت يحدد القيمة المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). يجب أن يكون غير سالب. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وعدد صحيح 64‑بت واحد. يضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeLong` (32 بت)، ويضبط خاصية `EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | long | عدد صحيح 64‑بت يحدد القيمة المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). يجب أن يكون غير سالب. يتم تحويل هذا المعامل إلى عدد صحيح 32‑بت قبل تخزينه في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن \{@link \#\#System\} المحدد وزوج من الأعداد الصحيحة 32‑بت. يمثل الزوج كسرًا، حيث يكون العدد الأول هو البسط والعدد الثاني هو المقام. يضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeRational`، ويضبط خاصية `EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| البسط | int | عدد صحيح 32‑بت يمثل البسط في كسر. يجب أن يكون غير سالب. |
| المقام | int | عدد صحيح 32‑بت يمثل المقام في كسر. يجب أن يكون غير سالب. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وزوج من الأعداد الصحيحة 64‑بت. يمثل الزوج نطاقًا من الأعداد، حيث يكون العدد الأول هو أصغر عدد في النطاق، والعدد الثاني هو أكبر عدد في النطاق. يضبط خاصية `EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeLongRange`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| rangebegin | long | عدد صحيح 64‑بت يمثل أصغر عدد في نطاق من الأعداد. يجب أن يكون غير سالب. يتم تحويل هذا المعامل إلى عدد صحيح 32‑بت قبل تخزينه في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long | عدد صحيح 64‑بت يمثل أكبر عدد في نطاق من الأعداد. يجب أن يكون غير سالب. يتم تحويل هذا المعامل إلى عدد صحيح 32‑بت قبل تخزينه في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


يُنشئ مثيلاً جديدًا من الفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وأربعة أعداد صحيحة 32‑بت. تمثل الأعداد الأربعة نطاقًا من الكسور. تمثل أول عددين أصغر كسر في النطاق، وتمثل العددين المتبقيين أكبر كسر في النطاق. يضبط خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeRationalRange`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى 1.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| numerator1 | int | عدد صحيح 32‑بت يمثل البسط لأصغر كسر في النطاق. يجب أن يكون غير سالب. |
| demoninator1 | int | عدد صحيح 32‑بت يمثل المقام لأصغر كسر في النطاق. يجب أن يكون غير سالب. |
| numerator2 | int | عدد صحيح 32‑بت يمثل البسط لأكبر كسر في النطاق. يجب أن يكون غير سالب. |
| demoninator2 | int | عدد صحيح 32‑بت يمثل المقام لأكبر كسر في النطاق. يجب أن يكون غير سالب. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


يُنشئ مثيلاً جديدًا من الفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وسلسلة أحرف. يتم تحويل السلسلة إلى سلسلة ASCII منتهية بـ NULL قبل تخزينها في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). يضبط خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeAscii`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى طول سلسلة ASCII بما في ذلك الفاصل NULL.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | java.lang.String | سلسلة نصية تحدد القيمة المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


يُنشئ مثيلاً جديدًا من الفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة غير موقعة 8‑بت. يضبط خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeByte`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في المصفوفة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | byte[] | مصفوفة من أعداد صحيحة غير موقعة 8‑بت تحدد القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


يُنشئ مثيلاً جديدًا من الفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من البايتات. يضبط خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeUndefined` أو `EncoderParameterValueType.ValueTypeByte`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في المصفوفة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | byte[] | مصفوفة من البايتات تحدد القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| غير معرف | boolean | إذا كان true، يتم تعيين خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeUndefined`؛ وإلا، يتم تعيين خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


يُنشئ مثيلاً جديدًا من الفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة 16‑بت. يضبط خاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeShort`، ويضبط خاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في المصفوفة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | short[] | مصفوفة من أعداد صحيحة 16‑بت تحدد القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


ينشئ نسخة جديدة من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفة من أعداد صحيحة 64‑بت. يضبط الخاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeLong` (32‑بت)، ويضبط الخاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في المصفوفة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| value | long[] | مصفوفة من أعداد صحيحة 64‑بت تحدد القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. يتم تحويل الأعداد الصحيحة 64‑بت إلى أعداد صحيحة 32‑بت قبل تخزينها في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


ينشئ نسخة جديدة من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفتين من أعداد صحيحة 32‑بت. تمثل المصفوفتان مصفوفة من الكسور. يضبط الخاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeRational`، ويضبط الخاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في مصفوفة `numerator`، والتي يجب أن تكون مساوية لعدد العناصر في مصفوفة `denominator`.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| البسط | int[] | مصفوفة من أعداد صحيحة 32‑بت تحدد البسط للكسور. يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. |
| المقام | int[] | مصفوفة من أعداد صحيحة 32‑بت تحدد المقام للكسور. يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. يتم إقران المقام في فهرس معين مع البسط في نفس الفهرس. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


ينشئ نسخة جديدة من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد ومصفوفتين من أعداد صحيحة 64‑بت. تمثل المصفوفتان نطاقات أعداد صحيحة. يضبط الخاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeLongRange`، ويضبط الخاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في مصفوفة `rangebegin`، والتي يجب أن تكون مساوية لعدد العناصر في مصفوفة `rangeend`.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| rangebegin | long[] | مصفوفة من أعداد صحيحة 64‑بت تحدد القيم الدنيا لنطاقات الأعداد الصحيحة. يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. يتم تحويل الأعداد الصحيحة 64‑بت إلى أعداد صحيحة 32‑بت قبل تخزينها في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long[] | مصفوفة من أعداد صحيحة 64‑بت تحدد القيم القصوى لنطاقات الأعداد الصحيحة. يجب أن تكون الأعداد الصحيحة في المصفوفة غير سالبة. يتم تحويل الأعداد الصحيحة 64‑بت إلى أعداد صحيحة 32‑بت قبل تخزينها في كائن [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters). يتم إقران القيمة القصوى في فهرس معين مع القيمة الدنيا في نفس الفهرس. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


ينشئ نسخة جديدة من فئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) باستخدام كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وأربع مصفوفات من أعداد صحيحة 32‑بت. تمثل المصفوفات الأربع نطاقات كسرية. النطاق الكسري هو مجموعة جميع الكسور من قيمة كسرية دنيا إلى قيمة كسرية قصوى. يضبط الخاصية `P:EncoderParameter.ValueType` إلى `EncoderParameterValueType.ValueTypeRationalRange`، ويضبط الخاصية `P:EncoderParameter.NumberOfValues` إلى عدد العناصر في مصفوفة `numerator1`، والتي يجب أن تكون مساوية لعدد العناصر في المصفوفات الثلاث الأخرى.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| numerator1 | int[] | مصفوفة من أعداد صحيحة 32-بت تحدد البسط للقيم الدنيا للنطاقات. يجب أن تكون الأعداد في المصفوفة غير سالبة. |
| denominator1 | int[] | مصفوفة من أعداد صحيحة 32-بت تحدد المقام للقيم الدنيا للنطاقات. يجب أن تكون الأعداد في المصفوفة غير سالبة. |
| numerator2 | int[] | مصفوفة من أعداد صحيحة 32-بت تحدد البسط للقيم القصوى للنطاقات. يجب أن تكون الأعداد في المصفوفة غير سالبة. |
| denominator2 | int[] | مصفوفة من أعداد صحيحة 32-بت تحدد المقام للقيم القصوى للنطاقات. يجب أن تكون الأعداد في المصفوفة غير سالبة. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


يُنشئ مثيلاً جديدًا لفئة [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) مع كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المحدد وثلاثة أعداد صحيحة تحدد عدد القيم، ونوع بيانات القيم، ومؤشر إلى القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا لفئة المعامل. |
| numberOfValues | int | عدد صحيح يحدد عدد القيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). تم تعيين الخاصية `P:EncoderParameter.NumberOfValues` إلى هذه القيمة. |
| type | int | عضو من تعداد `EncoderParameterValueType` يحدد نوع البيانات للقيم المخزنة في كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). تم تعيين الخاصيتين Type و `P:EncoderParameter.ValueType` إلى هذه القيمة. |
| value | int | مؤشر إلى مصفوفة من القيم من النوع المحدد بواسطة المعامل `type`. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


يحصل على أو يعيّن كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المرتبط بهذا كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا (GUID) الذي يحدد الفئة (على سبيل المثال `Encoder.Quality`، `Encoder.ColorDepth`، أو `Encoder.Compression`) للمعامل المخزن في هذا كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


يحصل على أو يعيّن كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) المرتبط بهذا كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). كائن `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) يضم المعرف الفريد عالميًا (GUID) الذي يحدد الفئة (على سبيل المثال `Encoder.Quality`، `Encoder.ColorDepth`، أو `Encoder.Compression`) للمعامل المخزن في هذا كائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


يحصل على عدد العناصر في مصفوفة القيم المخزنة في هذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


يطلق جميع الموارد المستخدمة من قبل هذا الكائن [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

