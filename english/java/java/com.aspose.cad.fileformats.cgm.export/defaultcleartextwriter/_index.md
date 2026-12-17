---
title: "DefaultClearTextWriter Class"
linktitle: "DefaultClearTextWriter"
articleTitle: "DefaultClearTextWriter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.export.DefaultClearTextWriter class."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.cgm.export/defaultcleartextwriter/"
keywords: "DefaultClearTextWriter, com.aspose.cad.fileformats.cgm.export, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DefaultClearTextWriter class



```java
public class DefaultClearTextWriter implements IClearTextWriter, com.aspose.ms.System.IDisposable
```

## Constructors

| Name | Description |
| --- | --- |
| [DefaultClearTextWriter](#constructor)(InputStream) | Initializes a new instance of the DefaultClearTextWriter class. |

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getMessages](#getmessages)() |  |
| [hashCode](#hashcode)() |  |
| [info](#info)(String) | Logs a info message |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [write](#write)(String) | Writes the text at the current position |
| [writeCommand](#writecommand)(Command) |  |
| [writeLine](#writeline)(String) | Writes the line to the text file |

### DefaultClearTextWriter(InputStream) {#constructor}

Initializes a new instance of the DefaultClearTextWriter class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream |  |

### dispose() {#dispose}

```java
public final void dispose()
```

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

### getMessages() {#getmessages}

```java
public com.aspose.ms.System.Collections.IEnumerable<Message> getMessages()
```

**Returns:** [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1)<[Message](../../../com.aspose.cad.fileformats.cgm/message/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### info(String) {#info}

Logs a info message

```java
public final void info(String message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message to log |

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

### write(String) {#write}

Writes the text at the current position

```java
public final void write(String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | String | The text to write |

### writeCommand(Command) {#writecommand}

```java
public final void writeCommand(Command command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | Command |  |

### writeLine(String) {#writeline}

Writes the line to the text file

```java
public final void writeLine(String line)
```

| Parameter | Type | Description |
| --- | --- | --- |
| line | String | The line to write |

### See Also

* interface [IClearTextWriter](../../com.aspose.cad.fileformats.cgm/icleartextwriter/)
* namespace [com.aspose.cad.fileformats.cgm.export](../../com.aspose.cad.fileformats.cgm.export/)
* assembly [Aspose.CAD](../../)

