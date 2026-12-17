---
title: "IfcProperty4 Class"
linktitle: "IfcProperty4"
articleTitle: "IfcProperty4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcProperty4 class. IfcProperty"
type: docs
weight: 4650
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcproperty4/"
keywords: "IfcProperty4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcProperty4 class

IfcProperty

```java
public abstract class IfcProperty4 extends IfcPropertyAbstraction4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcProperty4](#constructor)() | Initializes a new instance of the IfcProperty4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getPartOfComplex](#getpartofcomplex)() |  |
| [getPartOfPset](#getpartofpset)() |  |
| [getPropertyDependsOn](#getpropertydependson)() |  |
| [getPropertyForDependance](#getpropertyfordependance)() |  |
| [hasApprovals](#hasapprovals)() |  |
| [hasConstraints](#hasconstraints)() |  |
| [hasExternalReferences](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertyabstraction4/#hasexternalreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setDescription](#setdescription)(IfcText4) |  |
| [setName](#setname)(IfcIdentifier4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcProperty4() {#constructor}

Initializes a new instance of the IfcProperty4 class.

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

### getName() {#getname}

```java
public final IfcIdentifier4 getName()
```

**Returns:** [IfcIdentifier4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcidentifier4/)

### getPartOfComplex() {#getpartofcomplex}

```java
public final IfcCollection<IfcComplexProperty4> getPartOfComplex()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcComplexProperty4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccomplexproperty4/)>

### getPartOfPset() {#getpartofpset}

```java
public final IfcCollection<IfcPropertySet4> getPartOfPset()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertySet4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertyset4/)>

### getPropertyDependsOn() {#getpropertydependson}

```java
public final IfcCollection<IfcPropertyDependencyRelationship4> getPropertyDependsOn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyDependencyRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertydependencyrelationship4/)>

### getPropertyForDependance() {#getpropertyfordependance}

```java
public final IfcCollection<IfcPropertyDependencyRelationship4> getPropertyForDependance()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyDependencyRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpropertydependencyrelationship4/)>

### hasApprovals() {#hasapprovals}

```java
public final IfcCollection<IfcResourceApprovalRelationship4> hasApprovals()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceApprovalRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcresourceapprovalrelationship4/)>

### hasConstraints() {#hasconstraints}

```java
public final IfcCollection<IfcResourceConstraintRelationship4> hasConstraints()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceConstraintRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcresourceconstraintrelationship4/)>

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

### setName(IfcIdentifier4) {#setname}

```java
public final void setName(IfcIdentifier4 value)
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

* class [IfcPropertyAbstraction4](../ifcpropertyabstraction4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

