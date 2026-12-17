---
title: "IfcTypeObject4X3 Class"
linktitle: "IfcTypeObject4X3"
articleTitle: "IfcTypeObject4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcTypeObject4X3 class. IfcTypeObject"
type: docs
weight: 8360
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifctypeobject4x3/"
keywords: "IfcTypeObject4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTypeObject4X3 class

IfcTypeObject

```java
public class IfcTypeObject4X3 extends IfcObjectDefinition4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTypeObject4X3](#constructor)() | Initializes a new instance of the IfcTypeObject4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableOccurrence](#getapplicableoccurrence)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getname)() |  |
| [getNests](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#getnests)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getownerhistory)() |  |
| [getTypes](#gettypes)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#hascontext)() |  |
| [hasPropertySets](#haspropertysets)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#isdecomposedby)() |  |
| [isNestedBy](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/#isnestedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableOccurrence](#setapplicableoccurrence)(IfcIdentifier4X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setdescription)(IfcText4X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setglobalid)(IfcGloballyUniqueId4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setname)(IfcLabel4X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setownerhistory)(IfcOwnerHistory4X3) |  |
| [setPropertySets](#setpropertysets)(IfcCollection&lt;IfcPropertySetDefinition4X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTypeObject4X3() {#constructor}

Initializes a new instance of the IfcTypeObject4X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicableOccurrence() {#getapplicableoccurrence}

```java
public final IfcIdentifier4X3 getApplicableOccurrence()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getTypes() {#gettypes}

```java
public final IfcCollection<IfcRelDefinesByType4X3> getTypes()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByType4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbytype4x3/)>

### hasPropertySets() {#haspropertysets}

```java
public final IfcCollection<IfcPropertySetDefinition4X3> hasPropertySets()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertySetDefinition4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertysetdefinition4x3/)>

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

### setApplicableOccurrence(IfcIdentifier4X3) {#setapplicableoccurrence}

```java
public final void setApplicableOccurrence(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setPropertySets(IfcCollection&lt;IfcPropertySetDefinition4X3&gt;) {#setpropertysets}

```java
public final void setPropertySets(IfcCollection<IfcPropertySetDefinition4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPropertySetDefinition4X3> |  |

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

