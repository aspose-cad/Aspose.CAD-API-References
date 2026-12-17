---
title: "IfcComplexProperty4 Class"
linktitle: "IfcComplexProperty4"
articleTitle: "IfcComplexProperty4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcComplexProperty4 class. IfcComplexProperty"
type: docs
weight: 1100
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifccomplexproperty4/"
keywords: "IfcComplexProperty4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcComplexProperty4 class

IfcComplexProperty

```java
public class IfcComplexProperty4 extends IfcProperty4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcComplexProperty4](#constructor)() | Initializes a new instance of the IfcComplexProperty4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getname)() |  |
| [getPartOfComplex](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getpartofcomplex)() |  |
| [getPartOfPset](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getpartofpset)() |  |
| [getPropertyDependsOn](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getpropertydependson)() |  |
| [getPropertyForDependance](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#getpropertyfordependance)() |  |
| [getUsageName](#getusagename)() |  |
| [hasApprovals](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#hasapprovals)() |  |
| [hasConstraints](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#hasconstraints)() |  |
| [hasExternalReferences](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertyabstraction4/#hasexternalreferences)() |  |
| [hasProperties](#hasproperties)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#setdescription)(IfcText4) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/#setname)(IfcIdentifier4) |  |
| [setProperties](#setproperties)(IfcCollection&lt;IfcProperty4&gt;) |  |
| [setUsageName](#setusagename)(IfcIdentifier4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcComplexProperty4() {#constructor}

Initializes a new instance of the IfcComplexProperty4 class.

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

### getUsageName() {#getusagename}

```java
public final IfcIdentifier4 getUsageName()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### hasProperties() {#hasproperties}

```java
public final IfcCollection<IfcProperty4> hasProperties()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcProperty4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/)>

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

### setProperties(IfcCollection&lt;IfcProperty4&gt;) {#setproperties}

```java
public final void setProperties(IfcCollection<IfcProperty4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcProperty4> |  |

### setUsageName(IfcIdentifier4) {#setusagename}

```java
public final void setUsageName(IfcIdentifier4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4 |  |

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

* class [IfcProperty4](../ifcproperty4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

