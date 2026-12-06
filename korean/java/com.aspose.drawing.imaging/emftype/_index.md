---
title: "EmfType"
second_title: "Java용 Aspose.Drawing API 참조"
description: "Enhanced Metafile EMF 파일에 배치되는 레코드의 특성을 지정합니다."
type: docs
weight: 18
url: /ko/java/com.aspose.drawing.imaging/emftype/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class EmfType extends System.Enum
```

Enhanced Metafile (EMF) 파일에 배치되는 레코드의 특성을 지정합니다. 이 열거형은 [Metafile](../../com.aspose.drawing.imaging/metafile) 클래스의 여러 생성자에서 사용됩니다.
## 필드

| 필드 | 설명 |
| --- | --- |
| [EmfOnly](#EmfOnly) | 메타파일의 모든 레코드가 EMF 레코드임을 지정하며, 이는 GDI 또는 GDI+에서 표시될 수 있습니다. |
| [EmfPlusOnly](#EmfPlusOnly) | Specifies that all the records in the metafile are EMF+ records, which can be displayed by GDI+ but not by GDI. |
| [EmfPlusDual](#EmfPlusDual) | Specifies that all EMF+ records in the metafile are associated with an alternate EMF record. |
### EmfOnly {#EmfOnly}
```
public static final int EmfOnly
```


메타파일의 모든 레코드가 EMF 레코드임을 지정하며, 이는 GDI 또는 GDI+에서 표시될 수 있습니다.

### EmfPlusOnly {#EmfPlusOnly}
```
public static final int EmfPlusOnly
```


Specifies that all the records in the metafile are EMF+ records, which can be displayed by GDI+ but not by GDI.

### EmfPlusDual {#EmfPlusDual}
```
public static final int EmfPlusDual
```


Specifies that all EMF+ records in the metafile are associated with an alternate EMF record. Metafiles of type `EmfType.EmfPlusDual` can be displayed by GDI or by GDI+.

