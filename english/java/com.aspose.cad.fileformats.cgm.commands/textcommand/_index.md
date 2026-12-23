---
title: "TextCommand Class"
linktitle: "TextCommand"
articleTitle: "TextCommand"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TextCommand class."
type: docs
weight: 2030
url: "/java/com.aspose.cad.fileformats.cgm.commands/textcommand/"
keywords: "TextCommand, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextCommand class



```java
public abstract class TextCommand extends Command
```

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getPosition](#getposition)() | The position at which the string should be displayed. |
| [getText](#gettext)() | The string to display. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| abstract [readFromBinary](../../com.aspose.cad.fileformats.cgm.commands/command/#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| abstract [writeAsBinary](../../com.aspose.cad.fileformats.cgm.commands/command/#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| abstract [writeAsClearText](../../com.aspose.cad.fileformats.cgm.commands/command/#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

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

### getPosition() {#getposition}

The position at which the string should be displayed.

```java
public final CgmPoint getPosition()
```

**Returns:** the position at which the string should be displayed.

### getText() {#gettext}

The string to display.

```java
public final String getText()
```

**Returns:** the string to display.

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

### See Also

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

