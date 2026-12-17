---
title: "IfcLibraryReference4X3 Class"
linktitle: "IfcLibraryReference4X3"
articleTitle: "IfcLibraryReference4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcLibraryReference4X3 class. IfcLibraryReference"
type: docs
weight: 3870
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifclibraryreference4x3/"
keywords: "IfcLibraryReference4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcLibraryReference4X3 class

IfcLibraryReference

```java
public class IfcLibraryReference4X3 extends IfcExternalReference4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcLibraryReference4X3](#constructor)() | Initializes a new instance of the IfcLibraryReference4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getExternalReferenceForResources](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getexternalreferenceforresources)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getidentification)() |  |
| [getLanguage](#getlanguage)() |  |
| [getLibraryRefForObjects](#getlibraryrefforobjects)() |  |
| [getLocation](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getlocation)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#getname)() |  |
| [getReferencedLibrary](#getreferencedlibrary)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setIdentification](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setidentification)(IfcIdentifier4X3) |  |
| [setLanguage](#setlanguage)(IfcLanguageId4X3) |  |
| [setLocation](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setlocation)(IfcURIReference4X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreference4x3/#setname)(IfcLabel4X3) |  |
| [setReferencedLibrary](#setreferencedlibrary)(IfcLibraryInformation4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcLibraryReference4X3() {#constructor}

Initializes a new instance of the IfcLibraryReference4X3 class.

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

### getLanguage() {#getlanguage}

```java
public final IfcLanguageId4X3 getLanguage()
```

**Returns:** [IfcLanguageId4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclanguageid4x3/)

### getLibraryRefForObjects() {#getlibraryrefforobjects}

```java
public final IfcCollection<IfcRelAssociatesLibrary4X3> getLibraryRefForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesLibrary4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassociateslibrary4x3/)>

### getReferencedLibrary() {#getreferencedlibrary}

```java
public final IfcLibraryInformation4X3 getReferencedLibrary()
```

**Returns:** [IfcLibraryInformation4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifclibraryinformation4x3/)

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

### setLanguage(IfcLanguageId4X3) {#setlanguage}

```java
public final void setLanguage(IfcLanguageId4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLanguageId4X3 |  |

### setReferencedLibrary(IfcLibraryInformation4X3) {#setreferencedlibrary}

```java
public final void setReferencedLibrary(IfcLibraryInformation4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLibraryInformation4X3 |  |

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

