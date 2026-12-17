---
title: "IfcActor2X3 Class"
linktitle: "IfcActor2X3"
articleTitle: "IfcActor2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcActor2X3 class. IfcActor"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcactor2x3/"
keywords: "IfcActor2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcActor2X3 class

IfcActor

```java
public class IfcActor2X3 extends IfcObject2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcActor2X3](#constructor)() | Initializes a new instance of the IfcActor2X3 class. |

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
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getTheActor](#gettheactor)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isActingUpon](#isactingupon)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setTheActor](#settheactor)(IfcActorSelect2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcActor2X3() {#constructor}

Initializes a new instance of the IfcActor2X3 class.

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

### getTheActor() {#gettheactor}

```java
public final IfcActorSelect2X3 getTheActor()
```

**Returns:** [IfcActorSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcactorselect2x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isActingUpon() {#isactingupon}

```java
public final IfcCollection<IfcRelAssignsToActor2X3> isActingUpon()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssignsToActor2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelassignstoactor2x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setTheActor(IfcActorSelect2X3) {#settheactor}

```java
public final void setTheActor(IfcActorSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect2X3 |  |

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

