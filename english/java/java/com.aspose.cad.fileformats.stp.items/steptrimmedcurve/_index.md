---
title: "StepTrimmedCurve Class"
linktitle: "StepTrimmedCurve"
articleTitle: "StepTrimmedCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepTrimmedCurve class. TrimmedCurve class for STP file."
type: docs
weight: 1080
url: "/java/com.aspose.cad.fileformats.stp.items/steptrimmedcurve/"
keywords: "StepTrimmedCurve, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepTrimmedCurve class

TrimmedCurve class for STP file.

```java
public class StepTrimmedCurve extends StepBoundedCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepTrimmedCurve](#constructor)() | Initializes a new instance of the StepTrimmedCurve class. |
| [StepTrimmedCurve](#constructor_1)(String, StepCurve, StepCartesianPoint, double, StepCartesianPoint, double, boolean, StepTrimmingPreference) | Initializes a new instance of the StepTrimmedCurve class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurve](#getcurve)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSenseAgreement](#getsenseagreement)() |  |
| [getTrim1Param](#gettrim1param)() |  |
| [getTrim1Point](#gettrim1point)() |  |
| [getTrim2Param](#gettrim2param)() |  |
| [getTrim2Point](#gettrim2point)() |  |
| [getTrimmingPreference](#gettrimmingpreference)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCurve](#setcurve)(StepCurve) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSenseAgreement](#setsenseagreement)(boolean) |  |
| [setTrim1Param](#settrim1param)(double) |  |
| [setTrim1Point](#settrim1point)(StepCartesianPoint) |  |
| [setTrim2Param](#settrim2param)(double) |  |
| [setTrim2Point](#settrim2point)(StepCartesianPoint) |  |
| [setTrimmingPreference](#settrimmingpreference)(StepTrimmingPreference) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepTrimmedCurve() {#constructor}

Initializes a new instance of the StepTrimmedCurve class.

### StepTrimmedCurve(String, StepCurve, StepCartesianPoint, double, StepCartesianPoint, double, boolean, StepTrimmingPreference) {#constructor_1}

Initializes a new instance of the StepTrimmedCurve class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| curve | StepCurve |  |
| trim1Point | StepCartesianPoint |  |
| trim1Param | double |  |
| trim2Point | StepCartesianPoint |  |
| trim2Param | double |  |
| senseAgreement | boolean |  |
| trimmingPreference | StepTrimmingPreference |  |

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

### getCurve() {#getcurve}

```java
public final StepCurve getCurve()
```

**Returns:** [StepCurve](../../../com.aspose.cad.fileformats.stp.items/stepcurve/)

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getSenseAgreement() {#getsenseagreement}

```java
public final boolean getSenseAgreement()
```

**Returns:** boolean

### getTrim1Param() {#gettrim1param}

```java
public final double getTrim1Param()
```

**Returns:** double

### getTrim1Point() {#gettrim1point}

```java
public final StepCartesianPoint getTrim1Point()
```

**Returns:** [StepCartesianPoint](../../../com.aspose.cad.fileformats.stp.items/stepcartesianpoint/)

### getTrim2Param() {#gettrim2param}

```java
public final double getTrim2Param()
```

**Returns:** double

### getTrim2Point() {#gettrim2point}

```java
public final StepCartesianPoint getTrim2Point()
```

**Returns:** [StepCartesianPoint](../../../com.aspose.cad.fileformats.stp.items/stepcartesianpoint/)

### getTrimmingPreference() {#gettrimmingpreference}

```java
public final StepTrimmingPreference getTrimmingPreference()
```

**Returns:** [StepTrimmingPreference](../../../com.aspose.cad.fileformats.stp.items/steptrimmingpreference/)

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

### setCurve(StepCurve) {#setcurve}

```java
public final void setCurve(StepCurve value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCurve |  |

### setSenseAgreement(boolean) {#setsenseagreement}

```java
public final void setSenseAgreement(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setTrim1Param(double) {#settrim1param}

```java
public final void setTrim1Param(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTrim1Point(StepCartesianPoint) {#settrim1point}

```java
public final void setTrim1Point(StepCartesianPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCartesianPoint |  |

### setTrim2Param(double) {#settrim2param}

```java
public final void setTrim2Param(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTrim2Point(StepCartesianPoint) {#settrim2point}

```java
public final void setTrim2Point(StepCartesianPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCartesianPoint |  |

### setTrimmingPreference(StepTrimmingPreference) {#settrimmingpreference}

```java
public final void setTrimmingPreference(StepTrimmingPreference value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepTrimmingPreference |  |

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

* class [StepBoundedCurve](../stepboundedcurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

