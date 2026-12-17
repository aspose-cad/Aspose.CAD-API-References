---
title: "IfcApproval2X3 Class"
linktitle: "IfcApproval2X3"
articleTitle: "IfcApproval2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcApproval2X3 class. IfcApproval"
type: docs
weight: 250
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcapproval2x3/"
keywords: "IfcApproval2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcApproval2X3 class

IfcApproval

```java
public class IfcApproval2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcApproval2X3](#constructor)() | Initializes a new instance of the IfcApproval2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getActors](#getactors)() |  |
| [getApprovalDateTime](#getapprovaldatetime)() |  |
| [getApprovalLevel](#getapprovallevel)() |  |
| [getApprovalQualifier](#getapprovalqualifier)() |  |
| [getApprovalStatus](#getapprovalstatus)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIdentifier](#getidentifier)() |  |
| [getName](#getname)() |  |
| [getRelates](#getrelates)() |  |
| [hashCode](#hashcode)() |  |
| [isRelatedWith](#isrelatedwith)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApprovalDateTime](#setapprovaldatetime)(IfcDateTimeSelect2X3) |  |
| [setApprovalLevel](#setapprovallevel)(IfcLabel2X3) |  |
| [setApprovalQualifier](#setapprovalqualifier)(IfcText2X3) |  |
| [setApprovalStatus](#setapprovalstatus)(IfcLabel2X3) |  |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setIdentifier](#setidentifier)(IfcIdentifier2X3) |  |
| [setName](#setname)(IfcLabel2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcApproval2X3() {#constructor}

Initializes a new instance of the IfcApproval2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getActors() {#getactors}

```java
public final IfcCollection<IfcApprovalActorRelationship2X3> getActors()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcApprovalActorRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcapprovalactorrelationship2x3/)>

### getApprovalDateTime() {#getapprovaldatetime}

```java
public final IfcDateTimeSelect2X3 getApprovalDateTime()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getApprovalLevel() {#getapprovallevel}

```java
public final IfcLabel2X3 getApprovalLevel()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getApprovalQualifier() {#getapprovalqualifier}

```java
public final IfcText2X3 getApprovalQualifier()
```

**Returns:** [IfcText2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctext2x3/)

### getApprovalStatus() {#getapprovalstatus}

```java
public final IfcLabel2X3 getApprovalStatus()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDescription() {#getdescription}

```java
public final IfcText2X3 getDescription()
```

**Returns:** [IfcText2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctext2x3/)

### getIdentifier() {#getidentifier}

```java
public final IfcIdentifier2X3 getIdentifier()
```

**Returns:** [IfcIdentifier2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcidentifier2x3/)

### getName() {#getname}

```java
public final IfcLabel2X3 getName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getRelates() {#getrelates}

```java
public final IfcCollection<IfcApprovalRelationship2X3> getRelates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcApprovalRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcapprovalrelationship2x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRelatedWith() {#isrelatedwith}

```java
public final IfcCollection<IfcApprovalRelationship2X3> isRelatedWith()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcApprovalRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcapprovalrelationship2x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setApprovalDateTime(IfcDateTimeSelect2X3) {#setapprovaldatetime}

```java
public final void setApprovalDateTime(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setApprovalLevel(IfcLabel2X3) {#setapprovallevel}

```java
public final void setApprovalLevel(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setApprovalQualifier(IfcText2X3) {#setapprovalqualifier}

```java
public final void setApprovalQualifier(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setApprovalStatus(IfcLabel2X3) {#setapprovalstatus}

```java
public final void setApprovalStatus(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setIdentifier(IfcIdentifier2X3) {#setidentifier}

```java
public final void setIdentifier(IfcIdentifier2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier2X3 |  |

### setName(IfcLabel2X3) {#setname}

```java
public final void setName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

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
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

