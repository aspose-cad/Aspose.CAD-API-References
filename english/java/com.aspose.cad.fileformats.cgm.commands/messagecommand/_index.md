---
title: "MessageCommand Class"
linktitle: "MessageCommand"
articleTitle: "MessageCommand"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.MessageCommand class. Class=7, ElementId=1"
type: docs
weight: 1480
url: "/java/com.aspose.cad.fileformats.cgm.commands/messagecommand/"
keywords: "MessageCommand, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MessageCommand class

Class=7, ElementId=1

```java
public class MessageCommand extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [MessageCommand](#constructor)(CgmFile) | Initializes a new instance of the MessageCommand class. |
| [MessageCommand](#constructor_1)(CgmFile, ActionType, String) | Initializes a new instance of the MessageCommand class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getAction](#getaction)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getMessage](#getmessage)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setAction](#setaction)(ActionType) |  |
| [setMessage](#setmessage)(String) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [ActionType](../../com.aspose.cad.fileformats.cgm.commands/messagecommand.actiontype) |  |

### MessageCommand(CgmFile) {#constructor}

Initializes a new instance of the MessageCommand class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### MessageCommand(CgmFile, ActionType, String) {#constructor_1}

Initializes a new instance of the MessageCommand class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| action | ActionType |  |
| message | String |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAction() {#getaction}

```java
public final MessageCommand.ActionType getAction()
```

**Returns:** ActionType

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getMessage() {#getmessage}

```java
public final String getMessage()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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

### setAction(ActionType) {#setaction}

```java
public final void setAction(MessageCommand.ActionType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ActionType |  |

### setMessage(String) {#setmessage}

```java
public final void setMessage(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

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

