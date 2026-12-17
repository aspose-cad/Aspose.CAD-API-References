---
title: "IfcCoordinateReferenceSystem4X3 Class"
linktitle: "IfcCoordinateReferenceSystem4X3"
articleTitle: "IfcCoordinateReferenceSystem4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcCoordinateReferenceSystem4X3 class. IfcCoordinateReferenceSystem"
type: docs
weight: 1680
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccoordinatereferencesystem4x3/"
keywords: "IfcCoordinateReferenceSystem4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcCoordinateReferenceSystem4X3 class

IfcCoordinateReferenceSystem

```java
public abstract class IfcCoordinateReferenceSystem4X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcCoordinateReferenceSystem4X3](#constructor)() | Initializes a new instance of the IfcCoordinateReferenceSystem4X3 class. |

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
| [getWellKnownText](#getwellknowntext)() |  |
| [hasCoordinateOperation](#hascoordinateoperation)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setGeodeticDatum](#setgeodeticdatum)(IfcIdentifier4X3) |  |
| [setName](#setname)(IfcLabel4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcCoordinateReferenceSystem4X3() {#constructor}

Initializes a new instance of the IfcCoordinateReferenceSystem4X3 class.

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
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getGeodeticDatum() {#getgeodeticdatum}

```java
public final IfcIdentifier4X3 getGeodeticDatum()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getName() {#getname}

```java
public final IfcLabel4X3 getName()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getWellKnownText() {#getwellknowntext}

```java
public final IfcCollection<IfcWellKnownText4X3> getWellKnownText()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcWellKnownText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcwellknowntext4x3/)>

### hasCoordinateOperation() {#hascoordinateoperation}

```java
public final IfcCollection<IfcCoordinateOperation4X3> hasCoordinateOperation()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCoordinateOperation4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccoordinateoperation4x3/)>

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

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setGeodeticDatum(IfcIdentifier4X3) {#setgeodeticdatum}

```java
public final void setGeodeticDatum(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setName(IfcLabel4X3) {#setname}

```java
public final void setName(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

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
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

