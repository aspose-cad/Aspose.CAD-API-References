---
title: "IfcLibraryReference4 Class"
linktitle: "IfcLibraryReference4"
articleTitle: "IfcLibraryReference4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcLibraryReference4 class. IfcLibraryReference"
type: docs
weight: 3400
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifclibraryreference4/"
keywords: "IfcLibraryReference4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcLibraryReference4 class

IfcLibraryReference

```java
public class IfcLibraryReference4 extends IfcExternalReference4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcLibraryReference4](#constructor)() | Initializes a new instance of the IfcLibraryReference4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getExternalReferenceForResources](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getexternalreferenceforresources)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getidentification)() |  |
| [getLanguage](#getlanguage)() |  |
| [getLibraryRefForObjects](#getlibraryrefforobjects)() |  |
| [getLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getlocation)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#getname)() |  |
| [getReferencedLibrary](#getreferencedlibrary)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setIdentification](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setidentification)(IfcIdentifier4) |  |
| [setLanguage](#setlanguage)(IfcLanguageId4) |  |
| [setLocation](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setlocation)(IfcURIReference4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreference4/#setname)(IfcLabel4) |  |
| [setReferencedLibrary](#setreferencedlibrary)(IfcLibraryInformation4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcLibraryReference4() {#constructor}

Initializes a new instance of the IfcLibraryReference4 class.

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

### getLanguage() {#getlanguage}

```java
public final IfcLanguageId4 getLanguage()
```

**Returns:** [IfcLanguageId4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclanguageid4/)

### getLibraryRefForObjects() {#getlibraryrefforobjects}

```java
public final IfcCollection<IfcRelAssociatesLibrary4> getLibraryRefForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesLibrary4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociateslibrary4/)>

### getReferencedLibrary() {#getreferencedlibrary}

```java
public final IfcLibraryInformation4 getReferencedLibrary()
```

**Returns:** [IfcLibraryInformation4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifclibraryinformation4/)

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

### setLanguage(IfcLanguageId4) {#setlanguage}

```java
public final void setLanguage(IfcLanguageId4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLanguageId4 |  |

### setReferencedLibrary(IfcLibraryInformation4) {#setreferencedlibrary}

```java
public final void setReferencedLibrary(IfcLibraryInformation4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLibraryInformation4 |  |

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

