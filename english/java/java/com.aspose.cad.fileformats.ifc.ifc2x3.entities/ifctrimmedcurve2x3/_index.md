---
title: "IfcTrimmedCurve2X3 Class"
linktitle: "IfcTrimmedCurve2X3"
articleTitle: "IfcTrimmedCurve2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcTrimmedCurve2X3 class."
type: docs
weight: 6240
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifctrimmedcurve2x3/"
keywords: "IfcTrimmedCurve2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTrimmedCurve2X3 class



```java
public class IfcTrimmedCurve2X3 extends IfcBoundedCurve2X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcTrimmedCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTrimmedCurve2X3](#constructor)() | Initializes a new instance of the IfcTrimmedCurve2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBasisCurve](#getbasiscurve)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationitem2x3/#getlayerassignments)() |  |
| [getMasterRepresentation](#getmasterrepresentation)() |  |
| [getSenseAgreement](#getsenseagreement)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationitem2x3/#getstyledbyitem)() |  |
| [getTrim1](#gettrim1)() |  |
| [getTrim2](#gettrim2)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setBasisCurve](#setbasiscurve)(IfcCurve2X3) |  |
| [setMasterRepresentation](#setmasterrepresentation)(IfcTrimmingPreference2X3) |  |
| [setSenseAgreement](#setsenseagreement)(boolean) |  |
| [setTrim1](#settrim1)(IfcCollection&lt;IfcTrimmingSelect2X3&gt;) |  |
| [setTrim2](#settrim2)(IfcCollection&lt;IfcTrimmingSelect2X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTrimmedCurve2X3() {#constructor}

Initializes a new instance of the IfcTrimmedCurve2X3 class.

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
public final IfcCurve2X3 getBasisCurve()
```

**Returns:** [IfcCurve2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccurve2x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getMasterRepresentation() {#getmasterrepresentation}

```java
public final IfcTrimmingPreference2X3 getMasterRepresentation()
```

**Returns:** [IfcTrimmingPreference2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctrimmingpreference2x3/)

### getSenseAgreement() {#getsenseagreement}

```java
public final boolean getSenseAgreement()
```

**Returns:** boolean

### getTrim1() {#gettrim1}

```java
public final IfcCollection<IfcTrimmingSelect2X3> getTrim1()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTrimmingSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctrimmingselect2x3/)>

### getTrim2() {#gettrim2}

```java
public final IfcCollection<IfcTrimmingSelect2X3> getTrim2()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTrimmingSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctrimmingselect2x3/)>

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

### setBasisCurve(IfcCurve2X3) {#setbasiscurve}

```java
public final void setBasisCurve(IfcCurve2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCurve2X3 |  |

### setMasterRepresentation(IfcTrimmingPreference2X3) {#setmasterrepresentation}

```java
public final void setMasterRepresentation(IfcTrimmingPreference2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcTrimmingPreference2X3 |  |

### setSenseAgreement(boolean) {#setsenseagreement}

```java
public final void setSenseAgreement(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setTrim1(IfcCollection&lt;IfcTrimmingSelect2X3&gt;) {#settrim1}

```java
public final void setTrim1(IfcCollection<IfcTrimmingSelect2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTrimmingSelect2X3> |  |

### setTrim2(IfcCollection&lt;IfcTrimmingSelect2X3&gt;) {#settrim2}

```java
public final void setTrim2(IfcCollection<IfcTrimmingSelect2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcTrimmingSelect2X3> |  |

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

* class [IfcBoundedCurve2X3](../ifcboundedcurve2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

