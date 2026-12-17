---
title: "IfcDocumentReference4X3 Class"
linktitle: "IfcDocumentReference4X3"
articleTitle: "IfcDocumentReference4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcDocumentReference4X3 class. IfcDocumentReference"
type: docs
weight: 2210
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentreference4x3/"
keywords: "IfcDocumentReference4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcDocumentReference4X3 class

IfcDocumentReference

```java
public class IfcDocumentReference4X3 extends IfcExternalReference4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcDocumentReference4X3](#constructor)() | Initializes a new instance of the IfcDocumentReference4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getDocumentRefForObjects](#getdocumentrefforobjects)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getExternalReferenceForResources](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getexternalreferenceforresources)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getidentification)() |  |
| [getLocation](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getlocation)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getname)() |  |
| [getReferencedDocument](#getreferenceddocument)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setIdentification](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setidentification)(IfcIdentifier4X3) |  |
| [setLocation](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setlocation)(IfcURIReference4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setname)(IfcLabel4X3) |  |
| [setReferencedDocument](#setreferenceddocument)(IfcDocumentInformation4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcDocumentReference4X3() {#constructor}

Initializes a new instance of the IfcDocumentReference4X3 class.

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

### getDescription() {#getdescription}

```java
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getDocumentRefForObjects() {#getdocumentrefforobjects}

```java
public final IfcCollection<IfcRelAssociatesDocument4X3> getDocumentRefForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesDocument4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassociatesdocument4x3/)>

### getReferencedDocument() {#getreferenceddocument}

```java
public final IfcDocumentInformation4X3 getReferencedDocument()
```

**Returns:** [IfcDocumentInformation4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentinformation4x3/)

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

### setReferencedDocument(IfcDocumentInformation4X3) {#setreferenceddocument}

```java
public final void setReferencedDocument(IfcDocumentInformation4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentInformation4X3 |  |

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

* class [IfcExternalReference4X3](../ifcexternalreference4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

