---
title: "IfcPropertySetTemplate4 Class"
linktitle: "IfcPropertySetTemplate4"
articleTitle: "IfcPropertySetTemplate4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcPropertySetTemplate4 class. IfcPropertySetTemplate"
type: docs
weight: 4760
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertysettemplate4/"
keywords: "IfcPropertySetTemplate4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPropertySetTemplate4 class

IfcPropertySetTemplate

```java
public class IfcPropertySetTemplate4 extends IfcPropertyTemplateDefinition4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPropertySetTemplate4](#constructor)() | Initializes a new instance of the IfcPropertySetTemplate4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableEntity](#getapplicableentity)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDefines](#getdefines)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getname)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#getownerhistory)() |  |
| [getTemplateType](#gettemplatetype)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertydefinition4/#hasassociations)() |  |
| [hasContext](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertydefinition4/#hascontext)() |  |
| [hasPropertyTemplates](#haspropertytemplates)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableEntity](#setapplicableentity)(IfcIdentifier4) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setdescription)(IfcText4) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setglobalid)(IfcGloballyUniqueId4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setname)(IfcLabel4) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcroot4/#setownerhistory)(IfcOwnerHistory4) |  |
| [setPropertyTemplates](#setpropertytemplates)(IfcCollection&lt;IfcPropertyTemplate4&gt;) |  |
| [setTemplateType](#settemplatetype)(IfcPropertySetTemplateTypeEnum4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcPropertySetTemplate4() {#constructor}

Initializes a new instance of the IfcPropertySetTemplate4 class.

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
public final IfcIdentifier4 getApplicableEntity()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDefines() {#getdefines}

```java
public final IfcCollection<IfcRelDefinesByTemplate4> getDefines()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelDefinesByTemplate4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcreldefinesbytemplate4/)>

### getTemplateType() {#gettemplatetype}

```java
public final IfcPropertySetTemplateTypeEnum4 getTemplateType()
```

**Returns:** [IfcPropertySetTemplateTypeEnum4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcpropertysettemplatetypeenum4/)

### hasPropertyTemplates() {#haspropertytemplates}

```java
public final IfcCollection<IfcPropertyTemplate4> hasPropertyTemplates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyTemplate4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertytemplate4/)>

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

### setApplicableEntity(IfcIdentifier4) {#setapplicableentity}

```java
public final void setApplicableEntity(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setPropertyTemplates(IfcCollection&lt;IfcPropertyTemplate4&gt;) {#setpropertytemplates}

```java
public final void setPropertyTemplates(IfcCollection<IfcPropertyTemplate4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPropertyTemplate4> |  |

### setTemplateType(IfcPropertySetTemplateTypeEnum4) {#settemplatetype}

```java
public final void setTemplateType(IfcPropertySetTemplateTypeEnum4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPropertySetTemplateTypeEnum4 |  |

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

* class [IfcPropertyTemplateDefinition4](../ifcpropertytemplatedefinition4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

