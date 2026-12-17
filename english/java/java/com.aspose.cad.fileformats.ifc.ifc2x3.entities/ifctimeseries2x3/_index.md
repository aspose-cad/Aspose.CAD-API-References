---
title: "IfcTimeSeries2X3 Class"
linktitle: "IfcTimeSeries2X3"
articleTitle: "IfcTimeSeries2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcTimeSeries2X3 class. IfcTimeSeries"
type: docs
weight: 6140
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/"
keywords: "IfcTimeSeries2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTimeSeries2X3 class

IfcTimeSeries

```java
public abstract class IfcTimeSeries2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTimeSeries2X3](#constructor)() | Initializes a new instance of the IfcTimeSeries2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDataOrigin](#getdataorigin)() |  |
| [getDescription](#getdescription)() |  |
| [getDocumentedBy](#getdocumentedby)() |  |
| [getEndTime](#getendtime)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getStartTime](#getstarttime)() |  |
| [getTimeSeriesDataType](#gettimeseriesdatatype)() |  |
| [getUnit](#getunit)() |  |
| [getUserDefinedDataOrigin](#getuserdefineddataorigin)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDataOrigin](#setdataorigin)(IfcDataOriginEnum2X3) |  |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setEndTime](#setendtime)(IfcDateTimeSelect2X3) |  |
| [setName](#setname)(IfcLabel2X3) |  |
| [setStartTime](#setstarttime)(IfcDateTimeSelect2X3) |  |
| [setTimeSeriesDataType](#settimeseriesdatatype)(IfcTimeSeriesDataTypeEnum2X3) |  |
| [setUnit](#setunit)(IfcUnit2X3) |  |
| [setUserDefinedDataOrigin](#setuserdefineddataorigin)(IfcLabel2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTimeSeries2X3() {#constructor}

Initializes a new instance of the IfcTimeSeries2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDataOrigin() {#getdataorigin}

```java
public final IfcDataOriginEnum2X3 getDataOrigin()
```

**Returns:** [IfcDataOriginEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdataoriginenum2x3/)

### getDescription() {#getdescription}

```java
public final IfcText2X3 getDescription()
```

**Returns:** [IfcText2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctext2x3/)

### getDocumentedBy() {#getdocumentedby}

```java
public final IfcCollection<IfcTimeSeriesReferenceRelationship2X3> getDocumentedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTimeSeriesReferenceRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseriesreferencerelationship2x3/)>

### getEndTime() {#getendtime}

```java
public final IfcDateTimeSelect2X3 getEndTime()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getName() {#getname}

```java
public final IfcLabel2X3 getName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getStartTime() {#getstarttime}

```java
public final IfcDateTimeSelect2X3 getStartTime()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getTimeSeriesDataType() {#gettimeseriesdatatype}

```java
public final IfcTimeSeriesDataTypeEnum2X3 getTimeSeriesDataType()
```

**Returns:** [IfcTimeSeriesDataTypeEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimeseriesdatatypeenum2x3/)

### getUnit() {#getunit}

```java
public final IfcUnit2X3 getUnit()
```

**Returns:** [IfcUnit2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcunit2x3/)

### getUserDefinedDataOrigin() {#getuserdefineddataorigin}

```java
public final IfcLabel2X3 getUserDefinedDataOrigin()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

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

### setDataOrigin(IfcDataOriginEnum2X3) {#setdataorigin}

```java
public final void setDataOrigin(IfcDataOriginEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDataOriginEnum2X3 |  |

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setEndTime(IfcDateTimeSelect2X3) {#setendtime}

```java
public final void setEndTime(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setName(IfcLabel2X3) {#setname}

```java
public final void setName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setStartTime(IfcDateTimeSelect2X3) {#setstarttime}

```java
public final void setStartTime(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setTimeSeriesDataType(IfcTimeSeriesDataTypeEnum2X3) {#settimeseriesdatatype}

```java
public final void setTimeSeriesDataType(IfcTimeSeriesDataTypeEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeSeriesDataTypeEnum2X3 |  |

### setUnit(IfcUnit2X3) {#setunit}

```java
public final void setUnit(IfcUnit2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcUnit2X3 |  |

### setUserDefinedDataOrigin(IfcLabel2X3) {#setuserdefineddataorigin}

```java
public final void setUserDefinedDataOrigin(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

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

* class [IfcEntityBase](../../com.aspose.cad.fileformats.ifc/ifcentitybase/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

