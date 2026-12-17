---
title: "IfcClassificationReference4 Class"
linktitle: "IfcClassificationReference4"
articleTitle: "IfcClassificationReference4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcClassificationReference4 class. IfcClassificationReference"
type: docs
weight: 980
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcclassificationreference4/"
keywords: "IfcClassificationReference4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcClassificationReference4 class

IfcClassificationReference

```java
public class IfcClassificationReference4 extends IfcExternalReference4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcClassificationReference4](#constructor)() | Initializes a new instance of the IfcClassificationReference4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClassificationRefForObjects](#getclassificationrefforobjects)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getExternalReferenceForResources](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getexternalreferenceforresources)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getidentification)() |  |
| [getLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getlocation)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getname)() |  |
| [getReferencedSource](#getreferencedsource)() |  |
| [getSort](#getsort)() |  |
| [hasReferences](#hasreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setidentification)(IfcIdentifier4) |  |
| [setLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setlocation)(IfcURIReference4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setname)(IfcLabel4) |  |
| [setReferencedSource](#setreferencedsource)(IfcClassificationReferenceSelect4) |  |
| [setSort](#setsort)(IfcIdentifier4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcClassificationReference4() {#constructor}

Initializes a new instance of the IfcClassificationReference4 class.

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

### getClassificationRefForObjects() {#getclassificationrefforobjects}

```java
public final IfcCollection<IfcRelAssociatesClassification4> getClassificationRefForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesClassification4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociatesclassification4/)>

### getDescription() {#getdescription}

```java
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getReferencedSource() {#getreferencedsource}

```java
public final IfcClassificationReferenceSelect4 getReferencedSource()
```

**Returns:** [IfcClassificationReferenceSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcclassificationreferenceselect4/)

### getSort() {#getsort}

```java
public final IfcIdentifier4 getSort()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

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

### setReferencedSource(IfcClassificationReferenceSelect4) {#setreferencedsource}

```java
public final void setReferencedSource(IfcClassificationReferenceSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcClassificationReferenceSelect4 |  |

### setSort(IfcIdentifier4) {#setsort}

```java
public final void setSort(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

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

* class [IfcExternalReference4](../ifcexternalreference4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

