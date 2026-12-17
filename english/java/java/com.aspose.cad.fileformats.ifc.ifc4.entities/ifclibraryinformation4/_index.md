---
title: "IfcLibraryInformation4 Class"
linktitle: "IfcLibraryInformation4"
articleTitle: "IfcLibraryInformation4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcLibraryInformation4 class. IfcLibraryInformation"
type: docs
weight: 3390
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifclibraryinformation4/"
keywords: "IfcLibraryInformation4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcLibraryInformation4 class

IfcLibraryInformation

```java
public class IfcLibraryInformation4 extends IfcExternalInformation4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcLibraryInformation4](#constructor)() | Initializes a new instance of the IfcLibraryInformation4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLibraryInfoForObjects](#getlibraryinfoforobjects)() |  |
| [getLocation](#getlocation)() |  |
| [getName](#getname)() |  |
| [getPublisher](#getpublisher)() |  |
| [getVersion](#getversion)() |  |
| [getVersionDate](#getversiondate)() |  |
| [hasLibraryReferences](#haslibraryreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setLocation](#setlocation)(IfcURIReference4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setPublisher](#setpublisher)(IfcActorSelect4) |  |
| [setVersion](#setversion)(IfcLabel4) |  |
| [setVersionDate](#setversiondate)(IfcDateTime4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcLibraryInformation4() {#constructor}

Initializes a new instance of the IfcLibraryInformation4 class.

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

### getLibraryInfoForObjects() {#getlibraryinfoforobjects}

```java
public final IfcCollection<IfcRelAssociatesLibrary4> getLibraryInfoForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesLibrary4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociateslibrary4/)>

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

### getPublisher() {#getpublisher}

```java
public final IfcActorSelect4 getPublisher()
```

**Returns:** [IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)

### getVersion() {#getversion}

```java
public final IfcLabel4 getVersion()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getVersionDate() {#getversiondate}

```java
public final IfcDateTime4 getVersionDate()
```

**Returns:** [IfcDateTime4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdatetime4/)

### hasLibraryReferences() {#haslibraryreferences}

```java
public final IfcCollection<IfcLibraryReference4> hasLibraryReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLibraryReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifclibraryreference4/)>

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

### setPublisher(IfcActorSelect4) {#setpublisher}

```java
public final void setPublisher(IfcActorSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4 |  |

### setVersion(IfcLabel4) {#setversion}

```java
public final void setVersion(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setVersionDate(IfcDateTime4) {#setversiondate}

```java
public final void setVersionDate(IfcDateTime4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4 |  |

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

