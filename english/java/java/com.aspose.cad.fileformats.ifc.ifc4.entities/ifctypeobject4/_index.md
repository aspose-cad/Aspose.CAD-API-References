---
title: "IfcTypeObject4 Class"
linktitle: "IfcTypeObject4"
articleTitle: "IfcTypeObject4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcTypeObject4 class. IfcTypeObject"
type: docs
weight: 7380
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifctypeobject4/"
keywords: "IfcTypeObject4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTypeObject4 class

IfcTypeObject

```java
public class IfcTypeObject4 extends IfcObjectDefinition4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTypeObject4](#constructor)() | Initializes a new instance of the IfcTypeObject4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableOccurrence](#getapplicableoccurrence)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getname)() |  |
| [getNests](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getnests)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getownerhistory)() |  |
| [getTypes](#gettypes)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hascontext)() |  |
| [hasPropertySets](#haspropertysets)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isdecomposedby)() |  |
| [isNestedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isnestedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableOccurrence](#setapplicableoccurrence)(IfcIdentifier4) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setdescription)(IfcText4) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setglobalid)(IfcGloballyUniqueId4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setname)(IfcLabel4) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setownerhistory)(IfcOwnerHistory4) |  |
| [setPropertySets](#setpropertysets)(IfcCollection&lt;IfcPropertySetDefinition4&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTypeObject4() {#constructor}

Initializes a new instance of the IfcTypeObject4 class.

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
public final IfcIdentifier4 getApplicableOccurrence()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getTypes() {#gettypes}

```java
public final IfcCollection<IfcRelDefinesByType4> getTypes()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByType4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcreldefinesbytype4/)>

### hasPropertySets() {#haspropertysets}

```java
public final IfcCollection<IfcPropertySetDefinition4> hasPropertySets()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertySetDefinition4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertysetdefinition4/)>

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

### setApplicableOccurrence(IfcIdentifier4) {#setapplicableoccurrence}

```java
public final void setApplicableOccurrence(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setPropertySets(IfcCollection&lt;IfcPropertySetDefinition4&gt;) {#setpropertysets}

```java
public final void setPropertySets(IfcCollection<IfcPropertySetDefinition4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPropertySetDefinition4> |  |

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

* class [IfcObjectDefinition4](../ifcobjectdefinition4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

