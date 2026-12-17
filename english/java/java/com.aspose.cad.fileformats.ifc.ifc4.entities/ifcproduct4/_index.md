---
title: "IfcProduct4 Class"
linktitle: "IfcProduct4"
articleTitle: "IfcProduct4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcProduct4 class."
type: docs
weight: 4550
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproduct4/"
keywords: "IfcProduct4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcProduct4 class



```java
public class IfcProduct4 extends IfcObject4 implements com.aspose.cad_internal.fileformats.ifc.IIfcProduct
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcProduct4](#constructor)() | Initializes a new instance of the IfcProduct4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDeclares](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#getdeclares)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getname)() |  |
| [getNests](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getnests)() |  |
| [getObjectPlacement](#getobjectplacement)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getownerhistory)() |  |
| [getReferencedBy](#getreferencedby)() |  |
| [getRepresentation](#getrepresentation)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hascontext)() |  |
| [hashCode](#hashcode)() |  |
| [isDeclaredBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#isdeclaredby)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#isdefinedby)() |  |
| [isNestedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isnestedby)() |  |
| [isTypedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#istypedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setdescription)(IfcText4) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setglobalid)(IfcGloballyUniqueId4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setname)(IfcLabel4) |  |
| [setObjectPlacement](#setobjectplacement)(IfcObjectPlacement4) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobject4/#setobjecttype)(IfcLabel4) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setownerhistory)(IfcOwnerHistory4) |  |
| [setRepresentation](#setrepresentation)(IfcProductRepresentation4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcProduct4() {#constructor}

Initializes a new instance of the IfcProduct4 class.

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
public final IfcObjectPlacement4 getObjectPlacement()
```

**Returns:** [IfcObjectPlacement4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectplacement4/)

### getReferencedBy() {#getreferencedby}

```java
public final IfcCollection<IfcRelAssignsToProduct4> getReferencedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssignsToProduct4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassignstoproduct4/)>

### getRepresentation() {#getrepresentation}

```java
public final IfcProductRepresentation4 getRepresentation()
```

**Returns:** [IfcProductRepresentation4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproductrepresentation4/)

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

### setObjectPlacement(IfcObjectPlacement4) {#setobjectplacement}

```java
public final void setObjectPlacement(IfcObjectPlacement4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcObjectPlacement4 |  |

### setRepresentation(IfcProductRepresentation4) {#setrepresentation}

```java
public final void setRepresentation(IfcProductRepresentation4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcProductRepresentation4 |  |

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

* class [IfcObject4](../ifcobject4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

