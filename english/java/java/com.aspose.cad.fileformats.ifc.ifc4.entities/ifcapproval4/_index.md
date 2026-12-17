---
title: "IfcApproval4 Class"
linktitle: "IfcApproval4"
articleTitle: "IfcApproval4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcApproval4 class. IfcApproval"
type: docs
weight: 230
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcapproval4/"
keywords: "IfcApproval4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcApproval4 class

IfcApproval

```java
public class IfcApproval4 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcApproval4](#constructor)() | Initializes a new instance of the IfcApproval4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApprovedObjects](#getapprovedobjects)() |  |
| [getApprovedResources](#getapprovedresources)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGivingApproval](#getgivingapproval)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentifier](#getidentifier)() |  |
| [getLevel](#getlevel)() |  |
| [getName](#getname)() |  |
| [getQualifier](#getqualifier)() |  |
| [getRelates](#getrelates)() |  |
| [getRequestingApproval](#getrequestingapproval)() |  |
| [getStatus](#getstatus)() |  |
| [getTimeOfApproval](#gettimeofapproval)() |  |
| [hasExternalReferences](#hasexternalreferences)() |  |
| [hashCode](#hashcode)() |  |
| [isRelatedWith](#isrelatedwith)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setGivingApproval](#setgivingapproval)(IfcActorSelect4) |  |
| [setIdentifier](#setidentifier)(IfcIdentifier4) |  |
| [setLevel](#setlevel)(IfcLabel4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setQualifier](#setqualifier)(IfcText4) |  |
| [setRequestingApproval](#setrequestingapproval)(IfcActorSelect4) |  |
| [setStatus](#setstatus)(IfcLabel4) |  |
| [setTimeOfApproval](#settimeofapproval)(IfcDateTime4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcApproval4() {#constructor}

Initializes a new instance of the IfcApproval4 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApprovedObjects() {#getapprovedobjects}

```java
public final IfcCollection<IfcRelAssociatesApproval4> getApprovedObjects()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcRelAssociatesApproval4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrelassociatesapproval4/)>

### getApprovedResources() {#getapprovedresources}

```java
public final IfcCollection<IfcResourceApprovalRelationship4> getApprovedResources()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceApprovalRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcresourceapprovalrelationship4/)>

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

### getGivingApproval() {#getgivingapproval}

```java
public final IfcActorSelect4 getGivingApproval()
```

**Returns:** [IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)

### getIdentifier() {#getidentifier}

```java
public final IfcIdentifier4 getIdentifier()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getLevel() {#getlevel}

```java
public final IfcLabel4 getLevel()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getName() {#getname}

```java
public final IfcLabel4 getName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getQualifier() {#getqualifier}

```java
public final IfcText4 getQualifier()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getRelates() {#getrelates}

```java
public final IfcCollection<IfcApprovalRelationship4> getRelates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcApprovalRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcapprovalrelationship4/)>

### getRequestingApproval() {#getrequestingapproval}

```java
public final IfcActorSelect4 getRequestingApproval()
```

**Returns:** [IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)

### getStatus() {#getstatus}

```java
public final IfcLabel4 getStatus()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getTimeOfApproval() {#gettimeofapproval}

```java
public final IfcDateTime4 getTimeOfApproval()
```

**Returns:** [IfcDateTime4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdatetime4/)

### hasExternalReferences() {#hasexternalreferences}

```java
public final IfcCollection<IfcExternalReferenceRelationship4> hasExternalReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcExternalReferenceRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreferencerelationship4/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRelatedWith() {#isrelatedwith}

```java
public final IfcCollection<IfcApprovalRelationship4> isRelatedWith()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcApprovalRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcapprovalrelationship4/)>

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

### setGivingApproval(IfcActorSelect4) {#setgivingapproval}

```java
public final void setGivingApproval(IfcActorSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4 |  |

### setIdentifier(IfcIdentifier4) {#setidentifier}

```java
public final void setIdentifier(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setLevel(IfcLabel4) {#setlevel}

```java
public final void setLevel(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setName(IfcLabel4) {#setname}

```java
public final void setName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setQualifier(IfcText4) {#setqualifier}

```java
public final void setQualifier(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setRequestingApproval(IfcActorSelect4) {#setrequestingapproval}

```java
public final void setRequestingApproval(IfcActorSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4 |  |

### setStatus(IfcLabel4) {#setstatus}

```java
public final void setStatus(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setTimeOfApproval(IfcDateTime4) {#settimeofapproval}

```java
public final void setTimeOfApproval(IfcDateTime4 value)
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

* class [IfcEntityBase](../../com.aspose.cad.fileformats.ifc/ifcentitybase/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

