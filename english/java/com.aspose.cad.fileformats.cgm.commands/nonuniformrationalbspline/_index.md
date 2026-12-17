---
title: "NonUniformRationalBSpline Class"
linktitle: "NonUniformRationalBSpline"
articleTitle: "NonUniformRationalBSpline"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.NonUniformRationalBSpline class. Class=4, ElementId=25"
type: docs
weight: 1590
url: "/java/com.aspose.cad.fileformats.cgm.commands/nonuniformrationalbspline/"
keywords: "NonUniformRationalBSpline, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NonUniformRationalBSpline class

Class=4, ElementId=25

```java
public class NonUniformRationalBSpline extends NonUniformBSpline
```

## Constructors

| Name | Description |
| --- | --- |
| [NonUniformRationalBSpline](#constructor)(CgmFile) | Initializes a new instance of the NonUniformRationalBSpline class. |
| [NonUniformRationalBSpline](#constructor_1)(CgmFile, int, IGenericEnumerable&lt;CgmPoint&gt;, IGenericEnumerable&lt;Double&gt;, double, double, IGenericEnumerable&lt;Double&gt;) | Initializes a new instance of the NonUniformRationalBSpline class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndValue](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#getendvalue)() |  |
| [getKnots](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#getknots)() |  |
| [getPoints](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#getpoints)() |  |
| [getSplineOrder](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#getsplineorder)() |  |
| [getStartValue](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#getstartvalue)() |  |
| [getWeights](#getweights)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setEndValue](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#setendvalue)(double) |  |
| [setKnots](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#setknots)(List&lt;Double&gt;) |  |
| [setPoints](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#setpoints)(List&lt;CgmPoint&gt;) |  |
| [setSplineOrder](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#setsplineorder)(int) |  |
| [setStartValue](../../com.aspose.cad.fileformats.cgm.commands/nonuniformbspline/#setstartvalue)(double) |  |
| [setWeights](#setweights)(List&lt;Double&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### NonUniformRationalBSpline(CgmFile) {#constructor}

Initializes a new instance of the NonUniformRationalBSpline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### NonUniformRationalBSpline(CgmFile, int, IGenericEnumerable&lt;CgmPoint&gt;, IGenericEnumerable&lt;Double&gt;, double, double, IGenericEnumerable&lt;Double&gt;) {#constructor_1}

Initializes a new instance of the NonUniformRationalBSpline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| splineOrder | int |  |
| points | IGenericEnumerable<CgmPoint> |  |
| knots | IGenericEnumerable<Double> |  |
| start | double |  |
| end | double |  |
| weights | IGenericEnumerable<Double> |  |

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

### getWeights() {#getweights}

```java
public final List<Double> getWeights()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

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

### setWeights(List&lt;Double&gt;) {#setweights}

```java
public final void setWeights(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> |  |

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

* class [NonUniformBSpline](../nonuniformbspline/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

