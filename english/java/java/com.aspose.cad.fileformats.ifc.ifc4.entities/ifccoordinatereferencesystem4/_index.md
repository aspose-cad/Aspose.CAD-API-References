---
title: "IfcCoordinateReferenceSystem4 Class"
linktitle: "IfcCoordinateReferenceSystem4"
articleTitle: "IfcCoordinateReferenceSystem4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcCoordinateReferenceSystem4 class. IfcCoordinateReferenceSystem"
type: docs
weight: 1490
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifccoordinatereferencesystem4/"
keywords: "IfcCoordinateReferenceSystem4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcCoordinateReferenceSystem4 class

IfcCoordinateReferenceSystem

```java
public abstract class IfcCoordinateReferenceSystem4 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcCoordinateReferenceSystem4](#constructor)() | Initializes a new instance of the IfcCoordinateReferenceSystem4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGeodeticDatum](#getgeodeticdatum)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getVerticalDatum](#getverticaldatum)() |  |
| [hasCoordinateOperation](#hascoordinateoperation)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setGeodeticDatum](#setgeodeticdatum)(IfcIdentifier4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setVerticalDatum](#setverticaldatum)(IfcIdentifier4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcCoordinateReferenceSystem4() {#constructor}

Initializes a new instance of the IfcCoordinateReferenceSystem4 class.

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

### getDescription() {#getdescription}

```java
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getGeodeticDatum() {#getgeodeticdatum}

```java
public final IfcIdentifier4 getGeodeticDatum()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getName() {#getname}

```java
public final IfcLabel4 getName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getVerticalDatum() {#getverticaldatum}

```java
public final IfcIdentifier4 getVerticalDatum()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### hasCoordinateOperation() {#hascoordinateoperation}

```java
public final IfcCollection<IfcCoordinateOperation4> hasCoordinateOperation()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCoordinateOperation4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccoordinateoperation4/)>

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

### setDescription(IfcText4) {#setdescription}

```java
public final void setDescription(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setGeodeticDatum(IfcIdentifier4) {#setgeodeticdatum}

```java
public final void setGeodeticDatum(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setName(IfcLabel4) {#setname}

```java
public final void setName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setVerticalDatum(IfcIdentifier4) {#setverticaldatum}

```java
public final void setVerticalDatum(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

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
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

