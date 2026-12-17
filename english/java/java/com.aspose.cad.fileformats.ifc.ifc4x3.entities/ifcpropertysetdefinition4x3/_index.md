---
title: "IfcPropertySetDefinition4X3 Class"
linktitle: "IfcPropertySetDefinition4X3"
articleTitle: "IfcPropertySetDefinition4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcPropertySetDefinition4X3 class. IfcPropertySetDefinition"
type: docs
weight: 5400
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertysetdefinition4x3/"
keywords: "IfcPropertySetDefinition4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPropertySetDefinition4X3 class

IfcPropertySetDefinition

```java
public abstract class IfcPropertySetDefinition4X3 extends IfcPropertyDefinition4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPropertySetDefinition4X3](#constructor)() | Initializes a new instance of the IfcPropertySetDefinition4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDefinesOccurrence](#getdefinesoccurrence)() |  |
| [getDefinesType](#getdefinestype)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getname)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getownerhistory)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydefinition4x3/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydefinition4x3/#hascontext)() |  |
| [hashCode](#hashcode)() |  |
| [isDefinedBy](#isdefinedby)() |  |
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

### IfcPropertySetDefinition4X3() {#constructor}

Initializes a new instance of the IfcPropertySetDefinition4X3 class.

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

### getDefinesOccurrence() {#getdefinesoccurrence}

```java
public final IfcCollection<IfcRelDefinesByProperties4X3> getDefinesOccurrence()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByProperties4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbyproperties4x3/)>

### getDefinesType() {#getdefinestype}

```java
public final IfcCollection<IfcTypeObject4X3> getDefinesType()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcTypeObject4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifctypeobject4x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDefinedBy() {#isdefinedby}

```java
public final IfcCollection<IfcRelDefinesByTemplate4X3> isDefinedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByTemplate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbytemplate4x3/)>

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

* class [IfcPropertyDefinition4X3](../ifcpropertydefinition4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

