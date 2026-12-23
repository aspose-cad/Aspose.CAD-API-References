---
title: "LineColour Class"
linktitle: "LineColour"
articleTitle: "LineColour"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.LineColour class. Class=5, ElementId=4"
type: docs
weight: 1300
url: "/java/com.aspose.cad.fileformats.cgm.commands/linecolour/"
keywords: "LineColour, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LineColour class

Class=5, ElementId=4

```java
public class LineColour extends ColourCommand
```

## Constructors

| Name | Description |
| --- | --- |
| [LineColour](#constructor)(CgmFile) | Initializes a new instance of the LineColour class. |
| [LineColour](#constructor_1)(CgmFile, CgmColor) | Initializes a new instance of the LineColour class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.cgm.commands/colourcommand/#getcolor)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](../../com.aspose.cad.fileformats.cgm.commands/colourcommand/#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setColor](../../com.aspose.cad.fileformats.cgm.commands/colourcommand/#setcolor)(CgmColor) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](../../com.aspose.cad.fileformats.cgm.commands/colourcommand/#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### LineColour(CgmFile) {#constructor}

Initializes a new instance of the LineColour class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### LineColour(CgmFile, CgmColor) {#constructor_1}

Initializes a new instance of the LineColour class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| color | CgmColor |  |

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

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [ColourCommand](../colourcommand/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

