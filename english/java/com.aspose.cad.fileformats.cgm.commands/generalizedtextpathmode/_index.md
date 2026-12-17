---
title: "GeneralizedTextPathMode Class"
linktitle: "GeneralizedTextPathMode"
articleTitle: "GeneralizedTextPathMode"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.GeneralizedTextPathMode class. Class=3, ElementId=18"
type: docs
weight: 1060
url: "/java/com.aspose.cad.fileformats.cgm.commands/generalizedtextpathmode/"
keywords: "GeneralizedTextPathMode, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GeneralizedTextPathMode class

Class=3, ElementId=18

```java
public class GeneralizedTextPathMode extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [GeneralizedTextPathMode](#constructor)(CgmFile) | Initializes a new instance of the GeneralizedTextPathMode class. |
| [GeneralizedTextPathMode](#constructor_1)(CgmFile, TextPathMode) | Initializes a new instance of the GeneralizedTextPathMode class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getMode](#getmode)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setMode](#setmode)(TextPathMode) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [TextPathMode](../../com.aspose.cad.fileformats.cgm.commands/generalizedtextpathmode.textpathmode) |  |

### GeneralizedTextPathMode(CgmFile) {#constructor}

Initializes a new instance of the GeneralizedTextPathMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### GeneralizedTextPathMode(CgmFile, TextPathMode) {#constructor_1}

Initializes a new instance of the GeneralizedTextPathMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| mode | TextPathMode |  |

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

### getMode() {#getmode}

```java
public final GeneralizedTextPathMode.TextPathMode getMode()
```

**Returns:** TextPathMode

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

### setMode(TextPathMode) {#setmode}

```java
public final void setMode(GeneralizedTextPathMode.TextPathMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextPathMode |  |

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

