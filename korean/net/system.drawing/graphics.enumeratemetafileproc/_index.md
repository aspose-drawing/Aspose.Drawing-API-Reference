---
title: "델리게이트 Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing for .NET API 참조"
description: "EnumerateMetafile 메서드에 대한 콜백 메서드를 제공합니다."
type: docs
weight: 540
url: /ko/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

[`EnumerateMetafile`](../graphics/enumeratemetafile/) 메서드에 대한 콜백 메서드를 제공합니다.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| recordType | EmfPlusRecordType | 메타파일 레코드 유형을 지정하는 [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) 열거형의 멤버입니다. |
| 플래그 | Int32 | 레코드의 속성을 지정하는 플래그 집합입니다. |
| dataSize | Int32 | 레코드 데이터의 바이트 수입니다. |
| data | IntPtr | 레코드 데이터를 포함하는 버퍼에 대한 포인터입니다. |
| callbackData | PlayRecordCallback | 이 인수는 사용되지 않습니다. |

### Return Value

레코드 열거를 계속하려면 true를 반환하고, 그렇지 않으면 false를 반환합니다.

### See Also

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


