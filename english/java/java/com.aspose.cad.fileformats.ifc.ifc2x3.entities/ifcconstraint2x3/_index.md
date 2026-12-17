---
title: "IfcConstraint2X3 Class"
linktitle: "IfcConstraint2X3"
articleTitle: "IfcConstraint2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcConstraint2X3 class. IfcConstraint"
type: docs
weight: 1080
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraint2x3/"
keywords: "IfcConstraint2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcConstraint2X3 class

IfcConstraint

```java
public abstract class IfcConstraint2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcConstraint2X3](#constructor)() | Initializes a new instance of the IfcConstraint2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAggregates](#getaggregates)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClassifiedAs](#getclassifiedas)() |  |
| [getConstraintGrade](#getconstraintgrade)() |  |
| [getConstraintSource](#getconstraintsource)() |  |
| [getCreatingActor](#getcreatingactor)() |  |
| [getCreationTime](#getcreationtime)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getPropertiesForConstraint](#getpropertiesforconstraint)() |  |
| [getRelatesConstraints](#getrelatesconstraints)() |  |
| [getUserDefinedGrade](#getuserdefinedgrade)() |  |
| [hashCode](#hashcode)() |  |
| [isAggregatedIn](#isaggregatedin)() |  |
| [isRelatedWith](#isrelatedwith)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setConstraintGrade](#setconstraintgrade)(IfcConstraintEnum2X3) |  |
| [setConstraintSource](#setconstraintsource)(IfcLabel2X3) |  |
| [setCreatingActor](#setcreatingactor)(IfcActorSelect2X3) |  |
| [setCreationTime](#setcreationtime)(IfcDateTimeSelect2X3) |  |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setName](#setname)(IfcLabel2X3) |  |
| [setUserDefinedGrade](#setuserdefinedgrade)(IfcLabel2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcConstraint2X3() {#constructor}

Initializes a new instance of the IfcConstraint2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAggregates() {#getaggregates}

```java
public final IfcCollection<IfcConstraintAggregationRelationship2X3> getAggregates()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcConstraintAggregationRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraintaggregationrelationship2x3/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClassifiedAs() {#getclassifiedas}

```java
public final IfcCollection<IfcConstraintClassificationRelationship2X3> getClassifiedAs()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcConstraintClassificationRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraintclassificationrelationship2x3/)>

### getConstraintGrade() {#getconstraintgrade}

```java
public final IfcConstraintEnum2X3 getConstraintGrade()
```

**Returns:** [IfcConstraintEnum2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcconstraintenum2x3/)

### getConstraintSource() {#getconstraintsource}

```java
public final IfcLabel2X3 getConstraintSource()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getCreatingActor() {#getcreatingactor}

```java
public final IfcActorSelect2X3 getCreatingActor()
```

**Returns:** [IfcActorSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcactorselect2x3/)

### getCreationTime() {#getcreationtime}

```java
public final IfcDateTimeSelect2X3 getCreationTime()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getDescription() {#getdescription}

```java
public final IfcText2X3 getDescription()
```

**Returns:** [IfcText2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifctext2x3/)

### getName() {#getname}

```java
public final IfcLabel2X3 getName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getPropertiesForConstraint() {#getpropertiesforconstraint}

```java
public final IfcCollection<IfcPropertyConstraintRelationship2X3> getPropertiesForConstraint()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPropertyConstraintRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpropertyconstraintrelationship2x3/)>

### getRelatesConstraints() {#getrelatesconstraints}

```java
public final IfcCollection<IfcConstraintRelationship2X3> getRelatesConstraints()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcConstraintRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraintrelationship2x3/)>

### getUserDefinedGrade() {#getuserdefinedgrade}

```java
public final IfcLabel2X3 getUserDefinedGrade()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAggregatedIn() {#isaggregatedin}

```java
public final IfcCollection<IfcConstraintAggregationRelationship2X3> isAggregatedIn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcConstraintAggregationRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraintaggregationrelationship2x3/)>

### isRelatedWith() {#isrelatedwith}

```java
public final IfcCollection<IfcConstraintRelationship2X3> isRelatedWith()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcConstraintRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcconstraintrelationship2x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setConstraintGrade(IfcConstraintEnum2X3) {#setconstraintgrade}

```java
public final void setConstraintGrade(IfcConstraintEnum2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcConstraintEnum2X3 |  |

### setConstraintSource(IfcLabel2X3) {#setconstraintsource}

```java
public final void setConstraintSource(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setCreatingActor(IfcActorSelect2X3) {#setcreatingactor}

```java
public final void setCreatingActor(IfcActorSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcActorSelect2X3 |  |

### setCreationTime(IfcDateTimeSelect2X3) {#setcreationtime}

```java
public final void setCreationTime(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setName(IfcLabel2X3) {#setname}

```java
public final void setName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setUserDefinedGrade(IfcLabel2X3) {#setuserdefinedgrade}

```java
public final void setUserDefinedGrade(IfcLabel2X3 value)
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

