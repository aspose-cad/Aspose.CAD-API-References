---
title: "IfcObjectDefinition4 Class"
linktitle: "IfcObjectDefinition4"
articleTitle: "IfcObjectDefinition4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcObjectDefinition4 class."
type: docs
weight: 3910
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/"
keywords: "IfcObjectDefinition4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcObjectDefinition4 class



```java
public class IfcObjectDefinition4 extends IfcRoot4 implements com.aspose.cad_internal.fileformats.ifc.IIfcObjectDefinition
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcObjectDefinition4](#constructor)() | Initializes a new instance of the IfcObjectDefinition4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDecomposes](#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getname)() |  |
| [getNests](#getnests)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getownerhistory)() |  |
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
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setdescription)(IfcText4) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setglobalid)(IfcGloballyUniqueId4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setname)(IfcLabel4) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setownerhistory)(IfcOwnerHistory4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcObjectDefinition4() {#constructor}

Initializes a new instance of the IfcObjectDefinition4 class.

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
public final IfcCollection<IfcRelAggregates4> getDecomposes()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAggregates4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelaggregates4/)>

### getNests() {#getnests}

```java
public final IfcCollection<IfcRelNests4> getNests()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelNests4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelnests4/)>

### hasAssignments() {#hasassignments}

```java
public final IfcCollection<IfcRelAssigns4> hasAssignments()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssigns4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassigns4/)>

### hasAssociations() {#hasassociations}

```java
public final IfcCollection<IfcRelAssociates4> hasAssociations()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociates4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociates4/)>

### hasContext() {#hascontext}

```java
public final IfcCollection<IfcRelDeclares4> hasContext()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDeclares4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcreldeclares4/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDecomposedBy() {#isdecomposedby}

```java
public final IfcCollection<IfcRelAggregates4> isDecomposedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAggregates4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelaggregates4/)>

### isNestedBy() {#isnestedby}

```java
public final IfcCollection<IfcRelNests4> isNestedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelNests4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelnests4/)>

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

* class [IfcRoot4](../ifcroot4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

