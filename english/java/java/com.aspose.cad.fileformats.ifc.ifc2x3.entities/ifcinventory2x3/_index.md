---
title: "IfcInventory2X3 Class"
linktitle: "IfcInventory2X3"
articleTitle: "IfcInventory2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcInventory2X3 class. IfcInventory"
type: docs
weight: 2820
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcinventory2x3/"
keywords: "IfcInventory2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcInventory2X3 class

IfcInventory

```java
public class IfcInventory2X3 extends IfcGroup2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcInventory2X3](#constructor)() | Initializes a new instance of the IfcInventory2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurrentValue](#getcurrentvalue)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getInventoryType](#getinventorytype)() |  |
| [getJurisdiction](#getjurisdiction)() |  |
| [getLastUpdateDate](#getlastupdatedate)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOriginalValue](#getoriginalvalue)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getResponsiblePersons](#getresponsiblepersons)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [isGroupedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcgroup2x3/#isgroupedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCurrentValue](#setcurrentvalue)(IfcCostValue2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setInventoryType](#setinventorytype)(IfcInventoryTypeEnum2X3) |  |
| [setJurisdiction](#setjurisdiction)(IfcActorSelect2X3) |  |
| [setLastUpdateDate](#setlastupdatedate)(IfcCalendarDate2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOriginalValue](#setoriginalvalue)(IfcCostValue2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setResponsiblePersons](#setresponsiblepersons)(IfcCollection&lt;IfcPerson2X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcInventory2X3() {#constructor}

Initializes a new instance of the IfcInventory2X3 class.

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

### getCurrentValue() {#getcurrentvalue}

```java
public final IfcCostValue2X3 getCurrentValue()
```

**Returns:** [IfcCostValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccostvalue2x3/)

### getInventoryType() {#getinventorytype}

```java
public final IfcInventoryTypeEnum2X3 getInventoryType()
```

**Returns:** [IfcInventoryTypeEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcinventorytypeenum2x3/)

### getJurisdiction() {#getjurisdiction}

```java
public final IfcActorSelect2X3 getJurisdiction()
```

**Returns:** [IfcActorSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcactorselect2x3/)

### getLastUpdateDate() {#getlastupdatedate}

```java
public final IfcCalendarDate2X3 getLastUpdateDate()
```

**Returns:** [IfcCalendarDate2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccalendardate2x3/)

### getOriginalValue() {#getoriginalvalue}

```java
public final IfcCostValue2X3 getOriginalValue()
```

**Returns:** [IfcCostValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccostvalue2x3/)

### getResponsiblePersons() {#getresponsiblepersons}

```java
public final IfcCollection<IfcPerson2X3> getResponsiblePersons()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPerson2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcperson2x3/)>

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

### setCurrentValue(IfcCostValue2X3) {#setcurrentvalue}

```java
public final void setCurrentValue(IfcCostValue2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCostValue2X3 |  |

### setInventoryType(IfcInventoryTypeEnum2X3) {#setinventorytype}

```java
public final void setInventoryType(IfcInventoryTypeEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInventoryTypeEnum2X3 |  |

### setJurisdiction(IfcActorSelect2X3) {#setjurisdiction}

```java
public final void setJurisdiction(IfcActorSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect2X3 |  |

### setLastUpdateDate(IfcCalendarDate2X3) {#setlastupdatedate}

```java
public final void setLastUpdateDate(IfcCalendarDate2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCalendarDate2X3 |  |

### setOriginalValue(IfcCostValue2X3) {#setoriginalvalue}

```java
public final void setOriginalValue(IfcCostValue2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCostValue2X3 |  |

### setResponsiblePersons(IfcCollection&lt;IfcPerson2X3&gt;) {#setresponsiblepersons}

```java
public final void setResponsiblePersons(IfcCollection<IfcPerson2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPerson2X3> |  |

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

