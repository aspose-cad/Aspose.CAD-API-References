---
title: "IfcTrimmedCurve4 Class"
linktitle: "IfcTrimmedCurve4"
articleTitle: "IfcTrimmedCurve4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcTrimmedCurve4 class."
type: docs
weight: 7350
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifctrimmedcurve4/"
keywords: "IfcTrimmedCurve4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTrimmedCurve4 class



```java
public class IfcTrimmedCurve4 extends IfcBoundedCurve4 implements com.aspose.cad_internal.fileformats.ifc.IIfcTrimmedCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTrimmedCurve4](#constructor)() | Initializes a new instance of the IfcTrimmedCurve4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBasisCurve](#getbasiscurve)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getMasterRepresentation](#getmasterrepresentation)() |  |
| [getSenseAgreement](#getsenseagreement)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [getTrim1](#gettrim1)() |  |
| [getTrim2](#gettrim2)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setBasisCurve](#setbasiscurve)(IfcCurve4) |  |
| [setMasterRepresentation](#setmasterrepresentation)(IfcTrimmingPreference4) |  |
| [setSenseAgreement](#setsenseagreement)(IfcBoolean4) |  |
| [setTrim1](#settrim1)(IfcCollection&lt;IfcTrimmingSelect4&gt;) |  |
| [setTrim2](#settrim2)(IfcCollection&lt;IfcTrimmingSelect4&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTrimmedCurve4() {#constructor}

Initializes a new instance of the IfcTrimmedCurve4 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBasisCurve() {#getbasiscurve}

```java
public final IfcCurve4 getBasisCurve()
```

**Returns:** [IfcCurve4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccurve4/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getMasterRepresentation() {#getmasterrepresentation}

```java
public final IfcTrimmingPreference4 getMasterRepresentation()
```

**Returns:** [IfcTrimmingPreference4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctrimmingpreference4/)

### getSenseAgreement() {#getsenseagreement}

```java
public final IfcBoolean4 getSenseAgreement()
```

**Returns:** [IfcBoolean4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcboolean4/)

### getTrim1() {#gettrim1}

```java
public final IfcCollection<IfcTrimmingSelect4> getTrim1()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTrimmingSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctrimmingselect4/)>

### getTrim2() {#gettrim2}

```java
public final IfcCollection<IfcTrimmingSelect4> getTrim2()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTrimmingSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctrimmingselect4/)>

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

### setBasisCurve(IfcCurve4) {#setbasiscurve}

```java
public final void setBasisCurve(IfcCurve4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCurve4 |  |

### setMasterRepresentation(IfcTrimmingPreference4) {#setmasterrepresentation}

```java
public final void setMasterRepresentation(IfcTrimmingPreference4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTrimmingPreference4 |  |

### setSenseAgreement(IfcBoolean4) {#setsenseagreement}

```java
public final void setSenseAgreement(IfcBoolean4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBoolean4 |  |

### setTrim1(IfcCollection&lt;IfcTrimmingSelect4&gt;) {#settrim1}

```java
public final void setTrim1(IfcCollection<IfcTrimmingSelect4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTrimmingSelect4> |  |

### setTrim2(IfcCollection&lt;IfcTrimmingSelect4&gt;) {#settrim2}

```java
public final void setTrim2(IfcCollection<IfcTrimmingSelect4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTrimmingSelect4> |  |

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

* class [IfcBoundedCurve4](../ifcboundedcurve4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

