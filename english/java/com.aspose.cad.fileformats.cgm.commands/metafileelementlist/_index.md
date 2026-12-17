---
title: "MetafileElementList Class"
linktitle: "MetafileElementList"
articleTitle: "MetafileElementList"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.MetafileElementList class. Class=1, Element=11"
type: docs
weight: 1520
url: "/java/com.aspose.cad.fileformats.cgm.commands/metafileelementlist/"
keywords: "MetafileElementList, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MetafileElementList class

Class=1, Element=11

```java
public class MetafileElementList extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [MetafileElementList](#constructor)(CgmFile) | Initializes a new instance of the MetafileElementList class. |
| [MetafileElementList](#constructor_1)(CgmFile, String) | Initializes a new instance of the MetafileElementList class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getElements](#getelements)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Fields

| Name | Description |
| --- | --- |
| static DRAWINGPLUS |  |
| static DRAWINGSET |  |
| static EXTDPRIM |  |
| static VERSION_2 |  |
| static VERSION_2_GKSM |  |
| static VERSION_3 |  |
| static VERSION_4 |  |

### MetafileElementList(CgmFile) {#constructor}

Initializes a new instance of the MetafileElementList class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### MetafileElementList(CgmFile, String) {#constructor_1}

Initializes a new instance of the MetafileElementList class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| element | String |  |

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

### getElements() {#getelements}

```java
public final String[] getElements()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)[]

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

