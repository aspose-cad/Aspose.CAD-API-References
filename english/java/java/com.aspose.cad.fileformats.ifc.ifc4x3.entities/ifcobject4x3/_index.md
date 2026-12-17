---
title: "IfcObject4X3 Class"
linktitle: "IfcObject4X3"
articleTitle: "IfcObject4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcObject4X3 class."
type: docs
weight: 4500
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobject4x3/"
keywords: "IfcObject4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcObject4X3 class



```java
public class IfcObject4X3 extends IfcObjectDefinition4X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcObject
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcObject4X3](#constructor)() | Initializes a new instance of the IfcObject4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDeclares](#getdeclares)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getname)() |  |
| [getNests](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#getnests)() |  |
| [getObjectType](#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getownerhistory)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hascontext)() |  |
| [hashCode](#hashcode)() |  |
| [isDeclaredBy](#isdeclaredby)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#isdecomposedby)() |  |
| [isDefinedBy](#isdefinedby)() |  |
| [isNestedBy](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#isnestedby)() |  |
| [isTypedBy](#istypedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setdescription)(IfcText4X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setglobalid)(IfcGloballyUniqueId4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setname)(IfcLabel4X3) |  |
| [setObjectType](#setobjecttype)(IfcLabel4X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setownerhistory)(IfcOwnerHistory4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcObject4X3() {#constructor}

Initializes a new instance of the IfcObject4X3 class.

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

### getDeclares() {#getdeclares}

```java
public final IfcCollection<IfcRelDefinesByObject4X3> getDeclares()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByObject4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbyobject4x3/)>

### getObjectType() {#getobjecttype}

```java
public final IfcLabel4X3 getObjectType()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDeclaredBy() {#isdeclaredby}

```java
public final IfcCollection<IfcRelDefinesByObject4X3> isDeclaredBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByObject4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbyobject4x3/)>

### isDefinedBy() {#isdefinedby}

```java
public final IfcCollection<IfcRelDefinesByProperties4X3> isDefinedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByProperties4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbyproperties4x3/)>

### isTypedBy() {#istypedby}

```java
public final IfcCollection<IfcRelDefinesByType4X3> isTypedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByType4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbytype4x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setObjectType(IfcLabel4X3) {#setobjecttype}

```java
public final void setObjectType(IfcLabel4X3 value)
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

* class [IfcObjectDefinition4X3](../ifcobjectdefinition4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

