---
title: "IfcClassification4X3 Class"
linktitle: "IfcClassification4X3"
articleTitle: "IfcClassification4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcClassification4X3 class. IfcClassification"
type: docs
weight: 1140
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcclassification4x3/"
keywords: "IfcClassification4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcClassification4X3 class

IfcClassification

```java
public class IfcClassification4X3 extends IfcExternalInformation4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcClassification4X3](#constructor)() | Initializes a new instance of the IfcClassification4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClassificationForObjects](#getclassificationforobjects)() |  |
| [getDescription](#getdescription)() |  |
| [getEdition](#getedition)() |  |
| [getEditionDate](#geteditiondate)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getReferenceTokens](#getreferencetokens)() |  |
| [getSource](#getsource)() |  |
| [getSpecification](#getspecification)() |  |
| [hasReferences](#hasreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setEdition](#setedition)(IfcLabel4X3) |  |
| [setEditionDate](#seteditiondate)(IfcDate4X3) |  |
| [setName](#setname)(IfcLabel4X3) |  |
| [setReferenceTokens](#setreferencetokens)(IfcCollection&lt;IfcIdentifier4X3&gt;) |  |
| [setSource](#setsource)(IfcLabel4X3) |  |
| [setSpecification](#setspecification)(IfcURIReference4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcClassification4X3() {#constructor}

Initializes a new instance of the IfcClassification4X3 class.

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

### getClassificationForObjects() {#getclassificationforobjects}

```java
public final IfcCollection<IfcRelAssociatesClassification4X3> getClassificationForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesClassification4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassociatesclassification4x3/)>

### getDescription() {#getdescription}

```java
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getEdition() {#getedition}

```java
public final IfcLabel4X3 getEdition()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getEditionDate() {#geteditiondate}

```java
public final IfcDate4X3 getEditionDate()
```

**Returns:** [IfcDate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdate4x3/)

### getName() {#getname}

```java
public final IfcLabel4X3 getName()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getReferenceTokens() {#getreferencetokens}

```java
public final IfcCollection<IfcIdentifier4X3> getReferenceTokens()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)>

### getSource() {#getsource}

```java
public final IfcLabel4X3 getSource()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getSpecification() {#getspecification}

```java
public final IfcURIReference4X3 getSpecification()
```

**Returns:** [IfcURIReference4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcurireference4x3/)

### hasReferences() {#hasreferences}

```java
public final IfcCollection<IfcClassificationReference4X3> hasReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcClassificationReference4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcclassificationreference4x3/)>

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

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setEdition(IfcLabel4X3) {#setedition}

```java
public final void setEdition(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setEditionDate(IfcDate4X3) {#seteditiondate}

```java
public final void setEditionDate(IfcDate4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4X3 |  |

### setName(IfcLabel4X3) {#setname}

```java
public final void setName(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setReferenceTokens(IfcCollection&lt;IfcIdentifier4X3&gt;) {#setreferencetokens}

```java
public final void setReferenceTokens(IfcCollection<IfcIdentifier4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcIdentifier4X3> |  |

### setSource(IfcLabel4X3) {#setsource}

```java
public final void setSource(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setSpecification(IfcURIReference4X3) {#setspecification}

```java
public final void setSpecification(IfcURIReference4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcURIReference4X3 |  |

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

* class [IfcExternalInformation4X3](../ifcexternalinformation4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

