---
title: "IfcObjectDefinition4X3 Class"
linktitle: "IfcObjectDefinition4X3"
articleTitle: "IfcObjectDefinition4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcObjectDefinition4X3 class."
type: docs
weight: 4510
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcobjectdefinition4x3/"
keywords: "IfcObjectDefinition4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcObjectDefinition4X3 class



```java
public class IfcObjectDefinition4X3 extends IfcRoot4X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcObjectDefinition
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcObjectDefinition4X3](#constructor)() | Initializes a new instance of the IfcObjectDefinition4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDecomposes](#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getname)() |  |
| [getNests](#getnests)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getownerhistory)() |  |
| [hasAssignments](#hasassignments)() |  |
| [hasAssociations](#hasassociations)() |  |
| [hasContext](#hascontext)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](#isdecomposedby)() |  |
| [isNestedBy](#isnestedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setdescription)(IfcText4X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setglobalid)(IfcGloballyUniqueId4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setname)(IfcLabel4X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setownerhistory)(IfcOwnerHistory4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcObjectDefinition4X3() {#constructor}

Initializes a new instance of the IfcObjectDefinition4X3 class.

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

### getDecomposes() {#getdecomposes}

```java
public final IfcCollection<IfcRelAggregates4X3> getDecomposes()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAggregates4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelaggregates4x3/)>

### getNests() {#getnests}

```java
public final IfcCollection<IfcRelNests4X3> getNests()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelNests4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelnests4x3/)>

### hasAssignments() {#hasassignments}

```java
public final IfcCollection<IfcRelAssigns4X3> hasAssignments()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssigns4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassigns4x3/)>

### hasAssociations() {#hasassociations}

```java
public final IfcCollection<IfcRelAssociates4X3> hasAssociations()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociates4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassociates4x3/)>

### hasContext() {#hascontext}

```java
public final IfcCollection<IfcRelDeclares4X3> hasContext()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDeclares4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldeclares4x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDecomposedBy() {#isdecomposedby}

```java
public final IfcCollection<IfcRelAggregates4X3> isDecomposedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAggregates4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelaggregates4x3/)>

### isNestedBy() {#isnestedby}

```java
public final IfcCollection<IfcRelNests4X3> isNestedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelNests4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelnests4x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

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

* class [IfcRoot4X3](../ifcroot4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

