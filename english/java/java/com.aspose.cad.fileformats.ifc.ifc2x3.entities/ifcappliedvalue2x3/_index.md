---
title: "IfcAppliedValue2X3 Class"
linktitle: "IfcAppliedValue2X3"
articleTitle: "IfcAppliedValue2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcAppliedValue2X3 class. IfcAppliedValue"
type: docs
weight: 230
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcappliedvalue2x3/"
keywords: "IfcAppliedValue2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcAppliedValue2X3 class

IfcAppliedValue

```java
public abstract class IfcAppliedValue2X3 extends IfcEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcAppliedValue2X3](#constructor)() | Initializes a new instance of the IfcAppliedValue2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicableDate](#getapplicabledate)() |  |
| [getAppliedValue](#getappliedvalue)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFixedUntilDate](#getfixeduntildate)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getName](#getname)() |  |
| [getUnitBasis](#getunitbasis)() |  |
| [getValueOfComponents](#getvalueofcomponents)() |  |
| [getValuesReferenced](#getvaluesreferenced)() |  |
| [hashCode](#hashcode)() |  |
| [isComponentIn](#iscomponentin)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setApplicableDate](#setapplicabledate)(IfcDateTimeSelect2X3) |  |
| [setAppliedValue](#setappliedvalue)(IfcAppliedValueSelect2X3) |  |
| [setDescription](#setdescription)(IfcText2X3) |  |
| [setFixedUntilDate](#setfixeduntildate)(IfcDateTimeSelect2X3) |  |
| [setName](#setname)(IfcLabel2X3) |  |
| [setUnitBasis](#setunitbasis)(IfcMeasureWithUnit2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcAppliedValue2X3() {#constructor}

Initializes a new instance of the IfcAppliedValue2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicableDate() {#getapplicabledate}

```java
public final IfcDateTimeSelect2X3 getApplicableDate()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getAppliedValue() {#getappliedvalue}

```java
public final IfcAppliedValueSelect2X3 getAppliedValue()
```

**Returns:** [IfcAppliedValueSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcappliedvalueselect2x3/)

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

### getFixedUntilDate() {#getfixeduntildate}

```java
public final IfcDateTimeSelect2X3 getFixedUntilDate()
```

**Returns:** [IfcDateTimeSelect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcdatetimeselect2x3/)

### getName() {#getname}

```java
public final IfcLabel2X3 getName()
```

**Returns:** [IfcLabel2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclabel2x3/)

### getUnitBasis() {#getunitbasis}

```java
public final IfcMeasureWithUnit2X3 getUnitBasis()
```

**Returns:** [IfcMeasureWithUnit2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcmeasurewithunit2x3/)

### getValueOfComponents() {#getvalueofcomponents}

```java
public final IfcCollection<IfcAppliedValueRelationship2X3> getValueOfComponents()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAppliedValueRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcappliedvaluerelationship2x3/)>

### getValuesReferenced() {#getvaluesreferenced}

```java
public final IfcCollection<IfcReferencesValueDocument2X3> getValuesReferenced()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcReferencesValueDocument2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcreferencesvaluedocument2x3/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isComponentIn() {#iscomponentin}

```java
public final IfcCollection<IfcAppliedValueRelationship2X3> isComponentIn()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAppliedValueRelationship2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcappliedvaluerelationship2x3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setApplicableDate(IfcDateTimeSelect2X3) {#setapplicabledate}

```java
public final void setApplicableDate(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setAppliedValue(IfcAppliedValueSelect2X3) {#setappliedvalue}

```java
public final void setAppliedValue(IfcAppliedValueSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcAppliedValueSelect2X3 |  |

### setDescription(IfcText2X3) {#setdescription}

```java
public final void setDescription(IfcText2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcText2X3 |  |

### setFixedUntilDate(IfcDateTimeSelect2X3) {#setfixeduntildate}

```java
public final void setFixedUntilDate(IfcDateTimeSelect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDateTimeSelect2X3 |  |

### setName(IfcLabel2X3) {#setname}

```java
public final void setName(IfcLabel2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLabel2X3 |  |

### setUnitBasis(IfcMeasureWithUnit2X3) {#setunitbasis}

```java
public final void setUnitBasis(IfcMeasureWithUnit2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcMeasureWithUnit2X3 |  |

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

