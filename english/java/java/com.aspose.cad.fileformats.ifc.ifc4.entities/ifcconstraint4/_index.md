---
title: "IfcConstraint4 Class"
linktitle: "IfcConstraint4"
articleTitle: "IfcConstraint4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcConstraint4 class. IfcConstraint"
type: docs
weight: 1280
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcconstraint4/"
keywords: "IfcConstraint4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcConstraint4 class

IfcConstraint

```java
public abstract class IfcConstraint4 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcConstraint4](#constructor)() | Initializes a new instance of the IfcConstraint4 class. |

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
| [setConstraintGrade](#setconstraintgrade)(IfcConstraintEnum4) |  |
| [setConstraintSource](#setconstraintsource)(IfcLabel4) |  |
| [setCreatingActor](#setcreatingactor)(IfcActorSelect4) |  |
| [setCreationTime](#setcreationtime)(IfcDateTime4) |  |
| [setDescription](#setdescription)(IfcText4) |  |
| [setName](#setname)(IfcLabel4) |  |
| [setUserDefinedGrade](#setuserdefinedgrade)(IfcLabel4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcConstraint4() {#constructor}

Initializes a new instance of the IfcConstraint4 class.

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
public final IfcConstraintEnum4 getConstraintGrade()
```

**Returns:** [IfcConstraintEnum4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcconstraintenum4/)

### getConstraintSource() {#getconstraintsource}

```java
public final IfcLabel4 getConstraintSource()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getCreatingActor() {#getcreatingactor}

```java
public final IfcActorSelect4 getCreatingActor()
```

**Returns:** [IfcActorSelect4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcactorselect4/)

### getCreationTime() {#getcreationtime}

```java
public final IfcDateTime4 getCreationTime()
```

**Returns:** [IfcDateTime4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcdatetime4/)

### getDescription() {#getdescription}

```java
public final IfcText4 getDescription()
```

**Returns:** [IfcText4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifctext4/)

### getName() {#getname}

```java
public final IfcLabel4 getName()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### getPropertiesForConstraint() {#getpropertiesforconstraint}

```java
public final IfcCollection<IfcResourceConstraintRelationship4> getPropertiesForConstraint()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcResourceConstraintRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcresourceconstraintrelationship4/)>

### getUserDefinedGrade() {#getuserdefinedgrade}

```java
public final IfcLabel4 getUserDefinedGrade()
```

**Returns:** [IfcLabel4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclabel4/)

### hasExternalReferences() {#hasexternalreferences}

```java
public final IfcCollection<IfcExternalReferenceRelationship4> hasExternalReferences()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcExternalReferenceRelationship4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcexternalreferencerelationship4/)>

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

### setConstraintGrade(IfcConstraintEnum4) {#setconstraintgrade}

```java
public final void setConstraintGrade(IfcConstraintEnum4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcConstraintEnum4 |  |

### setConstraintSource(IfcLabel4) {#setconstraintsource}

```java
public final void setConstraintSource(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setCreatingActor(IfcActorSelect4) {#setcreatingactor}

```java
public final void setCreatingActor(IfcActorSelect4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect4 |  |

### setCreationTime(IfcDateTime4) {#setcreationtime}

```java
public final void setCreationTime(IfcDateTime4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTime4 |  |

### setDescription(IfcText4) {#setdescription}

```java
public final void setDescription(IfcText4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText4 |  |

### setName(IfcLabel4) {#setname}

```java
public final void setName(IfcLabel4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel4 |  |

### setUserDefinedGrade(IfcLabel4) {#setuserdefinedgrade}

```java
public final void setUserDefinedGrade(IfcLabel4 value)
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

