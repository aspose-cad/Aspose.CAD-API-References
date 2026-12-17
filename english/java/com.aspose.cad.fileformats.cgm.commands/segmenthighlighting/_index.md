---
title: "SegmentHighlighting Class"
linktitle: "SegmentHighlighting"
articleTitle: "SegmentHighlighting"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.SegmentHighlighting class. Class=8, ElementId=5"
type: docs
weight: 1880
url: "/java/com.aspose.cad.fileformats.cgm.commands/segmenthighlighting/"
keywords: "SegmentHighlighting, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SegmentHighlighting class

Class=8, ElementId=5

```java
public class SegmentHighlighting extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [SegmentHighlighting](#constructor)(CgmFile) | Initializes a new instance of the SegmentHighlighting class. |
| [SegmentHighlighting](#constructor_1)(CgmFile, int, Highlighting) | Initializes a new instance of the SegmentHighlighting class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIdentifier](#getidentifier)() |  |
| [getValue](#getvalue)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setIdentifier](#setidentifier)(int) |  |
| [setValue](#setvalue)(Highlighting) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [Highlighting](../../com.aspose.cad.fileformats.cgm.commands/segmenthighlighting.highlighting) |  |

### SegmentHighlighting(CgmFile) {#constructor}

Initializes a new instance of the SegmentHighlighting class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### SegmentHighlighting(CgmFile, int, Highlighting) {#constructor_1}

Initializes a new instance of the SegmentHighlighting class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| id | int |  |
| value | Highlighting |  |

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

### getIdentifier() {#getidentifier}

```java
public final int getIdentifier()
```

**Returns:** int

### getValue() {#getvalue}

```java
public final SegmentHighlighting.Highlighting getValue()
```

**Returns:** Highlighting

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

### setIdentifier(int) {#setidentifier}

```java
public final void setIdentifier(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setValue(Highlighting) {#setvalue}

```java
public final void setValue(SegmentHighlighting.Highlighting value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Highlighting |  |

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

