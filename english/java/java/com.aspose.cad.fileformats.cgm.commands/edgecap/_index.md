---
title: "EdgeCap Class"
linktitle: "EdgeCap"
articleTitle: "EdgeCap"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.EdgeCap class."
type: docs
weight: 740
url: "/java/com.aspose.cad.fileformats.cgm.commands/edgecap/"
keywords: "EdgeCap, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EdgeCap class



```java
public class EdgeCap extends CapCommand
```

## Constructors

| Name | Description |
| --- | --- |
| [EdgeCap](#constructor)(CgmFile) | Initializes a new instance of the EdgeCap class. |
| [EdgeCap](#constructor_1)(CgmFile, int, int) | Initializes a new instance of the EdgeCap class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDashIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#getdashindicator)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getLineIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#getlineindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setDashIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#setdashindicator)(int) |  |
| [setLineIndicator](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#setlineindicator)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](../../com.aspose.cad.fileformats.cgm.commands/capcommand/#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### EdgeCap(CgmFile) {#constructor}

Initializes a new instance of the EdgeCap class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### EdgeCap(CgmFile, int, int) {#constructor_1}

Initializes a new instance of the EdgeCap class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| lineIndicator | int |  |
| dashIndicator | int |  |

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

* class [CapCommand](../capcommand/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

