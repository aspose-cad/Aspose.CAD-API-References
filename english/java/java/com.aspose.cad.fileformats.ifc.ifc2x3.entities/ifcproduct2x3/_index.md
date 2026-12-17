---
title: "IfcProduct2X3 Class"
linktitle: "IfcProduct2X3"
articleTitle: "IfcProduct2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcProduct2X3 class."
type: docs
weight: 3870
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/"
keywords: "IfcProduct2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcProduct2X3 class



```java
public class IfcProduct2X3 extends IfcObject2X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcProduct
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcProduct2X3](#constructor)() | Initializes a new instance of the IfcProduct2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectPlacement](#getobjectplacement)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getReferencedBy](#getreferencedby)() |  |
| [getRepresentation](#getrepresentation)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectPlacement](#setobjectplacement)(IfcObjectPlacement2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setRepresentation](#setrepresentation)(IfcProductRepresentation2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcProduct2X3() {#constructor}

Initializes a new instance of the IfcProduct2X3 class.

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

### getObjectPlacement() {#getobjectplacement}

```java
public final IfcObjectPlacement2X3 getObjectPlacement()
```

**Returns:** [IfcObjectPlacement2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectplacement2x3/)

### getReferencedBy() {#getreferencedby}

```java
public final IfcCollection<IfcRelAssignsToProduct2X3> getReferencedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssignsToProduct2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelassignstoproduct2x3/)>

### getRepresentation() {#getrepresentation}

```java
public final IfcProductRepresentation2X3 getRepresentation()
```

**Returns:** [IfcProductRepresentation2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproductrepresentation2x3/)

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

### setObjectPlacement(IfcObjectPlacement2X3) {#setobjectplacement}

```java
public final void setObjectPlacement(IfcObjectPlacement2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcObjectPlacement2X3 |  |

### setRepresentation(IfcProductRepresentation2X3) {#setrepresentation}

```java
public final void setRepresentation(IfcProductRepresentation2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcProductRepresentation2X3 |  |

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

* class [IfcObject2X3](../ifcobject2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

