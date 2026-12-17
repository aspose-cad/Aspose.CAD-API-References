---
title: "IfcRegularTimeSeries4 Class"
linktitle: "IfcRegularTimeSeries4"
articleTitle: "IfcRegularTimeSeries4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcRegularTimeSeries4 class. IfcRegularTimeSeries"
type: docs
weight: 5090
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcregulartimeseries4/"
keywords: "IfcRegularTimeSeries4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcRegularTimeSeries4 class

IfcRegularTimeSeries

```java
public class IfcRegularTimeSeries4 extends IfcTimeSeries4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcRegularTimeSeries4](#constructor)() | Initializes a new instance of the IfcRegularTimeSeries4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getdataorigin)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getdescription)() |  |
| [getEndTime](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getendtime)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getname)() |  |
| [getStartTime](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getstarttime)() |  |
| [getTimeSeriesDataType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#gettimeseriesdatatype)() |  |
| [getTimeStep](#gettimestep)() |  |
| [getUnit](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getunit)() |  |
| [getUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#getuserdefineddataorigin)() |  |
| [getValues](#getvalues)() |  |
| [hasExternalReference](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#hasexternalreference)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setdataorigin)(IfcDataOriginEnum4) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setdescription)(IfcText4) |  |
| [setEndTime](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setendtime)(IfcDateTime4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setname)(IfcLabel4) |  |
| [setStartTime](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setstarttime)(IfcDateTime4) |  |
| [setTimeSeriesDataType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#settimeseriesdatatype)(IfcTimeSeriesDataTypeEnum4) |  |
| [setTimeStep](#settimestep)(IfcTimeMeasure4) |  |
| [setUnit](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setunit)(IfcUnit4) |  |
| [setUserDefinedDataOrigin](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseries4/#setuserdefineddataorigin)(IfcLabel4) |  |
| [setValues](#setvalues)(IfcCollection&lt;IfcTimeSeriesValue4&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcRegularTimeSeries4() {#constructor}

Initializes a new instance of the IfcRegularTimeSeries4 class.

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
public final IfcTimeMeasure4 getTimeStep()
```

**Returns:** [IfcTimeMeasure4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctimemeasure4/)

### getValues() {#getvalues}

```java
public final IfcCollection<IfcTimeSeriesValue4> getValues()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTimeSeriesValue4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctimeseriesvalue4/)>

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

### setTimeStep(IfcTimeMeasure4) {#settimestep}

```java
public final void setTimeStep(IfcTimeMeasure4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTimeMeasure4 |  |

### setValues(IfcCollection&lt;IfcTimeSeriesValue4&gt;) {#setvalues}

```java
public final void setValues(IfcCollection<IfcTimeSeriesValue4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTimeSeriesValue4> |  |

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

* class [IfcTimeSeries4](../ifctimeseries4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

