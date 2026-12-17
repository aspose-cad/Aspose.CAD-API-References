---
title: "IfcOrganization2X3 Class"
linktitle: "IfcOrganization2X3"
articleTitle: "IfcOrganization2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcOrganization2X3 class. IfcOrganization"
type: docs
weight: 3400
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcorganization2x3/"
keywords: "IfcOrganization2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcOrganization2X3 class

IfcOrganization

```java
public class IfcOrganization2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcOrganization2X3](#constructor)() | Initializes a new instance of the IfcOrganization2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAddresses](#getaddresses)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEngages](#getengages)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getOrganizationId](#getorganizationid)() |  |
| [getRelates](#getrelates)() |  |
| [getRoles](#getroles)() |  |
| [hashCode](#hashcode)() |  |
| [isRelatedBy](#isrelatedby)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setAddresses](#setaddresses)(IfcCollection&lt;IfcAddress2X3&gt;) |  |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setName](#setname)(IfcLabel2X3) |  |
| [setOrganizationId](#setorganizationid)(IfcIdentifier2X3) |  |
| [setRoles](#setroles)(IfcCollection&lt;IfcActorRole2X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcOrganization2X3() {#constructor}

Initializes a new instance of the IfcOrganization2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAddresses() {#getaddresses}

```java
public final IfcCollection<IfcAddress2X3> getAddresses()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAddress2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcaddress2x3/)>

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

### getEngages() {#getengages}

```java
public final IfcCollection<IfcPersonAndOrganization2X3> getEngages()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPersonAndOrganization2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpersonandorganization2x3/)>

### getName() {#getname}

```java
public final IfcLabel2X3 getName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getOrganizationId() {#getorganizationid}

```java
public final IfcIdentifier2X3 getOrganizationId()
```

**Returns:** [IfcIdentifier2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcidentifier2x3/)

### getRelates() {#getrelates}

```java
public final IfcCollection<IfcOrganizationRelationship2X3> getRelates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcOrganizationRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcorganizationrelationship2x3/)>

### getRoles() {#getroles}

```java
public final IfcCollection<IfcActorRole2X3> getRoles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcActorRole2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcactorrole2x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRelatedBy() {#isrelatedby}

```java
public final IfcCollection<IfcOrganizationRelationship2X3> isRelatedBy()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcOrganizationRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcorganizationrelationship2x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAddresses(IfcCollection&lt;IfcAddress2X3&gt;) {#setaddresses}

```java
public final void setAddresses(IfcCollection<IfcAddress2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcAddress2X3> |  |

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setName(IfcLabel2X3) {#setname}

```java
public final void setName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setOrganizationId(IfcIdentifier2X3) {#setorganizationid}

```java
public final void setOrganizationId(IfcIdentifier2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier2X3 |  |

### setRoles(IfcCollection&lt;IfcActorRole2X3&gt;) {#setroles}

```java
public final void setRoles(IfcCollection<IfcActorRole2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcActorRole2X3> |  |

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

