---
title: "IfcDocumentInformation4X3 Class"
linktitle: "IfcDocumentInformation4X3"
articleTitle: "IfcDocumentInformation4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcDocumentInformation4X3 class. IfcDocumentInformation"
type: docs
weight: 2190
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentinformation4x3/"
keywords: "IfcDocumentInformation4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcDocumentInformation4X3 class

IfcDocumentInformation

```java
public class IfcDocumentInformation4X3 extends IfcExternalInformation4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcDocumentInformation4X3](#constructor)() | Initializes a new instance of the IfcDocumentInformation4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getConfidentiality](#getconfidentiality)() |  |
| [getCreationTime](#getcreationtime)() |  |
| [getDescription](#getdescription)() |  |
| [getDocumentInfoForObjects](#getdocumentinfoforobjects)() |  |
| [getDocumentOwner](#getdocumentowner)() |  |
| [getEditors](#geteditors)() |  |
| [getElectronicFormat](#getelectronicformat)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentification](#getidentification)() |  |
| [getIntendedUse](#getintendeduse)() |  |
| [getLastRevisionTime](#getlastrevisiontime)() |  |
| [getLocation](#getlocation)() |  |
| [getName](#getname)() |  |
| [getPurpose](#getpurpose)() |  |
| [getRevision](#getrevision)() |  |
| [getScope](#getscope)() |  |
| [getStatus](#getstatus)() |  |
| [getValidFrom](#getvalidfrom)() |  |
| [getValidUntil](#getvaliduntil)() |  |
| [hasDocumentReferences](#hasdocumentreferences)() |  |
| [hashCode](#hashcode)() |  |
| [isPointedTo](#ispointedto)() |  |
| [isPointer](#ispointer)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setConfidentiality](#setconfidentiality)(IfcDocumentConfidentialityEnum4X3) |  |
| [setCreationTime](#setcreationtime)(IfcDateTime4X3) |  |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setDocumentOwner](#setdocumentowner)(IfcActorSelect4X3) |  |
| [setEditors](#seteditors)(IfcCollection&lt;IfcActorSelect4X3&gt;) |  |
| [setElectronicFormat](#setelectronicformat)(IfcIdentifier4X3) |  |
| [setIdentification](#setidentification)(IfcIdentifier4X3) |  |
| [setIntendedUse](#setintendeduse)(IfcText4X3) |  |
| [setLastRevisionTime](#setlastrevisiontime)(IfcDateTime4X3) |  |
| [setLocation](#setlocation)(IfcURIReference4X3) |  |
| [setName](#setname)(IfcLabel4X3) |  |
| [setPurpose](#setpurpose)(IfcText4X3) |  |
| [setRevision](#setrevision)(IfcLabel4X3) |  |
| [setScope](#setscope)(IfcText4X3) |  |
| [setStatus](#setstatus)(IfcDocumentStatusEnum4X3) |  |
| [setValidFrom](#setvalidfrom)(IfcDate4X3) |  |
| [setValidUntil](#setvaliduntil)(IfcDate4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcDocumentInformation4X3() {#constructor}

Initializes a new instance of the IfcDocumentInformation4X3 class.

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

### getConfidentiality() {#getconfidentiality}

```java
public final IfcDocumentConfidentialityEnum4X3 getConfidentiality()
```

**Returns:** [IfcDocumentConfidentialityEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdocumentconfidentialityenum4x3/)

### getCreationTime() {#getcreationtime}

```java
public final IfcDateTime4X3 getCreationTime()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getDescription() {#getdescription}

```java
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getDocumentInfoForObjects() {#getdocumentinfoforobjects}

```java
public final IfcCollection<IfcRelAssociatesDocument4X3> getDocumentInfoForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesDocument4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrelassociatesdocument4x3/)>

### getDocumentOwner() {#getdocumentowner}

```java
public final IfcActorSelect4X3 getDocumentOwner()
```

**Returns:** [IfcActorSelect4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcactorselect4x3/)

### getEditors() {#geteditors}

```java
public final IfcCollection<IfcActorSelect4X3> getEditors()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcActorSelect4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcactorselect4x3/)>

### getElectronicFormat() {#getelectronicformat}

```java
public final IfcIdentifier4X3 getElectronicFormat()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getIdentification() {#getidentification}

```java
public final IfcIdentifier4X3 getIdentification()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getIntendedUse() {#getintendeduse}

```java
public final IfcText4X3 getIntendedUse()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getLastRevisionTime() {#getlastrevisiontime}

```java
public final IfcDateTime4X3 getLastRevisionTime()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getLocation() {#getlocation}

```java
public final IfcURIReference4X3 getLocation()
```

**Returns:** [IfcURIReference4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcurireference4x3/)

### getName() {#getname}

```java
public final IfcLabel4X3 getName()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getPurpose() {#getpurpose}

```java
public final IfcText4X3 getPurpose()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getRevision() {#getrevision}

```java
public final IfcLabel4X3 getRevision()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getScope() {#getscope}

```java
public final IfcText4X3 getScope()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getStatus() {#getstatus}

```java
public final IfcDocumentStatusEnum4X3 getStatus()
```

**Returns:** [IfcDocumentStatusEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdocumentstatusenum4x3/)

### getValidFrom() {#getvalidfrom}

```java
public final IfcDate4X3 getValidFrom()
```

**Returns:** [IfcDate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdate4x3/)

### getValidUntil() {#getvaliduntil}

```java
public final IfcDate4X3 getValidUntil()
```

**Returns:** [IfcDate4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdate4x3/)

### hasDocumentReferences() {#hasdocumentreferences}

```java
public final IfcCollection<IfcDocumentReference4X3> hasDocumentReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentReference4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentreference4x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isPointedTo() {#ispointedto}

```java
public final IfcCollection<IfcDocumentInformationRelationship4X3> isPointedTo()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentInformationRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentinformationrelationship4x3/)>

### isPointer() {#ispointer}

```java
public final IfcCollection<IfcDocumentInformationRelationship4X3> isPointer()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentInformationRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcdocumentinformationrelationship4x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setConfidentiality(IfcDocumentConfidentialityEnum4X3) {#setconfidentiality}

```java
public final void setConfidentiality(IfcDocumentConfidentialityEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentConfidentialityEnum4X3 |  |

### setCreationTime(IfcDateTime4X3) {#setcreationtime}

```java
public final void setCreationTime(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setDocumentOwner(IfcActorSelect4X3) {#setdocumentowner}

```java
public final void setDocumentOwner(IfcActorSelect4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4X3 |  |

### setEditors(IfcCollection&lt;IfcActorSelect4X3&gt;) {#seteditors}

```java
public final void setEditors(IfcCollection<IfcActorSelect4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcActorSelect4X3> |  |

### setElectronicFormat(IfcIdentifier4X3) {#setelectronicformat}

```java
public final void setElectronicFormat(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setIdentification(IfcIdentifier4X3) {#setidentification}

```java
public final void setIdentification(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setIntendedUse(IfcText4X3) {#setintendeduse}

```java
public final void setIntendedUse(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setLastRevisionTime(IfcDateTime4X3) {#setlastrevisiontime}

```java
public final void setLastRevisionTime(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setLocation(IfcURIReference4X3) {#setlocation}

```java
public final void setLocation(IfcURIReference4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcURIReference4X3 |  |

### setName(IfcLabel4X3) {#setname}

```java
public final void setName(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setPurpose(IfcText4X3) {#setpurpose}

```java
public final void setPurpose(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setRevision(IfcLabel4X3) {#setrevision}

```java
public final void setRevision(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setScope(IfcText4X3) {#setscope}

```java
public final void setScope(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setStatus(IfcDocumentStatusEnum4X3) {#setstatus}

```java
public final void setStatus(IfcDocumentStatusEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentStatusEnum4X3 |  |

### setValidFrom(IfcDate4X3) {#setvalidfrom}

```java
public final void setValidFrom(IfcDate4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4X3 |  |

### setValidUntil(IfcDate4X3) {#setvaliduntil}

```java
public final void setValidUntil(IfcDate4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4X3 |  |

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

