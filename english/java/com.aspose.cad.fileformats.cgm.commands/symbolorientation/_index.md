---
title: "SymbolOrientation Class"
linktitle: "SymbolOrientation"
articleTitle: "SymbolOrientation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.SymbolOrientation class. Class=5, ElementId=51"
type: docs
weight: 1960
url: "/java/com.aspose.cad.fileformats.cgm.commands/symbolorientation/"
keywords: "SymbolOrientation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SymbolOrientation class

Class=5, ElementId=51

```java
public class SymbolOrientation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [SymbolOrientation](#constructor)(CgmFile) | Initializes a new instance of the SymbolOrientation class. |
| [SymbolOrientation](#constructor_1)(CgmFile, double, double, double, double) | Initializes a new instance of the SymbolOrientation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getBaseX](#getbasex)() |  |
| [getBaseY](#getbasey)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getUpX](#getupx)() |  |
| [getUpY](#getupy)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setBaseX](#setbasex)(double) |  |
| [setBaseY](#setbasey)(double) |  |
| [setUpX](#setupx)(double) |  |
| [setUpY](#setupy)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### SymbolOrientation(CgmFile) {#constructor}

Initializes a new instance of the SymbolOrientation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### SymbolOrientation(CgmFile, double, double, double, double) {#constructor_1}

Initializes a new instance of the SymbolOrientation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| upX | double |  |
| upY | double |  |
| baseX | double |  |
| baseY | double |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBaseX() {#getbasex}

```java
public final double getBaseX()
```

**Returns:** double

### getBaseY() {#getbasey}

```java
public final double getBaseY()
```

**Returns:** double

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getUpX() {#getupx}

```java
public final double getUpX()
```

**Returns:** double

### getUpY() {#getupy}

```java
public final double getUpY()
```

**Returns:** double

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

### setBaseX(double) {#setbasex}

```java
public final void setBaseX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setBaseY(double) {#setbasey}

```java
public final void setBaseY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setUpX(double) {#setupx}

```java
public final void setUpX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setUpY(double) {#setupy}

```java
public final void setUpY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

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

