---
title: "IfcAddress2X3 Class"
linktitle: "IfcAddress2X3"
articleTitle: "IfcAddress2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcAddress2X3 class. IfcAddress"
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcaddress2x3/"
keywords: "IfcAddress2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcAddress2X3 class

IfcAddress

```java
public abstract class IfcAddress2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcAddress2X3](#constructor)() | Initializes a new instance of the IfcAddress2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getOfOrganization](#getoforganization)() |  |
| [getOfPerson](#getofperson)() |  |
| [getPurpose](#getpurpose)() |  |
| [getUserDefinedPurpose](#getuserdefinedpurpose)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setPurpose](#setpurpose)(IfcAddressTypeEnum2X3) |  |
| [setUserDefinedPurpose](#setuserdefinedpurpose)(IfcLabel2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcAddress2X3() {#constructor}

Initializes a new instance of the IfcAddress2X3 class.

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
public final IfcText2X3 getDescription()
```

**Returns:** [IfcText2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctext2x3/)

### getOfOrganization() {#getoforganization}

```java
public final IfcCollection<IfcOrganization2X3> getOfOrganization()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcOrganization2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcorganization2x3/)>

### getOfPerson() {#getofperson}

```java
public final IfcCollection<IfcPerson2X3> getOfPerson()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPerson2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcperson2x3/)>

### getPurpose() {#getpurpose}

```java
public final IfcAddressTypeEnum2X3 getPurpose()
```

**Returns:** [IfcAddressTypeEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcaddresstypeenum2x3/)

### getUserDefinedPurpose() {#getuserdefinedpurpose}

```java
public final IfcLabel2X3 getUserDefinedPurpose()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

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

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setPurpose(IfcAddressTypeEnum2X3) {#setpurpose}

```java
public final void setPurpose(IfcAddressTypeEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAddressTypeEnum2X3 |  |

### setUserDefinedPurpose(IfcLabel2X3) {#setuserdefinedpurpose}

```java
public final void setUserDefinedPurpose(IfcLabel2X3 value)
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

