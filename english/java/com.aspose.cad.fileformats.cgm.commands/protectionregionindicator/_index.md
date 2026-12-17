---
title: "ProtectionRegionIndicator Class"
linktitle: "ProtectionRegionIndicator"
articleTitle: "ProtectionRegionIndicator"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.ProtectionRegionIndicator class. Class=3, ElementId=17"
type: docs
weight: 1760
url: "/java/com.aspose.cad.fileformats.cgm.commands/protectionregionindicator/"
keywords: "ProtectionRegionIndicator, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ProtectionRegionIndicator class

Class=3, ElementId=17

```java
public class ProtectionRegionIndicator extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [ProtectionRegionIndicator](#constructor)(CgmFile) | Initializes a new instance of the ProtectionRegionIndicator class. |
| [ProtectionRegionIndicator](#constructor_1)(CgmFile, int, int) | Initializes a new instance of the ProtectionRegionIndicator class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIndex](#getindex)() |  |
| [getIndicator](#getindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setIndex](#setindex)(int) |  |
| [setIndicator](#setindicator)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### ProtectionRegionIndicator(CgmFile) {#constructor}

Initializes a new instance of the ProtectionRegionIndicator class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### ProtectionRegionIndicator(CgmFile, int, int) {#constructor_1}

Initializes a new instance of the ProtectionRegionIndicator class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| indicator | int |  |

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

### getIndex() {#getindex}

```java
public final int getIndex()
```

**Returns:** int

### getIndicator() {#getindicator}

```java
public final int getIndicator()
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

### setIndex(int) {#setindex}

```java
public final void setIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setIndicator(int) {#setindicator}

```java
public final void setIndicator(int value)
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

