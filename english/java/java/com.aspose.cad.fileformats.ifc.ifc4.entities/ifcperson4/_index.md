---
title: "IfcPerson4 Class"
linktitle: "IfcPerson4"
articleTitle: "IfcPerson4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcPerson4 class. IfcPerson"
type: docs
weight: 4130
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcperson4/"
keywords: "IfcPerson4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPerson4 class

IfcPerson

```java
public class IfcPerson4 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPerson4](#constructor)() | Initializes a new instance of the IfcPerson4 class. |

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
| [getIdentification](#getidentification)() |  |
| [getMiddleNames](#getmiddlenames)() |  |
| [getPrefixTitles](#getprefixtitles)() |  |
| [getRoles](#getroles)() |  |
| [getSuffixTitles](#getsuffixtitles)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setAddresses](#setaddresses)(IfcCollection&lt;IfcAddress4&gt;) |  |
| [setFamilyName](#setfamilyname)(IfcLabel4) |  |
| [setGivenName](#setgivenname)(IfcLabel4) |  |
| [setIdentification](#setidentification)(IfcIdentifier4) |  |
| [setMiddleNames](#setmiddlenames)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [setPrefixTitles](#setprefixtitles)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [setRoles](#setroles)(IfcCollection&lt;IfcActorRole4&gt;) |  |
| [setSuffixTitles](#setsuffixtitles)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcPerson4() {#constructor}

Initializes a new instance of the IfcPerson4 class.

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
public final IfcCollection<IfcAddress4> getAddresses()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAddress4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEngagedIn() {#getengagedin}

```java
public final IfcCollection<IfcPersonAndOrganization4> getEngagedIn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPersonAndOrganization4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpersonandorganization4/)>

### getFamilyName() {#getfamilyname}

```java
public final IfcLabel4 getFamilyName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getGivenName() {#getgivenname}

```java
public final IfcLabel4 getGivenName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getIdentification() {#getidentification}

```java
public final IfcIdentifier4 getIdentification()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getMiddleNames() {#getmiddlenames}

```java
public final IfcCollection<IfcLabel4> getMiddleNames()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

### getPrefixTitles() {#getprefixtitles}

```java
public final IfcCollection<IfcLabel4> getPrefixTitles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

### getRoles() {#getroles}

```java
public final IfcCollection<IfcActorRole4> getRoles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcActorRole4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcactorrole4/)>

### getSuffixTitles() {#getsuffixtitles}

```java
public final IfcCollection<IfcLabel4> getSuffixTitles()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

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

### setAddresses(IfcCollection&lt;IfcAddress4&gt;) {#setaddresses}

```java
public final void setAddresses(IfcCollection<IfcAddress4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcAddress4> |  |

### setFamilyName(IfcLabel4) {#setfamilyname}

```java
public final void setFamilyName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setGivenName(IfcLabel4) {#setgivenname}

```java
public final void setGivenName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setIdentification(IfcIdentifier4) {#setidentification}

```java
public final void setIdentification(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

### setMiddleNames(IfcCollection&lt;IfcLabel4&gt;) {#setmiddlenames}

```java
public final void setMiddleNames(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

### setPrefixTitles(IfcCollection&lt;IfcLabel4&gt;) {#setprefixtitles}

```java
public final void setPrefixTitles(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

### setRoles(IfcCollection&lt;IfcActorRole4&gt;) {#setroles}

```java
public final void setRoles(IfcCollection<IfcActorRole4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcActorRole4> |  |

### setSuffixTitles(IfcCollection&lt;IfcLabel4&gt;) {#setsuffixtitles}

```java
public final void setSuffixTitles(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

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

