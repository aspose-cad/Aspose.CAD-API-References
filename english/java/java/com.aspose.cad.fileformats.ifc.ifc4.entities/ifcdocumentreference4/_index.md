---
title: "IfcDocumentReference4 Class"
linktitle: "IfcDocumentReference4"
articleTitle: "IfcDocumentReference4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcDocumentReference4 class. IfcDocumentReference"
type: docs
weight: 1920
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentreference4/"
keywords: "IfcDocumentReference4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcDocumentReference4 class

IfcDocumentReference

```java
public class IfcDocumentReference4 extends IfcExternalReference4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcDocumentReference4](#constructor)() | Initializes a new instance of the IfcDocumentReference4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getDocumentRefForObjects](#getdocumentrefforobjects)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getExternalReferenceForResources](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getexternalreferenceforresources)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getidentification)() |  |
| [getLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getlocation)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getname)() |  |
| [getReferencedDocument](#getreferenceddocument)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setidentification)(IfcIdentifier4) |  |
| [setLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setlocation)(IfcURIReference4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setname)(IfcLabel4) |  |
| [setReferencedDocument](#setreferenceddocument)(IfcDocumentInformation4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcDocumentReference4() {#constructor}

Initializes a new instance of the IfcDocumentReference4 class.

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
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getDocumentRefForObjects() {#getdocumentrefforobjects}

```java
public final IfcCollection<IfcRelAssociatesDocument4> getDocumentRefForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesDocument4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociatesdocument4/)>

### getReferencedDocument() {#getreferenceddocument}

```java
public final IfcDocumentInformation4 getReferencedDocument()
```

**Returns:** [IfcDocumentInformation4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentinformation4/)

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

### setReferencedDocument(IfcDocumentInformation4) {#setreferenceddocument}

```java
public final void setReferencedDocument(IfcDocumentInformation4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentInformation4 |  |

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

