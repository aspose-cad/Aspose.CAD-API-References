---
title: "IfcTimeSeriesSchedule2X3 Class"
linktitle: "IfcTimeSeriesSchedule2X3"
articleTitle: "IfcTimeSeriesSchedule2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcTimeSeriesSchedule2X3 class. IfcTimeSeriesSchedule"
type: docs
weight: 6160
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseriesschedule2x3/"
keywords: "IfcTimeSeriesSchedule2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTimeSeriesSchedule2X3 class

IfcTimeSeriesSchedule

```java
public class IfcTimeSeriesSchedule2X3 extends IfcControl2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTimeSeriesSchedule2X3](#constructor)() | Initializes a new instance of the IfcTimeSeriesSchedule2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableDates](#getapplicabledates)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getControls](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccontrol2x3/#getcontrols)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getTimeSeries](#gettimeseries)() |  |
| [getTimeSeriesScheduleType](#gettimeseriesscheduletype)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableDates](#setapplicabledates)(IfcCollection&lt;IfcDateTimeSelect2X3&gt;) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setTimeSeries](#settimeseries)(IfcTimeSeries2X3) |  |
| [setTimeSeriesScheduleType](#settimeseriesscheduletype)(IfcTimeSeriesScheduleTypeEnum2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTimeSeriesSchedule2X3() {#constructor}

Initializes a new instance of the IfcTimeSeriesSchedule2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicableDates() {#getapplicabledates}

```java
public final IfcCollection<IfcDateTimeSelect2X3> getApplicableDates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getTimeSeries() {#gettimeseries}

```java
public final IfcTimeSeries2X3 getTimeSeries()
```

**Returns:** [IfcTimeSeries2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/)

### getTimeSeriesScheduleType() {#gettimeseriesscheduletype}

```java
public final IfcTimeSeriesScheduleTypeEnum2X3 getTimeSeriesScheduleType()
```

**Returns:** [IfcTimeSeriesScheduleTypeEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimeseriesscheduletypeenum2x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setApplicableDates(IfcCollection&lt;IfcDateTimeSelect2X3&gt;) {#setapplicabledates}

```java
public final void setApplicableDates(IfcCollection<IfcDateTimeSelect2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcDateTimeSelect2X3> |  |

### setTimeSeries(IfcTimeSeries2X3) {#settimeseries}

```java
public final void setTimeSeries(IfcTimeSeries2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeSeries2X3 |  |

### setTimeSeriesScheduleType(IfcTimeSeriesScheduleTypeEnum2X3) {#settimeseriesscheduletype}

```java
public final void setTimeSeriesScheduleType(IfcTimeSeriesScheduleTypeEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeSeriesScheduleTypeEnum2X3 |  |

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

