---
title: "IfcProperty4X3 Class"
linktitle: "IfcProperty4X3"
articleTitle: "IfcProperty4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcProperty4X3 class. IfcProperty"
type: docs
weight: 5300
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcproperty4x3/"
keywords: "IfcProperty4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcProperty4X3 class

IfcProperty

```java
public abstract class IfcProperty4X3 extends IfcPropertyAbstraction4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcProperty4X3](#constructor)() | Initializes a new instance of the IfcProperty4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getPartOfComplex](#getpartofcomplex)() |  |
| [getPartOfPset](#getpartofpset)() |  |
| [getPropertyDependsOn](#getpropertydependson)() |  |
| [getPropertyForDependance](#getpropertyfordependance)() |  |
| [getSpecification](#getspecification)() |  |
| [hasApprovals](#hasapprovals)() |  |
| [hasConstraints](#hasconstraints)() |  |
| [hasExternalReferences](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertyabstraction4x3/#hasexternalreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setName](#setname)(IfcIdentifier4X3) |  |
| [setSpecification](#setspecification)(IfcText4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcProperty4X3() {#constructor}

Initializes a new instance of the IfcProperty4X3 class.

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

### getName() {#getname}

```java
public final IfcIdentifier4X3 getName()
```

**Returns:** [IfcIdentifier4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcidentifier4x3/)

### getPartOfComplex() {#getpartofcomplex}

```java
public final IfcCollection<IfcComplexProperty4X3> getPartOfComplex()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcComplexProperty4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccomplexproperty4x3/)>

### getPartOfPset() {#getpartofpset}

```java
public final IfcCollection<IfcPropertySet4X3> getPartOfPset()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertySet4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertyset4x3/)>

### getPropertyDependsOn() {#getpropertydependson}

```java
public final IfcCollection<IfcPropertyDependencyRelationship4X3> getPropertyDependsOn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyDependencyRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydependencyrelationship4x3/)>

### getPropertyForDependance() {#getpropertyfordependance}

```java
public final IfcCollection<IfcPropertyDependencyRelationship4X3> getPropertyForDependance()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyDependencyRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcpropertydependencyrelationship4x3/)>

### getSpecification() {#getspecification}

```java
public final IfcText4X3 getSpecification()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### hasApprovals() {#hasapprovals}

```java
public final IfcCollection<IfcResourceApprovalRelationship4X3> hasApprovals()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceApprovalRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcresourceapprovalrelationship4x3/)>

### hasConstraints() {#hasconstraints}

```java
public final IfcCollection<IfcResourceConstraintRelationship4X3> hasConstraints()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceConstraintRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcresourceconstraintrelationship4x3/)>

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

### setName(IfcIdentifier4X3) {#setname}

```java
public final void setName(IfcIdentifier4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcIdentifier4X3 |  |

### setSpecification(IfcText4X3) {#setspecification}

```java
public final void setSpecification(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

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

* class [IfcPropertyAbstraction4X3](../ifcpropertyabstraction4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

