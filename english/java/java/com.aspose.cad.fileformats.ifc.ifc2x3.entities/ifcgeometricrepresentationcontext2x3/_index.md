---
title: "IfcGeometricRepresentationContext2X3 Class"
linktitle: "IfcGeometricRepresentationContext2X3"
articleTitle: "IfcGeometricRepresentationContext2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcGeometricRepresentationContext2X3 class. IfcGeometricRepresentationContext"
type: docs
weight: 2680
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcgeometricrepresentationcontext2x3/"
keywords: "IfcGeometricRepresentationContext2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcGeometricRepresentationContext2X3 class

IfcGeometricRepresentationContext

```java
public class IfcGeometricRepresentationContext2X3 extends IfcRepresentationContext2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcGeometricRepresentationContext2X3](#constructor)() | Initializes a new instance of the IfcGeometricRepresentationContext2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationcontext2x3/#getcontextidentifier)() |  |
| [getContextType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationcontext2x3/#getcontexttype)() |  |
| [getCoordinateSpaceDimension](#getcoordinatespacedimension)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getPrecision](#getprecision)() |  |
| [getRepresentationsInContext](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationcontext2x3/#getrepresentationsincontext)() |  |
| [getTrueNorth](#gettruenorth)() |  |
| [getWorldCoordinateSystem](#getworldcoordinatesystem)() |  |
| [hasSubContexts](#hassubcontexts)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setContextIdentifier](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationcontext2x3/#setcontextidentifier)(IfcLabel2X3) |  |
| [setContextType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationcontext2x3/#setcontexttype)(IfcLabel2X3) |  |
| [setCoordinateSpaceDimension](#setcoordinatespacedimension)(IfcDimensionCount2X3) |  |
| [setPrecision](#setprecision)(double) |  |
| [setTrueNorth](#settruenorth)(IfcDirection2X3) |  |
| [setWorldCoordinateSystem](#setworldcoordinatesystem)(IfcAxis2Placement2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcGeometricRepresentationContext2X3() {#constructor}

Initializes a new instance of the IfcGeometricRepresentationContext2X3 class.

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
public final IfcDimensionCount2X3 getCoordinateSpaceDimension()
```

**Returns:** [IfcDimensionCount2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdimensioncount2x3/)

### getPrecision() {#getprecision}

```java
public final double getPrecision()
```

**Returns:** double

### getTrueNorth() {#gettruenorth}

```java
public final IfcDirection2X3 getTrueNorth()
```

**Returns:** [IfcDirection2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcdirection2x3/)

### getWorldCoordinateSystem() {#getworldcoordinatesystem}

```java
public final IfcAxis2Placement2X3 getWorldCoordinateSystem()
```

**Returns:** [IfcAxis2Placement2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcaxis2placement2x3/)

### hasSubContexts() {#hassubcontexts}

```java
public final IfcCollection<IfcGeometricRepresentationSubContext2X3> hasSubContexts()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcGeometricRepresentationSubContext2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcgeometricrepresentationsubcontext2x3/)>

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

### setCoordinateSpaceDimension(IfcDimensionCount2X3) {#setcoordinatespacedimension}

```java
public final void setCoordinateSpaceDimension(IfcDimensionCount2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDimensionCount2X3 |  |

### setPrecision(double) {#setprecision}

```java
public final void setPrecision(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTrueNorth(IfcDirection2X3) {#settruenorth}

```java
public final void setTrueNorth(IfcDirection2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDirection2X3 |  |

### setWorldCoordinateSystem(IfcAxis2Placement2X3) {#setworldcoordinatesystem}

```java
public final void setWorldCoordinateSystem(IfcAxis2Placement2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAxis2Placement2X3 |  |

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

* class [IfcRepresentationContext2X3](../ifcrepresentationcontext2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

