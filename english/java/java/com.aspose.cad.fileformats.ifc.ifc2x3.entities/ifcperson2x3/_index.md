---
title: "IfcPerson2X3 Class"
linktitle: "IfcPerson2X3"
articleTitle: "IfcPerson2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcPerson2X3 class. IfcPerson"
type: docs
weight: 3500
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcperson2x3/"
keywords: "IfcPerson2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPerson2X3 class

IfcPerson

```java
public class IfcPerson2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPerson2X3](#constructor)() | Initializes a new instance of the IfcPerson2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAddresses](#getaddresses)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEngagedIn](#getengagedin)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFamilyName](#getfamilyname)() |  |
| [getGivenName](#getgivenname)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMiddleNames](#getmiddlenames)() |  |
| [getPersonId](#getpersonid)() |  |
| [getPrefixTitles](#getprefixtitles)() |  |
| [getRoles](#getroles)() |  |
| [getSuffixTitles](#getsuffixtitles)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setAddresses](#setaddresses)(IfcCollection&lt;IfcAddress2X3&gt;) |  |
| [setFamilyName](#setfamilyname)(IfcLabel2X3) |  |
| [setGivenName](#setgivenname)(IfcLabel2X3) |  |
| [setMiddleNames](#setmiddlenames)(IfcCollection&lt;IfcLabel2X3&gt;) |  |
| [setPersonId](#setpersonid)(IfcIdentifier2X3) |  |
| [setPrefixTitles](#setprefixtitles)(IfcCollection&lt;IfcLabel2X3&gt;) |  |
| [setRoles](#setroles)(IfcCollection&lt;IfcActorRole2X3&gt;) |  |
| [setSuffixTitles](#setsuffixtitles)(IfcCollection&lt;IfcLabel2X3&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcPerson2X3() {#constructor}

Initializes a new instance of the IfcPerson2X3 class.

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

### getEngagedIn() {#getengagedin}

```java
public final IfcCollection<IfcPersonAndOrganization2X3> getEngagedIn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPersonAndOrganization2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpersonandorganization2x3/)>

### getFamilyName() {#getfamilyname}

```java
public final IfcLabel2X3 getFamilyName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getGivenName() {#getgivenname}

```java
public final IfcLabel2X3 getGivenName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getMiddleNames() {#getmiddlenames}

```java
public final IfcCollection<IfcLabel2X3> getMiddleNames()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)>

### getPersonId() {#getpersonid}

```java
public final IfcIdentifier2X3 getPersonId()
```

**Returns:** [IfcIdentifier2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcidentifier2x3/)

### getPrefixTitles() {#getprefixtitles}

```java
public final IfcCollection<IfcLabel2X3> getPrefixTitles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)>

### getRoles() {#getroles}

```java
public final IfcCollection<IfcActorRole2X3> getRoles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcActorRole2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcactorrole2x3/)>

### getSuffixTitles() {#getsuffixtitles}

```java
public final IfcCollection<IfcLabel2X3> getSuffixTitles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)>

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

### setAddresses(IfcCollection&lt;IfcAddress2X3&gt;) {#setaddresses}

```java
public final void setAddresses(IfcCollection<IfcAddress2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcAddress2X3> |  |

### setFamilyName(IfcLabel2X3) {#setfamilyname}

```java
public final void setFamilyName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setGivenName(IfcLabel2X3) {#setgivenname}

```java
public final void setGivenName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setMiddleNames(IfcCollection&lt;IfcLabel2X3&gt;) {#setmiddlenames}

```java
public final void setMiddleNames(IfcCollection<IfcLabel2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel2X3> |  |

### setPersonId(IfcIdentifier2X3) {#setpersonid}

```java
public final void setPersonId(IfcIdentifier2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier2X3 |  |

### setPrefixTitles(IfcCollection&lt;IfcLabel2X3&gt;) {#setprefixtitles}

```java
public final void setPrefixTitles(IfcCollection<IfcLabel2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel2X3> |  |

### setRoles(IfcCollection&lt;IfcActorRole2X3&gt;) {#setroles}

```java
public final void setRoles(IfcCollection<IfcActorRole2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcActorRole2X3> |  |

### setSuffixTitles(IfcCollection&lt;IfcLabel2X3&gt;) {#setsuffixtitles}

```java
public final void setSuffixTitles(IfcCollection<IfcLabel2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel2X3> |  |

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

