---
title: "IfcStructuralResultGroup2X3 Class"
linktitle: "IfcStructuralResultGroup2X3"
articleTitle: "IfcStructuralResultGroup2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcStructuralResultGroup2X3 class. IfcStructuralResultGroup"
type: docs
weight: 5640
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcstructuralresultgroup2x3/"
keywords: "IfcStructuralResultGroup2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcStructuralResultGroup2X3 class

IfcStructuralResultGroup

```java
public class IfcStructuralResultGroup2X3 extends IfcGroup2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcStructuralResultGroup2X3](#constructor)() | Initializes a new instance of the IfcStructuralResultGroup2X3 class. |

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
| [getResultForLoadGroup](#getresultforloadgroup)() |  |
| [getResultGroupFor](#getresultgroupfor)() |  |
| [getTheoryType](#gettheorytype)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [isGroupedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcgroup2x3/#isgroupedby)() |  |
| [isLinear](#islinear)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setLinear](#setlinear)(boolean) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setResultForLoadGroup](#setresultforloadgroup)(IfcStructuralLoadGroup2X3) |  |
| [setTheoryType](#settheorytype)(IfcAnalysisTheoryTypeEnum2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcStructuralResultGroup2X3() {#constructor}

Initializes a new instance of the IfcStructuralResultGroup2X3 class.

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

### getResultForLoadGroup() {#getresultforloadgroup}

```java
public final IfcStructuralLoadGroup2X3 getResultForLoadGroup()
```

**Returns:** [IfcStructuralLoadGroup2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcstructuralloadgroup2x3/)

### getResultGroupFor() {#getresultgroupfor}

```java
public final IfcCollection<IfcStructuralAnalysisModel2X3> getResultGroupFor()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcStructuralAnalysisModel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcstructuralanalysismodel2x3/)>

### getTheoryType() {#gettheorytype}

```java
public final IfcAnalysisTheoryTypeEnum2X3 getTheoryType()
```

**Returns:** [IfcAnalysisTheoryTypeEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcanalysistheorytypeenum2x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isLinear() {#islinear}

```java
public final boolean isLinear()
```

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setLinear(boolean) {#setlinear}

```java
public final void setLinear(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setResultForLoadGroup(IfcStructuralLoadGroup2X3) {#setresultforloadgroup}

```java
public final void setResultForLoadGroup(IfcStructuralLoadGroup2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcStructuralLoadGroup2X3 |  |

### setTheoryType(IfcAnalysisTheoryTypeEnum2X3) {#settheorytype}

```java
public final void setTheoryType(IfcAnalysisTheoryTypeEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAnalysisTheoryTypeEnum2X3 |  |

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

* class [IfcGroup2X3](../ifcgroup2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

