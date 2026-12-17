---
title: "LineAndEdgeTypeDefinition Class"
linktitle: "LineAndEdgeTypeDefinition"
articleTitle: "LineAndEdgeTypeDefinition"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.LineAndEdgeTypeDefinition class. Class=2, Element=17"
type: docs
weight: 1260
url: "/java/com.aspose.cad.fileformats.cgm.commands/lineandedgetypedefinition/"
keywords: "LineAndEdgeTypeDefinition, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LineAndEdgeTypeDefinition class

Class=2, Element=17

```java
public class LineAndEdgeTypeDefinition extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [LineAndEdgeTypeDefinition](#constructor)(CgmFile) | Initializes a new instance of the LineAndEdgeTypeDefinition class. |
| [LineAndEdgeTypeDefinition](#constructor_1)(CgmFile, int, double, int[]) | Initializes a new instance of the LineAndEdgeTypeDefinition class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDashCycleRepeatLength](#getdashcyclerepeatlength)() |  |
| [getDashElements](#getdashelements)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getLineType](#getlinetype)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setDashCycleRepeatLength](#setdashcyclerepeatlength)(double) |  |
| [setDashElements](#setdashelements)(int[]) |  |
| [setLineType](#setlinetype)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### LineAndEdgeTypeDefinition(CgmFile) {#constructor}

Initializes a new instance of the LineAndEdgeTypeDefinition class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### LineAndEdgeTypeDefinition(CgmFile, int, double, int[]) {#constructor_1}

Initializes a new instance of the LineAndEdgeTypeDefinition class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| lineType | int |  |
| dashCycleRepeat | double |  |
| elements | int[] |  |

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

### getDashCycleRepeatLength() {#getdashcyclerepeatlength}

```java
public final double getDashCycleRepeatLength()
```

**Returns:** double

### getDashElements() {#getdashelements}

```java
public final int[] getDashElements()
```

**Returns:** int[]

### getLineType() {#getlinetype}

```java
public final int getLineType()
```

**Returns:** int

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

### setDashCycleRepeatLength(double) {#setdashcyclerepeatlength}

```java
public final void setDashCycleRepeatLength(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setDashElements(int[]) {#setdashelements}

```java
public final void setDashElements(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] |  |

### setLineType(int) {#setlinetype}

```java
public final void setLineType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

