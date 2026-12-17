---
title: "IfcDocumentInformation4 Class"
linktitle: "IfcDocumentInformation4"
articleTitle: "IfcDocumentInformation4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcDocumentInformation4 class. IfcDocumentInformation"
type: docs
weight: 1900
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentinformation4/"
keywords: "IfcDocumentInformation4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcDocumentInformation4 class

IfcDocumentInformation

```java
public class IfcDocumentInformation4 extends IfcExternalInformation4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcDocumentInformation4](#constructor)() | Initializes a new instance of the IfcDocumentInformation4 class. |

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
| [setConfidentiality](#setconfidentiality)(IfcDocumentConfidentialityEnum4) |  |
| [setCreationTime](#setcreationtime)(IfcDateTime4) |  |
| [setDescription](#setdescription)(IfcText4) |  |
| [setDocumentOwner](#setdocumentowner)(IfcActorSelect4) |  |
| [setEditors](#seteditors)(IfcCollection&lt;IfcActorSelect4&gt;) |  |
| [setElectronicFormat](#setelectronicformat)(IfcIdentifier4) |  |
| [setIdentification](#setidentification)(IfcIdentifier4) |  |
| [setIntendedUse](#setintendeduse)(IfcText4) |  |
| [setLastRevisionTime](#setlastrevisiontime)(IfcDateTime4) |  |
| [setLocation](#setlocation)(IfcURIReference4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setPurpose](#setpurpose)(IfcText4) |  |
| [setRevision](#setrevision)(IfcLabel4) |  |
| [setScope](#setscope)(IfcText4) |  |
| [setStatus](#setstatus)(IfcDocumentStatusEnum4) |  |
| [setValidFrom](#setvalidfrom)(IfcDate4) |  |
| [setValidUntil](#setvaliduntil)(IfcDate4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcDocumentInformation4() {#constructor}

Initializes a new instance of the IfcDocumentInformation4 class.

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
public final IfcDocumentConfidentialityEnum4 getConfidentiality()
```

**Returns:** [IfcDocumentConfidentialityEnum4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdocumentconfidentialityenum4/)

### getCreationTime() {#getcreationtime}

```java
public final IfcDateTime4 getCreationTime()
```

**Returns:** [IfcDateTime4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdatetime4/)

### getDescription() {#getdescription}

```java
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getDocumentInfoForObjects() {#getdocumentinfoforobjects}

```java
public final IfcCollection<IfcRelAssociatesDocument4> getDocumentInfoForObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesDocument4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociatesdocument4/)>

### getDocumentOwner() {#getdocumentowner}

```java
public final IfcActorSelect4 getDocumentOwner()
```

**Returns:** [IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)

### getEditors() {#geteditors}

```java
public final IfcCollection<IfcActorSelect4> getEditors()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)>

### getElectronicFormat() {#getelectronicformat}

```java
public final IfcIdentifier4 getElectronicFormat()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getIdentification() {#getidentification}

```java
public final IfcIdentifier4 getIdentification()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getIntendedUse() {#getintendeduse}

```java
public final IfcText4 getIntendedUse()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getLastRevisionTime() {#getlastrevisiontime}

```java
public final IfcDateTime4 getLastRevisionTime()
```

**Returns:** [IfcDateTime4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdatetime4/)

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

### getPurpose() {#getpurpose}

```java
public final IfcText4 getPurpose()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getRevision() {#getrevision}

```java
public final IfcLabel4 getRevision()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getScope() {#getscope}

```java
public final IfcText4 getScope()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getStatus() {#getstatus}

```java
public final IfcDocumentStatusEnum4 getStatus()
```

**Returns:** [IfcDocumentStatusEnum4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdocumentstatusenum4/)

### getValidFrom() {#getvalidfrom}

```java
public final IfcDate4 getValidFrom()
```

**Returns:** [IfcDate4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdate4/)

### getValidUntil() {#getvaliduntil}

```java
public final IfcDate4 getValidUntil()
```

**Returns:** [IfcDate4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdate4/)

### hasDocumentReferences() {#hasdocumentreferences}

```java
public final IfcCollection<IfcDocumentReference4> hasDocumentReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentreference4/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isPointedTo() {#ispointedto}

```java
public final IfcCollection<IfcDocumentInformationRelationship4> isPointedTo()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentInformationRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentinformationrelationship4/)>

### isPointer() {#ispointer}

```java
public final IfcCollection<IfcDocumentInformationRelationship4> isPointer()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcDocumentInformationRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdocumentinformationrelationship4/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setConfidentiality(IfcDocumentConfidentialityEnum4) {#setconfidentiality}

```java
public final void setConfidentiality(IfcDocumentConfidentialityEnum4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentConfidentialityEnum4 |  |

### setCreationTime(IfcDateTime4) {#setcreationtime}

```java
public final void setCreationTime(IfcDateTime4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4 |  |

### setDescription(IfcText4) {#setdescription}

```java
public final void setDescription(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setDocumentOwner(IfcActorSelect4) {#setdocumentowner}

```java
public final void setDocumentOwner(IfcActorSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4 |  |

### setEditors(IfcCollection&lt;IfcActorSelect4&gt;) {#seteditors}

```java
public final void setEditors(IfcCollection<IfcActorSelect4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcActorSelect4> |  |

### setElectronicFormat(IfcIdentifier4) {#setelectronicformat}

```java
public final void setElectronicFormat(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setIdentification(IfcIdentifier4) {#setidentification}

```java
public final void setIdentification(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setIntendedUse(IfcText4) {#setintendeduse}

```java
public final void setIntendedUse(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setLastRevisionTime(IfcDateTime4) {#setlastrevisiontime}

```java
public final void setLastRevisionTime(IfcDateTime4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4 |  |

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

### setPurpose(IfcText4) {#setpurpose}

```java
public final void setPurpose(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setRevision(IfcLabel4) {#setrevision}

```java
public final void setRevision(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setScope(IfcText4) {#setscope}

```java
public final void setScope(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setStatus(IfcDocumentStatusEnum4) {#setstatus}

```java
public final void setStatus(IfcDocumentStatusEnum4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDocumentStatusEnum4 |  |

### setValidFrom(IfcDate4) {#setvalidfrom}

```java
public final void setValidFrom(IfcDate4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4 |  |

### setValidUntil(IfcDate4) {#setvaliduntil}

```java
public final void setValidUntil(IfcDate4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDate4 |  |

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

