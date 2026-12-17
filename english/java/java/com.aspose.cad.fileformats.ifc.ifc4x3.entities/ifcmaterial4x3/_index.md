---
title: "IfcMaterial4X3 Class"
linktitle: "IfcMaterial4X3"
articleTitle: "IfcMaterial4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcMaterial4X3 class. IfcMaterial"
type: docs
weight: 4120
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterial4x3/"
keywords: "IfcMaterial4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcMaterial4X3 class

IfcMaterial

```java
public class IfcMaterial4X3 extends IfcMaterialDefinition4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcMaterial4X3](#constructor)() | Initializes a new instance of the IfcMaterial4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAssociatedTo](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialdefinition4x3/#getassociatedto)() |  |
| [getCategory](#getcategory)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getRelatesTo](#getrelatesto)() |  |
| [hasExternalReferences](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialdefinition4x3/#hasexternalreferences)() |  |
| [hasProperties](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialdefinition4x3/#hasproperties)() |  |
| [hasRepresentation](#hasrepresentation)() |  |
| [hashCode](#hashcode)() |  |
| [isRelatedWith](#isrelatedwith)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCategory](#setcategory)(IfcLabel4X3) |  |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setName](#setname)(IfcLabel4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcMaterial4X3() {#constructor}

Initializes a new instance of the IfcMaterial4X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCategory() {#getcategory}

```java
public final IfcLabel4X3 getCategory()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDescription() {#getdescription}

```java
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getName() {#getname}

```java
public final IfcLabel4X3 getName()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getRelatesTo() {#getrelatesto}

```java
public final IfcCollection<IfcMaterialRelationship4X3> getRelatesTo()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcMaterialRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialrelationship4x3/)>

### hasRepresentation() {#hasrepresentation}

```java
public final IfcCollection<IfcMaterialDefinitionRepresentation4X3> hasRepresentation()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcMaterialDefinitionRepresentation4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialdefinitionrepresentation4x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRelatedWith() {#isrelatedwith}

```java
public final IfcCollection<IfcMaterialRelationship4X3> isRelatedWith()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcMaterialRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcmaterialrelationship4x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setCategory(IfcLabel4X3) {#setcategory}

```java
public final void setCategory(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setName(IfcLabel4X3) {#setname}

```java
public final void setName(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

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

* class [IfcMaterialDefinition4X3](../ifcmaterialdefinition4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

