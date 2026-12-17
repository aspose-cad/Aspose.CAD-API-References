---
title: "IfcSpatialStructureElement2X3 Class"
linktitle: "IfcSpatialStructureElement2X3"
articleTitle: "IfcSpatialStructureElement2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcSpatialStructureElement2X3 class. IfcSpatialStructureElement"
type: docs
weight: 5280
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcspatialstructureelement2x3/"
keywords: "IfcSpatialStructureElement2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcSpatialStructureElement2X3 class

IfcSpatialStructureElement

```java
public abstract class IfcSpatialStructureElement2X3 extends IfcProduct2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcSpatialStructureElement2X3](#constructor)() | Initializes a new instance of the IfcSpatialStructureElement2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [containsElements](#containselements)() |  |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCompositionType](#getcompositiontype)() |  |
| [getDecomposes](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#getdecomposes)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLongName](#getlongname)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getObjectPlacement](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/#getobjectplacement)() |  |
| [getObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#getobjecttype)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getReferencedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/#getreferencedby)() |  |
| [getReferencesElements](#getreferenceselements)() |  |
| [getRepresentation](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/#getrepresentation)() |  |
| [getServicedBySystems](#getservicedbysystems)() |  |
| [hasAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassignments)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [isDecomposedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobjectdefinition2x3/#isdecomposedby)() |  |
| [isDefinedBy](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#isdefinedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCompositionType](#setcompositiontype)(IfcElementCompositionEnum2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setLongName](#setlongname)(IfcLabel2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setObjectPlacement](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/#setobjectplacement)(IfcObjectPlacement2X3) |  |
| [setObjectType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcobject2x3/#setobjecttype)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setRepresentation](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcproduct2x3/#setrepresentation)(IfcProductRepresentation2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcSpatialStructureElement2X3() {#constructor}

Initializes a new instance of the IfcSpatialStructureElement2X3 class.

### containsElements() {#containselements}

```java
public final IfcCollection<IfcRelContainedInSpatialStructure2X3> containsElements()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelContainedInSpatialStructure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelcontainedinspatialstructure2x3/)>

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

### getCompositionType() {#getcompositiontype}

```java
public final IfcElementCompositionEnum2X3 getCompositionType()
```

**Returns:** [IfcElementCompositionEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcelementcompositionenum2x3/)

### getLongName() {#getlongname}

```java
public final IfcLabel2X3 getLongName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getReferencesElements() {#getreferenceselements}

```java
public final IfcCollection<IfcRelReferencedInSpatialStructure2X3> getReferencesElements()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelReferencedInSpatialStructure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelreferencedinspatialstructure2x3/)>

### getServicedBySystems() {#getservicedbysystems}

```java
public final IfcCollection<IfcRelServicesBuildings2X3> getServicedBySystems()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelServicesBuildings2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrelservicesbuildings2x3/)>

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

### setCompositionType(IfcElementCompositionEnum2X3) {#setcompositiontype}

```java
public final void setCompositionType(IfcElementCompositionEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcElementCompositionEnum2X3 |  |

### setLongName(IfcLabel2X3) {#setlongname}

```java
public final void setLongName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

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

* class [IfcProduct2X3](../ifcproduct2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

