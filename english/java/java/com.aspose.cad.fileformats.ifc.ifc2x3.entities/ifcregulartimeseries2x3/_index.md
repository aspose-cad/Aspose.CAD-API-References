---
title: "IfcRegularTimeSeries2X3 Class"
linktitle: "IfcRegularTimeSeries2X3"
articleTitle: "IfcRegularTimeSeries2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcRegularTimeSeries2X3 class. IfcRegularTimeSeries"
type: docs
weight: 4320
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcregulartimeseries2x3/"
keywords: "IfcRegularTimeSeries2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcRegularTimeSeries2X3 class

IfcRegularTimeSeries

```java
public class IfcRegularTimeSeries2X3 extends IfcTimeSeries2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcRegularTimeSeries2X3](#constructor)() | Initializes a new instance of the IfcRegularTimeSeries2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getdataorigin)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getdescription)() |  |
| [getDocumentedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getdocumentedby)() |  |
| [getEndTime](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getendtime)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getname)() |  |
| [getStartTime](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getstarttime)() |  |
| [getTimeSeriesDataType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#gettimeseriesdatatype)() |  |
| [getTimeStep](#gettimestep)() |  |
| [getUnit](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getunit)() |  |
| [getUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#getuserdefineddataorigin)() |  |
| [getValues](#getvalues)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setdataorigin)(IfcDataOriginEnum2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setdescription)(IfcText2X3) |  |
| [setEndTime](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setendtime)(IfcDateTimeSelect2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setname)(IfcLabel2X3) |  |
| [setStartTime](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setstarttime)(IfcDateTimeSelect2X3) |  |
| [setTimeSeriesDataType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#settimeseriesdatatype)(IfcTimeSeriesDataTypeEnum2X3) |  |
| [setTimeStep](#settimestep)(IfcTimeMeasure2X3) |  |
| [setUnit](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setunit)(IfcUnit2X3) |  |
| [setUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseries2x3/#setuserdefineddataorigin)(IfcLabel2X3) |  |
| [setValues](#setvalues)(IfcCollection&lt;IfcTimeSeriesValue2X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcRegularTimeSeries2X3() {#constructor}

Initializes a new instance of the IfcRegularTimeSeries2X3 class.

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

### getTimeStep() {#gettimestep}

```java
public final IfcTimeMeasure2X3 getTimeStep()
```

**Returns:** [IfcTimeMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctimemeasure2x3/)

### getValues() {#getvalues}

```java
public final IfcCollection<IfcTimeSeriesValue2X3> getValues()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTimeSeriesValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctimeseriesvalue2x3/)>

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

### setTimeStep(IfcTimeMeasure2X3) {#settimestep}

```java
public final void setTimeStep(IfcTimeMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure2X3 |  |

### setValues(IfcCollection&lt;IfcTimeSeriesValue2X3&gt;) {#setvalues}

```java
public final void setValues(IfcCollection<IfcTimeSeriesValue2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTimeSeriesValue2X3> |  |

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

* class [IfcTimeSeries2X3](../ifctimeseries2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

