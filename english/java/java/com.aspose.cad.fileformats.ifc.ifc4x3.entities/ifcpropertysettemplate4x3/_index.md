---
title: "IfcPropertySetTemplate4X3 Class"
linktitle: "IfcPropertySetTemplate4X3"
articleTitle: "IfcPropertySetTemplate4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcPropertySetTemplate4X3 class. IfcPropertySetTemplate"
type: docs
weight: 5410
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertysettemplate4x3/"
keywords: "IfcPropertySetTemplate4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPropertySetTemplate4X3 class

IfcPropertySetTemplate

```java
public class IfcPropertySetTemplate4X3 extends IfcPropertyTemplateDefinition4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPropertySetTemplate4X3](#constructor)() | Initializes a new instance of the IfcPropertySetTemplate4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableEntity](#getapplicableentity)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDefines](#getdefines)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getname)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#getownerhistory)() |  |
| [getTemplateType](#gettemplatetype)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydefinition4x3/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydefinition4x3/#hascontext)() |  |
| [hasPropertyTemplates](#haspropertytemplates)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableEntity](#setapplicableentity)(IfcIdentifier4X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setdescription)(IfcText4X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setglobalid)(IfcGloballyUniqueId4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setname)(IfcLabel4X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcroot4x3/#setownerhistory)(IfcOwnerHistory4X3) |  |
| [setPropertyTemplates](#setpropertytemplates)(IfcCollection&lt;IfcPropertyTemplate4X3&gt;) |  |
| [setTemplateType](#settemplatetype)(IfcPropertySetTemplateTypeEnum4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcPropertySetTemplate4X3() {#constructor}

Initializes a new instance of the IfcPropertySetTemplate4X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicableEntity() {#getapplicableentity}

```java
public final IfcIdentifier4X3 getApplicableEntity()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDefines() {#getdefines}

```java
public final IfcCollection<IfcRelDefinesByTemplate4X3> getDefines()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByTemplate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcreldefinesbytemplate4x3/)>

### getTemplateType() {#gettemplatetype}

```java
public final IfcPropertySetTemplateTypeEnum4X3 getTemplateType()
```

**Returns:** [IfcPropertySetTemplateTypeEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcpropertysettemplatetypeenum4x3/)

### hasPropertyTemplates() {#haspropertytemplates}

```java
public final IfcCollection<IfcPropertyTemplate4X3> hasPropertyTemplates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyTemplate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertytemplate4x3/)>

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

### setApplicableEntity(IfcIdentifier4X3) {#setapplicableentity}

```java
public final void setApplicableEntity(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setPropertyTemplates(IfcCollection&lt;IfcPropertyTemplate4X3&gt;) {#setpropertytemplates}

```java
public final void setPropertyTemplates(IfcCollection<IfcPropertyTemplate4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPropertyTemplate4X3> |  |

### setTemplateType(IfcPropertySetTemplateTypeEnum4X3) {#settemplatetype}

```java
public final void setTemplateType(IfcPropertySetTemplateTypeEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPropertySetTemplateTypeEnum4X3 |  |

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

* class [IfcPropertyTemplateDefinition4X3](../ifcpropertytemplatedefinition4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

