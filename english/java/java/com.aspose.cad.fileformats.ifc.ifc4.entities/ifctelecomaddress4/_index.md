---
title: "IfcTelecomAddress4 Class"
linktitle: "IfcTelecomAddress4"
articleTitle: "IfcTelecomAddress4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcTelecomAddress4 class. IfcTelecomAddress"
type: docs
weight: 7050
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifctelecomaddress4/"
keywords: "IfcTelecomAddress4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcTelecomAddress4 class

IfcTelecomAddress

```java
public class IfcTelecomAddress4 extends IfcAddress4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcTelecomAddress4](#constructor)() | Initializes a new instance of the IfcTelecomAddress4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#getdescription)() |  |
| [getElectronicMailAddresses](#getelectronicmailaddresses)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFacsimileNumbers](#getfacsimilenumbers)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMessagingIDs](#getmessagingids)() |  |
| [getOfOrganization](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#getoforganization)() |  |
| [getOfPerson](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#getofperson)() |  |
| [getPagerNumber](#getpagernumber)() |  |
| [getPurpose](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#getpurpose)() |  |
| [getTelephoneNumbers](#gettelephonenumbers)() |  |
| [getUserDefinedPurpose](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#getuserdefinedpurpose)() |  |
| [getWWWHomePageURL](#getwwwhomepageurl)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#setdescription)(IfcText4) |  |
| [setElectronicMailAddresses](#setelectronicmailaddresses)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [setFacsimileNumbers](#setfacsimilenumbers)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [setMessagingIDs](#setmessagingids)(IfcCollection&lt;IfcURIReference4&gt;) |  |
| [setPagerNumber](#setpagernumber)(IfcLabel4) |  |
| [setPurpose](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#setpurpose)(IfcAddressTypeEnum4) |  |
| [setTelephoneNumbers](#settelephonenumbers)(IfcCollection&lt;IfcLabel4&gt;) |  |
| [setUserDefinedPurpose](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/#setuserdefinedpurpose)(IfcLabel4) |  |
| [setWWWHomePageURL](#setwwwhomepageurl)(IfcURIReference4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcTelecomAddress4() {#constructor}

Initializes a new instance of the IfcTelecomAddress4 class.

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

### getElectronicMailAddresses() {#getelectronicmailaddresses}

```java
public final IfcCollection<IfcLabel4> getElectronicMailAddresses()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

### getFacsimileNumbers() {#getfacsimilenumbers}

```java
public final IfcCollection<IfcLabel4> getFacsimileNumbers()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

### getMessagingIDs() {#getmessagingids}

```java
public final IfcCollection<IfcURIReference4> getMessagingIDs()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcURIReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcurireference4/)>

### getPagerNumber() {#getpagernumber}

```java
public final IfcLabel4 getPagerNumber()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getTelephoneNumbers() {#gettelephonenumbers}

```java
public final IfcCollection<IfcLabel4> getTelephoneNumbers()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)>

### getWWWHomePageURL() {#getwwwhomepageurl}

```java
public final IfcURIReference4 getWWWHomePageURL()
```

**Returns:** [IfcURIReference4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcurireference4/)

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

### setElectronicMailAddresses(IfcCollection&lt;IfcLabel4&gt;) {#setelectronicmailaddresses}

```java
public final void setElectronicMailAddresses(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

### setFacsimileNumbers(IfcCollection&lt;IfcLabel4&gt;) {#setfacsimilenumbers}

```java
public final void setFacsimileNumbers(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

### setMessagingIDs(IfcCollection&lt;IfcURIReference4&gt;) {#setmessagingids}

```java
public final void setMessagingIDs(IfcCollection<IfcURIReference4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcURIReference4> |  |

### setPagerNumber(IfcLabel4) {#setpagernumber}

```java
public final void setPagerNumber(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setTelephoneNumbers(IfcCollection&lt;IfcLabel4&gt;) {#settelephonenumbers}

```java
public final void setTelephoneNumbers(IfcCollection<IfcLabel4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcLabel4> |  |

### setWWWHomePageURL(IfcURIReference4) {#setwwwhomepageurl}

```java
public final void setWWWHomePageURL(IfcURIReference4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcURIReference4 |  |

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

* class [IfcAddress4](../ifcaddress4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

