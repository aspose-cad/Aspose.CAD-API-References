---
title: "IfcClassification4 Class"
linktitle: "IfcClassification4"
articleTitle: "IfcClassification4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcClassification4 class. IfcClassification"
type: docs
weight: 970
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcclassification4/"
keywords: "IfcClassification4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcClassification4 class

IfcClassification

```java
public class IfcClassification4 extends IfcExternalInformation4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcClassification4](#constructor)() | Initializes a new instance of the IfcClassification4 class. |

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
| [getLocation](#getlocation)() |  |
| [getName](#getname)() |  |
| [getReferenceTokens](#getreferencetokens)() |  |
| [getSource](#getsource)() |  |
| [hasReferences](#hasreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setEdition](#setedition)(IfcLabel4) |  |
| [setEditionDate](#seteditiondate)(IfcDate4) |  |
| [setLocation](#setlocation)(IfcURIReference4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setReferenceTokens](#setreferencetokens)(IfcCollection&lt;IfcIdentifier4&gt;) |  |
| [setSource](#setsource)(IfcLabel4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcClassification4() {#constructor}

Initializes a new instance of the IfcClassification4 class.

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
public final IfcCollection<IfcRelAssociatesClassification4> getClassificationForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesClassification4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociatesclassification4/)>

### getDescription() {#getdescription}

```java
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getEdition() {#getedition}

```java
public final IfcLabel4 getEdition()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getEditionDate() {#geteditiondate}

```java
public final IfcDate4 getEditionDate()
```

**Returns:** [IfcDate4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdate4/)

### getLocation() {#getlocation}

```java
public final IfcURIReference4 getLocation()
```

**Returns:** [IfcURIReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcurireference4/)

### getName() {#getname}

```java
public final IfcLabel4 getName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getReferenceTokens() {#getreferencetokens}

```java
public final IfcCollection<IfcIdentifier4> getReferenceTokens()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)>

### getSource() {#getsource}

```java
public final IfcLabel4 getSource()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### hasReferences() {#hasreferences}

```java
public final IfcCollection<IfcClassificationReference4> hasReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcClassificationReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcclassificationreference4/)>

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

### setDescription(IfcText4) {#setdescription}

```java
public final void setDescription(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setEdition(IfcLabel4) {#setedition}

```java
public final void setEdition(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setEditionDate(IfcDate4) {#seteditiondate}

```java
public final void setEditionDate(IfcDate4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4 |  |

### setLocation(IfcURIReference4) {#setlocation}

```java
public final void setLocation(IfcURIReference4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcURIReference4 |  |

### setName(IfcLabel4) {#setname}

```java
public final void setName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setReferenceTokens(IfcCollection&lt;IfcIdentifier4&gt;) {#setreferencetokens}

```java
public final void setReferenceTokens(IfcCollection<IfcIdentifier4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcIdentifier4> |  |

### setSource(IfcLabel4) {#setsource}

```java
public final void setSource(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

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

* class [IfcExternalInformation4](../ifcexternalinformation4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

