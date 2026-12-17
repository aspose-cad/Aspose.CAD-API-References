---
title: "TextPrecision Class"
linktitle: "TextPrecision"
articleTitle: "TextPrecision"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TextPrecision class. Class=5, ElementId=11"
type: docs
weight: 2070
url: "/java/com.aspose.cad.fileformats.cgm.commands/textprecision/"
keywords: "TextPrecision, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextPrecision class

Class=5, ElementId=11

```java
public class TextPrecision extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [TextPrecision](#constructor)(CgmFile) | Initializes a new instance of the TextPrecision class. |
| [TextPrecision](#constructor_1)(CgmFile, TextPrecisionType) | Initializes a new instance of the TextPrecision class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getValue](#getvalue)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setValue](#setvalue)(TextPrecisionType) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### TextPrecision(CgmFile) {#constructor}

Initializes a new instance of the TextPrecision class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### TextPrecision(CgmFile, TextPrecisionType) {#constructor_1}

Initializes a new instance of the TextPrecision class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| value | TextPrecisionType |  |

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

### getValue() {#getvalue}

```java
public final TextPrecisionType getValue()
```

**Returns:** [TextPrecisionType](../../../com.aspose.cad.fileformats.cgm.commands/textprecisiontype/)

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

### setValue(TextPrecisionType) {#setvalue}

```java
public final void setValue(TextPrecisionType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextPrecisionType |  |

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

