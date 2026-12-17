---
title: "IfcAddress4 Class"
linktitle: "IfcAddress4"
articleTitle: "IfcAddress4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcAddress4 class. IfcAddress"
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcaddress4/"
keywords: "IfcAddress4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcAddress4 class

IfcAddress

```java
public abstract class IfcAddress4 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcAddress4](#constructor)() | Initializes a new instance of the IfcAddress4 class. |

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
| [setDescription](#setdescription)(IfcText4) |  |
| [setPurpose](#setpurpose)(IfcAddressTypeEnum4) |  |
| [setUserDefinedPurpose](#setuserdefinedpurpose)(IfcLabel4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcAddress4() {#constructor}

Initializes a new instance of the IfcAddress4 class.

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
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getOfOrganization() {#getoforganization}

```java
public final IfcCollection<IfcOrganization4> getOfOrganization()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcOrganization4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcorganization4/)>

### getOfPerson() {#getofperson}

```java
public final IfcCollection<IfcPerson4> getOfPerson()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPerson4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcperson4/)>

### getPurpose() {#getpurpose}

```java
public final IfcAddressTypeEnum4 getPurpose()
```

**Returns:** [IfcAddressTypeEnum4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcaddresstypeenum4/)

### getUserDefinedPurpose() {#getuserdefinedpurpose}

```java
public final IfcLabel4 getUserDefinedPurpose()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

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

### setDescription(IfcText4) {#setdescription}

```java
public final void setDescription(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setPurpose(IfcAddressTypeEnum4) {#setpurpose}

```java
public final void setPurpose(IfcAddressTypeEnum4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAddressTypeEnum4 |  |

### setUserDefinedPurpose(IfcLabel4) {#setuserdefinedpurpose}

```java
public final void setUserDefinedPurpose(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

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

