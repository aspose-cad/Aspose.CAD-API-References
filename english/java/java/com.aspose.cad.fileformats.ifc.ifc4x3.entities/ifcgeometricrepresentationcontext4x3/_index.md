---
title: "IfcGeometricRepresentationContext4X3 Class"
linktitle: "IfcGeometricRepresentationContext4X3"
articleTitle: "IfcGeometricRepresentationContext4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcGeometricRepresentationContext4X3 class. IfcGeometricRepresentationContext"
type: docs
weight: 3400
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcgeometricrepresentationcontext4x3/"
keywords: "IfcGeometricRepresentationContext4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcGeometricRepresentationContext4X3 class

IfcGeometricRepresentationContext

```java
public class IfcGeometricRepresentationContext4X3 extends IfcRepresentationContext4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcGeometricRepresentationContext4X3](#constructor)() | Initializes a new instance of the IfcGeometricRepresentationContext4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationcontext4x3/#getcontextidentifier)() |  |
| [getContextType](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationcontext4x3/#getcontexttype)() |  |
| [getCoordinateSpaceDimension](#getcoordinatespacedimension)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getPrecision](#getprecision)() |  |
| [getRepresentationsInContext](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationcontext4x3/#getrepresentationsincontext)() |  |
| [getTrueNorth](#gettruenorth)() |  |
| [getWorldCoordinateSystem](#getworldcoordinatesystem)() |  |
| [hasCoordinateOperation](#hascoordinateoperation)() |  |
| [hasSubContexts](#hassubcontexts)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationcontext4x3/#setcontextidentifier)(IfcLabel4X3) |  |
| [setContextType](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationcontext4x3/#setcontexttype)(IfcLabel4X3) |  |
| [setCoordinateSpaceDimension](#setcoordinatespacedimension)(IfcDimensionCount4X3) |  |
| [setPrecision](#setprecision)(IfcReal4X3) |  |
| [setTrueNorth](#settruenorth)(IfcDirection4X3) |  |
| [setWorldCoordinateSystem](#setworldcoordinatesystem)(IfcAxis2Placement4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcGeometricRepresentationContext4X3() {#constructor}

Initializes a new instance of the IfcGeometricRepresentationContext4X3 class.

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

### getCoordinateSpaceDimension() {#getcoordinatespacedimension}

```java
public final IfcDimensionCount4X3 getCoordinateSpaceDimension()
```

**Returns:** [IfcDimensionCount4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdimensioncount4x3/)

### getPrecision() {#getprecision}

```java
public final IfcReal4X3 getPrecision()
```

**Returns:** [IfcReal4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcreal4x3/)

### getTrueNorth() {#gettruenorth}

```java
public final IfcDirection4X3 getTrueNorth()
```

**Returns:** [IfcDirection4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdirection4x3/)

### getWorldCoordinateSystem() {#getworldcoordinatesystem}

```java
public final IfcAxis2Placement4X3 getWorldCoordinateSystem()
```

**Returns:** [IfcAxis2Placement4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcaxis2placement4x3/)

### hasCoordinateOperation() {#hascoordinateoperation}

```java
public final IfcCollection<IfcCoordinateOperation4X3> hasCoordinateOperation()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCoordinateOperation4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccoordinateoperation4x3/)>

### hasSubContexts() {#hassubcontexts}

```java
public final IfcCollection<IfcGeometricRepresentationSubContext4X3> hasSubContexts()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcGeometricRepresentationSubContext4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcgeometricrepresentationsubcontext4x3/)>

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

### setCoordinateSpaceDimension(IfcDimensionCount4X3) {#setcoordinatespacedimension}

```java
public final void setCoordinateSpaceDimension(IfcDimensionCount4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDimensionCount4X3 |  |

### setPrecision(IfcReal4X3) {#setprecision}

```java
public final void setPrecision(IfcReal4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcReal4X3 |  |

### setTrueNorth(IfcDirection4X3) {#settruenorth}

```java
public final void setTrueNorth(IfcDirection4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDirection4X3 |  |

### setWorldCoordinateSystem(IfcAxis2Placement4X3) {#setworldcoordinatesystem}

```java
public final void setWorldCoordinateSystem(IfcAxis2Placement4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAxis2Placement4X3 |  |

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

* class [IfcRepresentationContext4X3](../ifcrepresentationcontext4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

