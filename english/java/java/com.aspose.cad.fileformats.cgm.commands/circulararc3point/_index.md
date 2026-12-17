---
title: "CircularArc3Point Class"
linktitle: "CircularArc3Point"
articleTitle: "CircularArc3Point"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CircularArc3Point class. Class=4, ElementId=13"
type: docs
weight: 410
url: "/java/com.aspose.cad.fileformats.cgm.commands/circulararc3point/"
keywords: "CircularArc3Point, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CircularArc3Point class

Class=4, ElementId=13

```java
public class CircularArc3Point extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [CircularArc3Point](#constructor)(CgmFile) | Initializes a new instance of the CircularArc3Point class. |
| [CircularArc3Point](#constructor_1)(CgmFile, CgmPoint, CgmPoint, CgmPoint) | Initializes a new instance of the CircularArc3Point class. |
| [CircularArc3Point](#constructor_2)(CommandConstructorArguments) | Initializes a new instance of the CircularArc3Point class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getP1](#getp1)() |  |
| [getP2](#getp2)() |  |
| [getP3](#getp3)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setP1](#setp1)(CgmPoint) |  |
| [setP2](#setp2)(CgmPoint) |  |
| [setP3](#setp3)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### CircularArc3Point(CgmFile) {#constructor}

Initializes a new instance of the CircularArc3Point class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CircularArc3Point(CgmFile, CgmPoint, CgmPoint, CgmPoint) {#constructor_1}

Initializes a new instance of the CircularArc3Point class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| p1 | CgmPoint |  |
| p2 | CgmPoint |  |
| p3 | CgmPoint |  |

### CircularArc3Point(CommandConstructorArguments) {#constructor_2}

Initializes a new instance of the CircularArc3Point class.

| Parameter | Type | Description |
| --- | --- | --- |
| args | CommandConstructorArguments |  |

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

### getP1() {#getp1}

```java
public final CgmPoint getP1()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getP2() {#getp2}

```java
public final CgmPoint getP2()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getP3() {#getp3}

```java
public final CgmPoint getP3()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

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

### setP1(CgmPoint) {#setp1}

```java
public final void setP1(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setP2(CgmPoint) {#setp2}

```java
public final void setP2(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setP3(CgmPoint) {#setp3}

```java
public final void setP3(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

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

