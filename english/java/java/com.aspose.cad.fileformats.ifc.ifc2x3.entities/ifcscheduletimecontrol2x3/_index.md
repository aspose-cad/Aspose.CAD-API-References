---
title: "IfcScheduleTimeControl2X3 Class"
linktitle: "IfcScheduleTimeControl2X3"
articleTitle: "IfcScheduleTimeControl2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcScheduleTimeControl2X3 class. IfcScheduleTimeControl"
type: docs
weight: 5040
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcscheduletimecontrol2x3/"
keywords: "IfcScheduleTimeControl2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcScheduleTimeControl2X3 class

IfcScheduleTimeControl

```java
public class IfcScheduleTimeControl2X3 extends IfcControl2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcScheduleTimeControl2X3](#constructor)() | Initializes a new instance of the IfcScheduleTimeControl2X3 class. |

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
| [getControls](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccontrol2x3/#getcontrols)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEarlyFinish](#getearlyfinish)() |  |
| [getEarlyStart](#getearlystart)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFinishFloat](#getfinishfloat)() |  |
| [getFreeFloat](#getfreefloat)() |  |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLateFinish](#getlatefinish)() |  |
| [getLateStart](#getlatestart)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getRemainingTime](#getremainingtime)() |  |
| [getScheduleDuration](#getscheduleduration)() |  |
| [getScheduleFinish](#getschedulefinish)() |  |
| [getScheduleStart](#getschedulestart)() |  |
| [getScheduleTimeControlAssigned](#getscheduletimecontrolassigned)() |  |
| [getStartFloat](#getstartfloat)() |  |
| [getStatusTime](#getstatustime)() |  |
| [getTotalFloat](#gettotalfloat)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isCritical](#iscritical)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setActualDuration](#setactualduration)(IfcTimeMeasure2X3) |  |
| [setActualFinish](#setactualfinish)(IfcDateTimeSelect2X3) |  |
| [setActualStart](#setactualstart)(IfcDateTimeSelect2X3) |  |
| [setCompletion](#setcompletion)(IfcPositiveRatioMeasure2X3) |  |
| [setCritical](#setcritical)(boolean) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setEarlyFinish](#setearlyfinish)(IfcDateTimeSelect2X3) |  |
| [setEarlyStart](#setearlystart)(IfcDateTimeSelect2X3) |  |
| [setFinishFloat](#setfinishfloat)(IfcTimeMeasure2X3) |  |
| [setFreeFloat](#setfreefloat)(IfcTimeMeasure2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setLateFinish](#setlatefinish)(IfcDateTimeSelect2X3) |  |
| [setLateStart](#setlatestart)(IfcDateTimeSelect2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setRemainingTime](#setremainingtime)(IfcTimeMeasure2X3) |  |
| [setScheduleDuration](#setscheduleduration)(IfcTimeMeasure2X3) |  |
| [setScheduleFinish](#setschedulefinish)(IfcDateTimeSelect2X3) |  |
| [setScheduleStart](#setschedulestart)(IfcDateTimeSelect2X3) |  |
| [setStartFloat](#setstartfloat)(IfcTimeMeasure2X3) |  |
| [setStatusTime](#setstatustime)(IfcDateTimeSelect2X3) |  |
| [setTotalFloat](#settotalfloat)(IfcTimeMeasure2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcScheduleTimeControl2X3() {#constructor}

Initializes a new instance of the IfcScheduleTimeControl2X3 class.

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
public final IfcTimeMeasure2X3 getActualDuration()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getActualFinish() {#getactualfinish}

```java
public final IfcDateTimeSelect2X3 getActualFinish()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getActualStart() {#getactualstart}

```java
public final IfcDateTimeSelect2X3 getActualStart()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompletion() {#getcompletion}

```java
public final IfcPositiveRatioMeasure2X3 getCompletion()
```

**Returns:** [IfcPositiveRatioMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositiveratiomeasure2x3/)

### getEarlyFinish() {#getearlyfinish}

```java
public final IfcDateTimeSelect2X3 getEarlyFinish()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getEarlyStart() {#getearlystart}

```java
public final IfcDateTimeSelect2X3 getEarlyStart()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getFinishFloat() {#getfinishfloat}

```java
public final IfcTimeMeasure2X3 getFinishFloat()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getFreeFloat() {#getfreefloat}

```java
public final IfcTimeMeasure2X3 getFreeFloat()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getLateFinish() {#getlatefinish}

```java
public final IfcDateTimeSelect2X3 getLateFinish()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getLateStart() {#getlatestart}

```java
public final IfcDateTimeSelect2X3 getLateStart()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getRemainingTime() {#getremainingtime}

```java
public final IfcTimeMeasure2X3 getRemainingTime()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getScheduleDuration() {#getscheduleduration}

```java
public final IfcTimeMeasure2X3 getScheduleDuration()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getScheduleFinish() {#getschedulefinish}

```java
public final IfcDateTimeSelect2X3 getScheduleFinish()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getScheduleStart() {#getschedulestart}

```java
public final IfcDateTimeSelect2X3 getScheduleStart()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getScheduleTimeControlAssigned() {#getscheduletimecontrolassigned}

```java
public final IfcRelAssignsTasks2X3 getScheduleTimeControlAssigned()
```

**Returns:** [IfcRelAssignsTasks2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelassignstasks2x3/)

### getStartFloat() {#getstartfloat}

```java
public final IfcTimeMeasure2X3 getStartFloat()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getStatusTime() {#getstatustime}

```java
public final IfcDateTimeSelect2X3 getStatusTime()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getTotalFloat() {#gettotalfloat}

```java
public final IfcTimeMeasure2X3 getTotalFloat()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCritical() {#iscritical}

```java
public final boolean isCritical()
```

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setActualDuration(IfcTimeMeasure2X3) {#setactualduration}

```java
public final void setActualDuration(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setActualFinish(IfcDateTimeSelect2X3) {#setactualfinish}

```java
public final void setActualFinish(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setActualStart(IfcDateTimeSelect2X3) {#setactualstart}

```java
public final void setActualStart(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setCompletion(IfcPositiveRatioMeasure2X3) {#setcompletion}

```java
public final void setCompletion(IfcPositiveRatioMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveRatioMeasure2X3 |  |

### setCritical(boolean) {#setcritical}

```java
public final void setCritical(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setEarlyFinish(IfcDateTimeSelect2X3) {#setearlyfinish}

```java
public final void setEarlyFinish(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setEarlyStart(IfcDateTimeSelect2X3) {#setearlystart}

```java
public final void setEarlyStart(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setFinishFloat(IfcTimeMeasure2X3) {#setfinishfloat}

```java
public final void setFinishFloat(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setFreeFloat(IfcTimeMeasure2X3) {#setfreefloat}

```java
public final void setFreeFloat(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setLateFinish(IfcDateTimeSelect2X3) {#setlatefinish}

```java
public final void setLateFinish(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setLateStart(IfcDateTimeSelect2X3) {#setlatestart}

```java
public final void setLateStart(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setRemainingTime(IfcTimeMeasure2X3) {#setremainingtime}

```java
public final void setRemainingTime(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setScheduleDuration(IfcTimeMeasure2X3) {#setscheduleduration}

```java
public final void setScheduleDuration(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setScheduleFinish(IfcDateTimeSelect2X3) {#setschedulefinish}

```java
public final void setScheduleFinish(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setScheduleStart(IfcDateTimeSelect2X3) {#setschedulestart}

```java
public final void setScheduleStart(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setStartFloat(IfcTimeMeasure2X3) {#setstartfloat}

```java
public final void setStartFloat(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setStatusTime(IfcDateTimeSelect2X3) {#setstatustime}

```java
public final void setStatusTime(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setTotalFloat(IfcTimeMeasure2X3) {#settotalfloat}

```java
public final void setTotalFloat(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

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

* class [IfcControl2X3](../ifccontrol2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

