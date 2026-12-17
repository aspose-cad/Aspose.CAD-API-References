---
title: "DeviceViewport Class"
linktitle: "DeviceViewport"
articleTitle: "DeviceViewport"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.DeviceViewport class. Class=2, Element=8"
type: docs
weight: 650
url: "/java/com.aspose.cad.fileformats.cgm.commands/deviceviewport/"
keywords: "DeviceViewport, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DeviceViewport class

Class=2, Element=8

```java
public class DeviceViewport extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [DeviceViewport](#constructor)(CgmFile) | Initializes a new instance of the DeviceViewport class. |
| [DeviceViewport](#constructor_1)(CgmFile, ViewportPoint, ViewportPoint) | Initializes a new instance of the DeviceViewport class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFirstCorner](#getfirstcorner)() |  |
| [getSecondCorner](#getsecondcorner)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setFirstCorner](#setfirstcorner)(ViewportPoint) |  |
| [setSecondCorner](#setsecondcorner)(ViewportPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### DeviceViewport(CgmFile) {#constructor}

Initializes a new instance of the DeviceViewport class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### DeviceViewport(CgmFile, ViewportPoint, ViewportPoint) {#constructor_1}

Initializes a new instance of the DeviceViewport class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| firstCorner | ViewportPoint |  |
| secondCorder | ViewportPoint |  |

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

### getFirstCorner() {#getfirstcorner}

```java
public final ViewportPoint getFirstCorner()
```

**Returns:** [ViewportPoint](../../../com.aspose.cad.fileformats.cgm.classes/viewportpoint/)

### getSecondCorner() {#getsecondcorner}

```java
public final ViewportPoint getSecondCorner()
```

**Returns:** [ViewportPoint](../../../com.aspose.cad.fileformats.cgm.classes/viewportpoint/)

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

### setFirstCorner(ViewportPoint) {#setfirstcorner}

```java
public final void setFirstCorner(ViewportPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ViewportPoint |  |

### setSecondCorner(ViewportPoint) {#setsecondcorner}

```java
public final void setSecondCorner(ViewportPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ViewportPoint |  |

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

