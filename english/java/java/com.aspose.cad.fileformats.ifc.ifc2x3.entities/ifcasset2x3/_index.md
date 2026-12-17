---
title: "IfcAsset2X3 Class"
linktitle: "IfcAsset2X3"
articleTitle: "IfcAsset2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcAsset2X3 class. IfcAsset"
type: docs
weight: 320
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcasset2x3/"
keywords: "IfcAsset2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcAsset2X3 class

IfcAsset

```java
public class IfcAsset2X3 extends IfcGroup2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcAsset2X3](#constructor)() | Initializes a new instance of the IfcAsset2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAssetID](#getassetid)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurrentValue](#getcurrentvalue)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDepreciatedValue](#getdepreciatedvalue)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIncorporationDate](#getincorporationdate)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOriginalValue](#getoriginalvalue)() |  |
| [getOwner](#getowner)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getResponsiblePerson](#getresponsibleperson)() |  |
| [getTotalReplacementCost](#gettotalreplacementcost)() |  |
| [getUser](#getuser)() |  |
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
| [setAssetID](#setassetid)(IfcIdentifier2X3) |  |
| [setCurrentValue](#setcurrentvalue)(IfcCostValue2X3) |  |
| [setDepreciatedValue](#setdepreciatedvalue)(IfcCostValue2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setIncorporationDate](#setincorporationdate)(IfcCalendarDate2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOriginalValue](#setoriginalvalue)(IfcCostValue2X3) |  |
| [setOwner](#setowner)(IfcActorSelect2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setResponsiblePerson](#setresponsibleperson)(IfcPerson2X3) |  |
| [setTotalReplacementCost](#settotalreplacementcost)(IfcCostValue2X3) |  |
| [setUser](#setuser)(IfcActorSelect2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcAsset2X3() {#constructor}

Initializes a new instance of the IfcAsset2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAssetID() {#getassetid}

```java
public final IfcIdentifier2X3 getAssetID()
```

**Returns:** [IfcIdentifier2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcidentifier2x3/)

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

### getDepreciatedValue() {#getdepreciatedvalue}

```java
public final IfcCostValue2X3 getDepreciatedValue()
```

**Returns:** [IfcCostValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccostvalue2x3/)

### getIncorporationDate() {#getincorporationdate}

```java
public final IfcCalendarDate2X3 getIncorporationDate()
```

**Returns:** [IfcCalendarDate2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccalendardate2x3/)

### getOriginalValue() {#getoriginalvalue}

```java
public final IfcCostValue2X3 getOriginalValue()
```

**Returns:** [IfcCostValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccostvalue2x3/)

### getOwner() {#getowner}

```java
public final IfcActorSelect2X3 getOwner()
```

**Returns:** [IfcActorSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcactorselect2x3/)

### getResponsiblePerson() {#getresponsibleperson}

```java
public final IfcPerson2X3 getResponsiblePerson()
```

**Returns:** [IfcPerson2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcperson2x3/)

### getTotalReplacementCost() {#gettotalreplacementcost}

```java
public final IfcCostValue2X3 getTotalReplacementCost()
```

**Returns:** [IfcCostValue2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccostvalue2x3/)

### getUser() {#getuser}

```java
public final IfcActorSelect2X3 getUser()
```

**Returns:** [IfcActorSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcactorselect2x3/)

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

### setAssetID(IfcIdentifier2X3) {#setassetid}

```java
public final void setAssetID(IfcIdentifier2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier2X3 |  |

### setCurrentValue(IfcCostValue2X3) {#setcurrentvalue}

```java
public final void setCurrentValue(IfcCostValue2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCostValue2X3 |  |

### setDepreciatedValue(IfcCostValue2X3) {#setdepreciatedvalue}

```java
public final void setDepreciatedValue(IfcCostValue2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCostValue2X3 |  |

### setIncorporationDate(IfcCalendarDate2X3) {#setincorporationdate}

```java
public final void setIncorporationDate(IfcCalendarDate2X3 value)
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

### setOwner(IfcActorSelect2X3) {#setowner}

```java
public final void setOwner(IfcActorSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect2X3 |  |

### setResponsiblePerson(IfcPerson2X3) {#setresponsibleperson}

```java
public final void setResponsiblePerson(IfcPerson2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPerson2X3 |  |

### setTotalReplacementCost(IfcCostValue2X3) {#settotalreplacementcost}

```java
public final void setTotalReplacementCost(IfcCostValue2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCostValue2X3 |  |

### setUser(IfcActorSelect2X3) {#setuser}

```java
public final void setUser(IfcActorSelect2X3 value)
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

* class [IfcGroup2X3](../ifcgroup2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

