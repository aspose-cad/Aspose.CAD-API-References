---
title: "PolyBezier Class"
linktitle: "PolyBezier"
articleTitle: "PolyBezier"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.PolyBezier class. Class=4, ElementId=26"
type: docs
weight: 1680
url: "/java/com.aspose.cad.fileformats.cgm.commands/polybezier/"
keywords: "PolyBezier, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PolyBezier class

Class=4, ElementId=26

```java
public class PolyBezier extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [PolyBezier](#constructor)(CgmFile) | Initializes a new instance of the PolyBezier class. |
| [PolyBezier](#constructor_1)(CgmFile, int, IGenericEnumerable&lt;BezierCurve&gt;) | Initializes a new instance of the PolyBezier class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getContinuityIndicator](#getcontinuityindicator)() | 1: discontinuous, 2: continuous, >2: reserved for registered values |
| [getCurves](#getcurves)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setContinuityIndicator](#setcontinuityindicator)(int) | 1: discontinuous, 2: continuous, >2: reserved for registered values |
| [setCurves](#setcurves)(List&lt;BezierCurve&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### PolyBezier(CgmFile) {#constructor}

Initializes a new instance of the PolyBezier class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### PolyBezier(CgmFile, int, IGenericEnumerable&lt;BezierCurve&gt;) {#constructor_1}

Initializes a new instance of the PolyBezier class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| continuityIndicator | int |  |
| curves | IGenericEnumerable<BezierCurve> |  |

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

### getContinuityIndicator() {#getcontinuityindicator}

1: discontinuous, 2: continuous, >2: reserved for registered values

```java
public final int getContinuityIndicator()
```

**Returns:** 1: discontinuous, 2: continuous, >2: reserved for registered values.

### getCurves() {#getcurves}

```java
public final List<BezierCurve> getCurves()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[BezierCurve](../../../com.aspose.cad.fileformats.iges.drawables/beziercurve/)>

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

### setContinuityIndicator(int) {#setcontinuityindicator}

1: discontinuous, 2: continuous, >2: reserved for registered values

```java
public final void setContinuityIndicator(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | 1: discontinuous, 2: continuous, >2: reserved for registered values. |

### setCurves(List&lt;BezierCurve&gt;) {#setcurves}

```java
public final void setCurves(List<BezierCurve> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<BezierCurve> |  |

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

