---
title: "NonUniformBSpline Class"
linktitle: "NonUniformBSpline"
articleTitle: "NonUniformBSpline"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.NonUniformBSpline class. Class=4, ElementId=24"
type: docs
weight: 1580
url: "/java/com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/"
keywords: "NonUniformBSpline, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NonUniformBSpline class

Class=4, ElementId=24

```java
public class NonUniformBSpline extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [NonUniformBSpline](#constructor)(CgmFile) | Initializes a new instance of the NonUniformBSpline class. |
| [NonUniformBSpline](#constructor_1)(CommandConstructorArguments) | Initializes a new instance of the NonUniformBSpline class. |
| [NonUniformBSpline](#constructor_2)(CgmFile, int, IGenericEnumerable&lt;CgmPoint&gt;, IGenericEnumerable&lt;Double&gt;, double, double) | Initializes a new instance of the NonUniformBSpline class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndValue](#getendvalue)() |  |
| [getKnots](#getknots)() |  |
| [getPoints](#getpoints)() |  |
| [getSplineOrder](#getsplineorder)() |  |
| [getStartValue](#getstartvalue)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setEndValue](#setendvalue)(double) |  |
| [setKnots](#setknots)(List&lt;Double&gt;) |  |
| [setPoints](#setpoints)(List&lt;CgmPoint&gt;) |  |
| [setSplineOrder](#setsplineorder)(int) |  |
| [setStartValue](#setstartvalue)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### NonUniformBSpline(CgmFile) {#constructor}

Initializes a new instance of the NonUniformBSpline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### NonUniformBSpline(CommandConstructorArguments) {#constructor_1}

Initializes a new instance of the NonUniformBSpline class.

| Parameter | Type | Description |
| --- | --- | --- |
| args | CommandConstructorArguments |  |

### NonUniformBSpline(CgmFile, int, IGenericEnumerable&lt;CgmPoint&gt;, IGenericEnumerable&lt;Double&gt;, double, double) {#constructor_2}

Initializes a new instance of the NonUniformBSpline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| splineOrder | int |  |
| points | IGenericEnumerable<CgmPoint> |  |
| knots | IGenericEnumerable<Double> |  |
| start | double |  |
| end | double |  |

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

### getEndValue() {#getendvalue}

```java
public final double getEndValue()
```

**Returns:** double

### getKnots() {#getknots}

```java
public final List<Double> getKnots()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

### getPoints() {#getpoints}

```java
public final List<CgmPoint> getPoints()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)>

### getSplineOrder() {#getsplineorder}

```java
public final int getSplineOrder()
```

**Returns:** int

### getStartValue() {#getstartvalue}

```java
public final double getStartValue()
```

**Returns:** double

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

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### setEndValue(double) {#setendvalue}

```java
public final void setEndValue(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setKnots(List&lt;Double&gt;) {#setknots}

```java
public final void setKnots(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> |  |

### setPoints(List&lt;CgmPoint&gt;) {#setpoints}

```java
public final void setPoints(List<CgmPoint> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CgmPoint> |  |

### setSplineOrder(int) {#setsplineorder}

```java
public final void setSplineOrder(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setStartValue(double) {#setstartvalue}

```java
public final void setStartValue(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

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

### writeAsBinary(IBinaryWriter) {#writeasbinary}

Writes/exports the command as binary mode

```java
public void writeAsBinary(IBinaryWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IBinaryWriter | The writer to write the binary content to. |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

