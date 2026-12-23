---
title: "LineCap Class"
linktitle: "LineCap"
articleTitle: "LineCap"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.LineCap class."
type: docs
weight: 1280
url: "/java/com.aspose.cad.fileformats.cgm.commands/linecap/"
keywords: "LineCap, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LineCap class



```java
public class LineCap extends CapCommand
```

## Constructors

| Name | Description |
| --- | --- |
| [LineCap](#constructor)(CgmFile) | Initializes a new instance of the LineCap class. |
| [LineCap](#constructor_1)(CgmFile, int, int) | Initializes a new instance of the LineCap class. |
| [LineCap](#constructor_2)() | Initializes a new instance of the LineCap class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [equals](#equals_2)(Object) |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getClass](#getclass_2)() |  |
| [getDashIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#getdashindicator)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getLineIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#getlineindicator)() |  |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [hashCode](#hashcode_2)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notify](#notify_2)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [notifyAll](#notifyall_2)() |  |
| [readFromBinary](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setDashIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#setdashindicator)(int) |  |
| [setLineIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#setlineindicator)(int) |  |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [toString](#tostring_2)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |
| [wait](#wait_6)() |  |
| [wait](#wait_7)(long) |  |
| [wait](#wait_8)(long, int) |  |
| [writeAsBinary](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Fields

| Name | Description |
| --- | --- |
| static AnchorMask | Specifies a custom line cap. |
| static ArrowAnchor | Specifies an arrow-shaped anchor cap. |
| static Custom | Specifies a mask used to check whether a line cap is an anchor cap. |
| static DiamondAnchor | Specifies a diamond anchor cap. |
| static FLAT | The flat. The length of the line is the approximate distance on the curve between the two intersections of the flat lines ending the line and the contour of the shape. Lines with a length greater than 0 are drawn, and degenerate lines with a length of 0 are not drawn. |
| static Flat | Specifies a flat line cap. |
| static NoAnchor | Specifies no anchor. |
| static ROUND | The round. The length of the line is the approximate distance on the curve between the two contour intersection points, that is, the intersection of the flat line ending the line (without the round caps attached) and the contour of the shape. The caps are drawn as half-circles attached to the ends of the line. The boundaries of the round caps are not distorted to follow the contour, but are transformed using the effective render transform. Degenerate line with a length of 0 are drawn as circles. |
| static Round | Specifies a round line cap. |
| static RoundAnchor | Specifies a round anchor cap. |
| static SQUARE | The square. The length of the line is the approximate distance on the curve between the two contour intersection points, that is, the intersection of the flat line ending the line (without the square caps attached) and the contour of the shape. The caps are drawn as half-squares attached to the ends of the line. The boundaries of the square caps are not curved to follow the contour, but are transformed using the effective render transform. Degenerate lines with a length of 0 are drawn as squares. If a line with a length of 0 appears at, or very near to, a join in a path then differences in rendering resolution and in precision in the calculation of coordinates may lead to differing orientation of the line caps between consumers. |
| static Square | Specifies a square line cap. |
| static SquareAnchor | Specifies a square anchor line cap. |
| static TRIANGLE | The triangle. The length of the Line is the approximate distance on the curve between the two contour intersection points, that is, the intersection of the flat line ending the Line (without the triangular caps attached) and the contour of the shape. The caps are drawn as triangles attached with their base to the ends of the Line. The boundaries of the triangular caps are not distorted to follow the contour, but are transformed using the effective render transform. The height of the triangles is half of the stroke width. Degenerate Lines with a length of 0 are drawn as diamonds. If a line with a length of 0 appears at, or very near to, a join in a path then differences in rendering resolution and in precision in the calculation of coordinates may lead to differing orientation of the line caps between consumers. |
| static Triangle | Specifies a triangular line cap. |

### LineCap(CgmFile) {#constructor}

Initializes a new instance of the LineCap class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### LineCap(CgmFile, int, int) {#constructor_1}

Initializes a new instance of the LineCap class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| lineIndicator | int |  |
| dashIndicator | int |  |

### LineCap() {#constructor_2}

Initializes a new instance of the LineCap class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_2}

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

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_2}

```java
public final Class getClass()
```

**Returns:** Class

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_2}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notify() {#notify_2}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_2}

```java
public final void notifyAll()
```

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_2}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### wait() {#wait_6}

```java
public final void wait()
```

### wait(long) {#wait_7}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_8}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [CapCommand](../capcommand/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

