---
title: "IfcGeometricRepresentationContext4 Class"
linktitle: "IfcGeometricRepresentationContext4"
articleTitle: "IfcGeometricRepresentationContext4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcGeometricRepresentationContext4 class. IfcGeometricRepresentationContext"
type: docs
weight: 3040
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcgeometricrepresentationcontext4/"
keywords: "IfcGeometricRepresentationContext4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcGeometricRepresentationContext4 class

IfcGeometricRepresentationContext

```java
public class IfcGeometricRepresentationContext4 extends IfcRepresentationContext4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcGeometricRepresentationContext4](#constructor)() | Initializes a new instance of the IfcGeometricRepresentationContext4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/#getcontextidentifier)() |  |
| [getContextType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/#getcontexttype)() |  |
| [getCoordinateSpaceDimension](#getcoordinatespacedimension)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getPrecision](#getprecision)() |  |
| [getRepresentationsInContext](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/#getrepresentationsincontext)() |  |
| [getTrueNorth](#gettruenorth)() |  |
| [getWorldCoordinateSystem](#getworldcoordinatesystem)() |  |
| [hasCoordinateOperation](#hascoordinateoperation)() |  |
| [hasSubContexts](#hassubcontexts)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/#setcontextidentifier)(IfcLabel4) |  |
| [setContextType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/#setcontexttype)(IfcLabel4) |  |
| [setCoordinateSpaceDimension](#setcoordinatespacedimension)(IfcDimensionCount4) |  |
| [setPrecision](#setprecision)(IfcReal4) |  |
| [setTrueNorth](#settruenorth)(IfcDirection4) |  |
| [setWorldCoordinateSystem](#setworldcoordinatesystem)(IfcAxis2Placement4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcGeometricRepresentationContext4() {#constructor}

Initializes a new instance of the IfcGeometricRepresentationContext4 class.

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
public final IfcDimensionCount4 getCoordinateSpaceDimension()
```

**Returns:** [IfcDimensionCount4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdimensioncount4/)

### getPrecision() {#getprecision}

```java
public final IfcReal4 getPrecision()
```

**Returns:** [IfcReal4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcreal4/)

### getTrueNorth() {#gettruenorth}

```java
public final IfcDirection4 getTrueNorth()
```

**Returns:** [IfcDirection4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdirection4/)

### getWorldCoordinateSystem() {#getworldcoordinatesystem}

```java
public final IfcAxis2Placement4 getWorldCoordinateSystem()
```

**Returns:** [IfcAxis2Placement4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcaxis2placement4/)

### hasCoordinateOperation() {#hascoordinateoperation}

```java
public final IfcCollection<IfcCoordinateOperation4> hasCoordinateOperation()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCoordinateOperation4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccoordinateoperation4/)>

### hasSubContexts() {#hassubcontexts}

```java
public final IfcCollection<IfcGeometricRepresentationSubContext4> hasSubContexts()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcGeometricRepresentationSubContext4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcgeometricrepresentationsubcontext4/)>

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

### setCoordinateSpaceDimension(IfcDimensionCount4) {#setcoordinatespacedimension}

```java
public final void setCoordinateSpaceDimension(IfcDimensionCount4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDimensionCount4 |  |

### setPrecision(IfcReal4) {#setprecision}

```java
public final void setPrecision(IfcReal4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcReal4 |  |

### setTrueNorth(IfcDirection4) {#settruenorth}

```java
public final void setTrueNorth(IfcDirection4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDirection4 |  |

### setWorldCoordinateSystem(IfcAxis2Placement4) {#setworldcoordinatesystem}

```java
public final void setWorldCoordinateSystem(IfcAxis2Placement4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAxis2Placement4 |  |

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

* class [IfcRepresentationContext4](../ifcrepresentationcontext4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

