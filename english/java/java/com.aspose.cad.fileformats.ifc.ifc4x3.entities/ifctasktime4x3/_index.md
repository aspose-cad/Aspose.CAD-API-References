---
title: "IfcTaskTime4X3 Class"
linktitle: "IfcTaskTime4X3"
articleTitle: "IfcTaskTime4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcTaskTime4X3 class. IfcTaskTime"
type: docs
weight: 7900
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifctasktime4x3/"
keywords: "IfcTaskTime4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTaskTime4X3 class

IfcTaskTime

```java
public class IfcTaskTime4X3 extends IfcSchedulingTime4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTaskTime4X3](#constructor)() | Initializes a new instance of the IfcTaskTime4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getActualDuration](#getactualduration)() |  |
| [getActualFinish](#getactualfinish)() |  |
| [getActualStart](#getactualstart)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCompletion](#getcompletion)() |  |
| [getDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#getdataorigin)() |  |
| [getDurationType](#getdurationtype)() |  |
| [getEarlyFinish](#getearlyfinish)() |  |
| [getEarlyStart](#getearlystart)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFreeFloat](#getfreefloat)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLateFinish](#getlatefinish)() |  |
| [getLateStart](#getlatestart)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#getname)() |  |
| [getRemainingTime](#getremainingtime)() |  |
| [getScheduleDuration](#getscheduleduration)() |  |
| [getScheduleFinish](#getschedulefinish)() |  |
| [getScheduleStart](#getschedulestart)() |  |
| [getStatusTime](#getstatustime)() |  |
| [getTotalFloat](#gettotalfloat)() |  |
| [getUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#getuserdefineddataorigin)() |  |
| [hashCode](#hashcode)() |  |
| [isCritical](#iscritical)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setActualDuration](#setactualduration)(IfcDuration4X3) |  |
| [setActualFinish](#setactualfinish)(IfcDateTime4X3) |  |
| [setActualStart](#setactualstart)(IfcDateTime4X3) |  |
| [setCompletion](#setcompletion)(IfcPositiveRatioMeasure4X3) |  |
| [setCritical](#setcritical)(IfcBoolean4X3) |  |
| [setDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#setdataorigin)(IfcDataOriginEnum4X3) |  |
| [setDurationType](#setdurationtype)(IfcTaskDurationEnum4X3) |  |
| [setEarlyFinish](#setearlyfinish)(IfcDateTime4X3) |  |
| [setEarlyStart](#setearlystart)(IfcDateTime4X3) |  |
| [setFreeFloat](#setfreefloat)(IfcDuration4X3) |  |
| [setLateFinish](#setlatefinish)(IfcDateTime4X3) |  |
| [setLateStart](#setlatestart)(IfcDateTime4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#setname)(IfcLabel4X3) |  |
| [setRemainingTime](#setremainingtime)(IfcDuration4X3) |  |
| [setScheduleDuration](#setscheduleduration)(IfcDuration4X3) |  |
| [setScheduleFinish](#setschedulefinish)(IfcDateTime4X3) |  |
| [setScheduleStart](#setschedulestart)(IfcDateTime4X3) |  |
| [setStatusTime](#setstatustime)(IfcDateTime4X3) |  |
| [setTotalFloat](#settotalfloat)(IfcDuration4X3) |  |
| [setUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcschedulingtime4x3/#setuserdefineddataorigin)(IfcLabel4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTaskTime4X3() {#constructor}

Initializes a new instance of the IfcTaskTime4X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getActualDuration() {#getactualduration}

```java
public final IfcDuration4X3 getActualDuration()
```

**Returns:** [IfcDuration4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcduration4x3/)

### getActualFinish() {#getactualfinish}

```java
public final IfcDateTime4X3 getActualFinish()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getActualStart() {#getactualstart}

```java
public final IfcDateTime4X3 getActualStart()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompletion() {#getcompletion}

```java
public final IfcPositiveRatioMeasure4X3 getCompletion()
```

**Returns:** [IfcPositiveRatioMeasure4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcpositiveratiomeasure4x3/)

### getDurationType() {#getdurationtype}

```java
public final IfcTaskDurationEnum4X3 getDurationType()
```

**Returns:** [IfcTaskDurationEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctaskdurationenum4x3/)

### getEarlyFinish() {#getearlyfinish}

```java
public final IfcDateTime4X3 getEarlyFinish()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getEarlyStart() {#getearlystart}

```java
public final IfcDateTime4X3 getEarlyStart()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getFreeFloat() {#getfreefloat}

```java
public final IfcDuration4X3 getFreeFloat()
```

**Returns:** [IfcDuration4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcduration4x3/)

### getLateFinish() {#getlatefinish}

```java
public final IfcDateTime4X3 getLateFinish()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getLateStart() {#getlatestart}

```java
public final IfcDateTime4X3 getLateStart()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getRemainingTime() {#getremainingtime}

```java
public final IfcDuration4X3 getRemainingTime()
```

**Returns:** [IfcDuration4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcduration4x3/)

### getScheduleDuration() {#getscheduleduration}

```java
public final IfcDuration4X3 getScheduleDuration()
```

**Returns:** [IfcDuration4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcduration4x3/)

### getScheduleFinish() {#getschedulefinish}

```java
public final IfcDateTime4X3 getScheduleFinish()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getScheduleStart() {#getschedulestart}

```java
public final IfcDateTime4X3 getScheduleStart()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getStatusTime() {#getstatustime}

```java
public final IfcDateTime4X3 getStatusTime()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getTotalFloat() {#gettotalfloat}

```java
public final IfcDuration4X3 getTotalFloat()
```

**Returns:** [IfcDuration4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcduration4x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCritical() {#iscritical}

```java
public final IfcBoolean4X3 isCritical()
```

**Returns:** [IfcBoolean4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcboolean4x3/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setActualDuration(IfcDuration4X3) {#setactualduration}

```java
public final void setActualDuration(IfcDuration4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDuration4X3 |  |

### setActualFinish(IfcDateTime4X3) {#setactualfinish}

```java
public final void setActualFinish(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setActualStart(IfcDateTime4X3) {#setactualstart}

```java
public final void setActualStart(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setCompletion(IfcPositiveRatioMeasure4X3) {#setcompletion}

```java
public final void setCompletion(IfcPositiveRatioMeasure4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveRatioMeasure4X3 |  |

### setCritical(IfcBoolean4X3) {#setcritical}

```java
public final void setCritical(IfcBoolean4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBoolean4X3 |  |

### setDurationType(IfcTaskDurationEnum4X3) {#setdurationtype}

```java
public final void setDurationType(IfcTaskDurationEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTaskDurationEnum4X3 |  |

### setEarlyFinish(IfcDateTime4X3) {#setearlyfinish}

```java
public final void setEarlyFinish(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setEarlyStart(IfcDateTime4X3) {#setearlystart}

```java
public final void setEarlyStart(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setFreeFloat(IfcDuration4X3) {#setfreefloat}

```java
public final void setFreeFloat(IfcDuration4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDuration4X3 |  |

### setLateFinish(IfcDateTime4X3) {#setlatefinish}

```java
public final void setLateFinish(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setLateStart(IfcDateTime4X3) {#setlatestart}

```java
public final void setLateStart(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setRemainingTime(IfcDuration4X3) {#setremainingtime}

```java
public final void setRemainingTime(IfcDuration4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDuration4X3 |  |

### setScheduleDuration(IfcDuration4X3) {#setscheduleduration}

```java
public final void setScheduleDuration(IfcDuration4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDuration4X3 |  |

### setScheduleFinish(IfcDateTime4X3) {#setschedulefinish}

```java
public final void setScheduleFinish(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setScheduleStart(IfcDateTime4X3) {#setschedulestart}

```java
public final void setScheduleStart(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setStatusTime(IfcDateTime4X3) {#setstatustime}

```java
public final void setStatusTime(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setTotalFloat(IfcDuration4X3) {#settotalfloat}

```java
public final void setTotalFloat(IfcDuration4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDuration4X3 |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### wait() {#wait}

```java
public final void wait()
```

### wait(long) {#wait_1}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_2}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [IfcSchedulingTime4X3](../ifcschedulingtime4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

