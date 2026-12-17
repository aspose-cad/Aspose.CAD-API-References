---
title: "IfcContext4 Class"
linktitle: "IfcContext4"
articleTitle: "IfcContext4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcContext4 class. IfcContext"
type: docs
weight: 1370
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifccontext4/"
keywords: "IfcContext4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcContext4 class

IfcContext

```java
public abstract class IfcContext4 extends IfcObjectDefinition4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcContext4](#constructor)() | Initializes a new instance of the IfcContext4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDeclares](#getdeclares)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLongName](#getlongname)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getname)() |  |
| [getNests](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#getnests)() |  |
| [getObjectType](#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getownerhistory)() |  |
| [getPhase](#getphase)() |  |
| [getRepresentationContexts](#getrepresentationcontexts)() |  |
| [getUnitsInContext](#getunitsincontext)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#hascontext)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isdecomposedby)() |  |
| [isDefinedBy](#isdefinedby)() |  |
| [isNestedBy](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcobjectdefinition4/#isnestedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setdescription)(IfcText4) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setglobalid)(IfcGloballyUniqueId4) |  |
| [setLongName](#setlongname)(IfcLabel4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setname)(IfcLabel4) |  |
| [setObjectType](#setobjecttype)(IfcLabel4) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setownerhistory)(IfcOwnerHistory4) |  |
| [setPhase](#setphase)(IfcLabel4) |  |
| [setRepresentationContexts](#setrepresentationcontexts)(IfcCollection&lt;IfcRepresentationContext4&gt;) |  |
| [setUnitsInContext](#setunitsincontext)(IfcUnitAssignment4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcContext4() {#constructor}

Initializes a new instance of the IfcContext4 class.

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
public final IfcCollection<IfcRelDeclares4> getDeclares()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDeclares4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcreldeclares4/)>

### getLongName() {#getlongname}

```java
public final IfcLabel4 getLongName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getObjectType() {#getobjecttype}

```java
public final IfcLabel4 getObjectType()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getPhase() {#getphase}

```java
public final IfcLabel4 getPhase()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getRepresentationContexts() {#getrepresentationcontexts}

```java
public final IfcCollection<IfcRepresentationContext4> getRepresentationContexts()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRepresentationContext4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationcontext4/)>

### getUnitsInContext() {#getunitsincontext}

```java
public final IfcUnitAssignment4 getUnitsInContext()
```

**Returns:** [IfcUnitAssignment4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcunitassignment4/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDefinedBy() {#isdefinedby}

```java
public final IfcCollection<IfcRelDefinesByProperties4> isDefinedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByProperties4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcreldefinesbyproperties4/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setLongName(IfcLabel4) {#setlongname}

```java
public final void setLongName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setObjectType(IfcLabel4) {#setobjecttype}

```java
public final void setObjectType(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setPhase(IfcLabel4) {#setphase}

```java
public final void setPhase(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setRepresentationContexts(IfcCollection&lt;IfcRepresentationContext4&gt;) {#setrepresentationcontexts}

```java
public final void setRepresentationContexts(IfcCollection<IfcRepresentationContext4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcRepresentationContext4> |  |

### setUnitsInContext(IfcUnitAssignment4) {#setunitsincontext}

```java
public final void setUnitsInContext(IfcUnitAssignment4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcUnitAssignment4 |  |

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

