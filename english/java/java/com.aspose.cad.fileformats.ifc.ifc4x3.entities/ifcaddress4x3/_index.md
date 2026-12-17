---
title: "IfcAddress4X3 Class"
linktitle: "IfcAddress4X3"
articleTitle: "IfcAddress4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcAddress4X3 class. IfcAddress"
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcaddress4x3/"
keywords: "IfcAddress4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcAddress4X3 class

IfcAddress

```java
public abstract class IfcAddress4X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcAddress4X3](#constructor)() | Initializes a new instance of the IfcAddress4X3 class. |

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
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setPurpose](#setpurpose)(IfcAddressTypeEnum4X3) |  |
| [setUserDefinedPurpose](#setuserdefinedpurpose)(IfcLabel4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcAddress4X3() {#constructor}

Initializes a new instance of the IfcAddress4X3 class.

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
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getOfOrganization() {#getoforganization}

```java
public final IfcCollection<IfcOrganization4X3> getOfOrganization()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcOrganization4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcorganization4x3/)>

### getOfPerson() {#getofperson}

```java
public final IfcCollection<IfcPerson4X3> getOfPerson()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPerson4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcperson4x3/)>

### getPurpose() {#getpurpose}

```java
public final IfcAddressTypeEnum4X3 getPurpose()
```

**Returns:** [IfcAddressTypeEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcaddresstypeenum4x3/)

### getUserDefinedPurpose() {#getuserdefinedpurpose}

```java
public final IfcLabel4X3 getUserDefinedPurpose()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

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

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setPurpose(IfcAddressTypeEnum4X3) {#setpurpose}

```java
public final void setPurpose(IfcAddressTypeEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAddressTypeEnum4X3 |  |

### setUserDefinedPurpose(IfcLabel4X3) {#setuserdefinedpurpose}

```java
public final void setUserDefinedPurpose(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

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
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

