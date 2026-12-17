---
title: "IfcConstructionResource2X3 Class"
linktitle: "IfcConstructionResource2X3"
articleTitle: "IfcConstructionResource2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcConstructionResource2X3 class. IfcConstructionResource"
type: docs
weight: 1150
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstructionresource2x3/"
keywords: "IfcConstructionResource2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcConstructionResource2X3 class

IfcConstructionResource

```java
public abstract class IfcConstructionResource2X3 extends IfcResource2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcConstructionResource2X3](#constructor)() | Initializes a new instance of the IfcConstructionResource2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBaseQuantity](#getbasequantity)() |  |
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
| [getResourceConsumption](#getresourceconsumption)() |  |
| [getResourceGroup](#getresourcegroup)() |  |
| [getResourceIdentifier](#getresourceidentifier)() |  |
| [getResourceOf](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcresource2x3/#getresourceof)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setBaseQuantity](#setbasequantity)(IfcMeasureWithUnit2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setResourceConsumption](#setresourceconsumption)(IfcResourceConsumptionEnum2X3) |  |
| [setResourceGroup](#setresourcegroup)(IfcLabel2X3) |  |
| [setResourceIdentifier](#setresourceidentifier)(IfcIdentifier2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcConstructionResource2X3() {#constructor}

Initializes a new instance of the IfcConstructionResource2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBaseQuantity() {#getbasequantity}

```java
public final IfcMeasureWithUnit2X3 getBaseQuantity()
```

**Returns:** [IfcMeasureWithUnit2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcmeasurewithunit2x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getResourceConsumption() {#getresourceconsumption}

```java
public final IfcResourceConsumptionEnum2X3 getResourceConsumption()
```

**Returns:** [IfcResourceConsumptionEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcresourceconsumptionenum2x3/)

### getResourceGroup() {#getresourcegroup}

```java
public final IfcLabel2X3 getResourceGroup()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getResourceIdentifier() {#getresourceidentifier}

```java
public final IfcIdentifier2X3 getResourceIdentifier()
```

**Returns:** [IfcIdentifier2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcidentifier2x3/)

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

### setBaseQuantity(IfcMeasureWithUnit2X3) {#setbasequantity}

```java
public final void setBaseQuantity(IfcMeasureWithUnit2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcMeasureWithUnit2X3 |  |

### setResourceConsumption(IfcResourceConsumptionEnum2X3) {#setresourceconsumption}

```java
public final void setResourceConsumption(IfcResourceConsumptionEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcResourceConsumptionEnum2X3 |  |

### setResourceGroup(IfcLabel2X3) {#setresourcegroup}

```java
public final void setResourceGroup(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setResourceIdentifier(IfcIdentifier2X3) {#setresourceidentifier}

```java
public final void setResourceIdentifier(IfcIdentifier2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier2X3 |  |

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

* class [IfcResource2X3](../ifcresource2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

