---
title: "IfcConstraint4X3 Class"
linktitle: "IfcConstraint4X3"
articleTitle: "IfcConstraint4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcConstraint4X3 class. IfcConstraint"
type: docs
weight: 1450
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcconstraint4x3/"
keywords: "IfcConstraint4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcConstraint4X3 class

IfcConstraint

```java
public abstract class IfcConstraint4X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcConstraint4X3](#constructor)() | Initializes a new instance of the IfcConstraint4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getConstraintGrade](#getconstraintgrade)() |  |
| [getConstraintSource](#getconstraintsource)() |  |
| [getCreatingActor](#getcreatingactor)() |  |
| [getCreationTime](#getcreationtime)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getPropertiesForConstraint](#getpropertiesforconstraint)() |  |
| [getUserDefinedGrade](#getuserdefinedgrade)() |  |
| [hasExternalReferences](#hasexternalreferences)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setConstraintGrade](#setconstraintgrade)(IfcConstraintEnum4X3) |  |
| [setConstraintSource](#setconstraintsource)(IfcLabel4X3) |  |
| [setCreatingActor](#setcreatingactor)(IfcActorSelect4X3) |  |
| [setCreationTime](#setcreationtime)(IfcDateTime4X3) |  |
| [setDescription](#setdescription)(IfcText4X3) |  |
| [setName](#setname)(IfcLabel4X3) |  |
| [setUserDefinedGrade](#setuserdefinedgrade)(IfcLabel4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcConstraint4X3() {#constructor}

Initializes a new instance of the IfcConstraint4X3 class.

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

### getConstraintGrade() {#getconstraintgrade}

```java
public final IfcConstraintEnum4X3 getConstraintGrade()
```

**Returns:** [IfcConstraintEnum4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcconstraintenum4x3/)

### getConstraintSource() {#getconstraintsource}

```java
public final IfcLabel4X3 getConstraintSource()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getCreatingActor() {#getcreatingactor}

```java
public final IfcActorSelect4X3 getCreatingActor()
```

**Returns:** [IfcActorSelect4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcactorselect4x3/)

### getCreationTime() {#getcreationtime}

```java
public final IfcDateTime4X3 getCreationTime()
```

**Returns:** [IfcDateTime4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcdatetime4x3/)

### getDescription() {#getdescription}

```java
public final IfcText4X3 getDescription()
```

**Returns:** [IfcText4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifctext4x3/)

### getName() {#getname}

```java
public final IfcLabel4X3 getName()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### getPropertiesForConstraint() {#getpropertiesforconstraint}

```java
public final IfcCollection<IfcResourceConstraintRelationship4X3> getPropertiesForConstraint()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceConstraintRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcresourceconstraintrelationship4x3/)>

### getUserDefinedGrade() {#getuserdefinedgrade}

```java
public final IfcLabel4X3 getUserDefinedGrade()
```

**Returns:** [IfcLabel4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclabel4x3/)

### hasExternalReferences() {#hasexternalreferences}

```java
public final IfcCollection<IfcExternalReferenceRelationship4X3> hasExternalReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcExternalReferenceRelationship4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcexternalreferencerelationship4x3/)>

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

### setConstraintGrade(IfcConstraintEnum4X3) {#setconstraintgrade}

```java
public final void setConstraintGrade(IfcConstraintEnum4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcConstraintEnum4X3 |  |

### setConstraintSource(IfcLabel4X3) {#setconstraintsource}

```java
public final void setConstraintSource(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setCreatingActor(IfcActorSelect4X3) {#setcreatingactor}

```java
public final void setCreatingActor(IfcActorSelect4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4X3 |  |

### setCreationTime(IfcDateTime4X3) {#setcreationtime}

```java
public final void setCreationTime(IfcDateTime4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4X3 |  |

### setDescription(IfcText4X3) {#setdescription}

```java
public final void setDescription(IfcText4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4X3 |  |

### setName(IfcLabel4X3) {#setname}

```java
public final void setName(IfcLabel4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4X3 |  |

### setUserDefinedGrade(IfcLabel4X3) {#setuserdefinedgrade}

```java
public final void setUserDefinedGrade(IfcLabel4X3 value)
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

