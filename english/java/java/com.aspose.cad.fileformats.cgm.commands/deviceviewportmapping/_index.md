---
title: "DeviceViewportMapping Class"
linktitle: "DeviceViewportMapping"
articleTitle: "DeviceViewportMapping"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.DeviceViewportMapping class. Class=2, Element=10"
type: docs
weight: 660
url: "/java/com.aspose.cad.fileformats.cgm.commands/deviceviewportmapping/"
keywords: "DeviceViewportMapping, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DeviceViewportMapping class

Class=2, Element=10

```java
public class DeviceViewportMapping extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [DeviceViewportMapping](#constructor)(CgmFile) | Initializes a new instance of the DeviceViewportMapping class. |
| [DeviceViewportMapping](#constructor_1)(CgmFile, Isotropy, Horizontalalignment, Verticalalignment) | Initializes a new instance of the DeviceViewportMapping class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getHorizontalAlignment](#gethorizontalalignment)() |  |
| [getIsotropyValue](#getisotropyvalue)() |  |
| [getVerticalAlignment](#getverticalalignment)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setHorizontalAlignment](#sethorizontalalignment)(Horizontalalignment) |  |
| [setIsotropyValue](#setisotropyvalue)(Isotropy) |  |
| [setVerticalAlignment](#setverticalalignment)(Verticalalignment) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [Horizontalalignment](../../com.aspose.cad.fileformats.cgm.commands/deviceviewportmapping.horizontalalignment) |  |
| enum [Isotropy](../../com.aspose.cad.fileformats.cgm.commands/deviceviewportmapping.isotropy) |  |
| enum [Verticalalignment](../../com.aspose.cad.fileformats.cgm.commands/deviceviewportmapping.verticalalignment) |  |

### DeviceViewportMapping(CgmFile) {#constructor}

Initializes a new instance of the DeviceViewportMapping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### DeviceViewportMapping(CgmFile, Isotropy, Horizontalalignment, Verticalalignment) {#constructor_1}

Initializes a new instance of the DeviceViewportMapping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| isotropy | Isotropy |  |
| horzAlignment | Horizontalalignment |  |
| vertAlignment | Verticalalignment |  |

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

### getHorizontalAlignment() {#gethorizontalalignment}

```java
public final DeviceViewportMapping.Horizontalalignment getHorizontalAlignment()
```

**Returns:** Horizontalalignment

### getIsotropyValue() {#getisotropyvalue}

```java
public final DeviceViewportMapping.Isotropy getIsotropyValue()
```

**Returns:** Isotropy

### getVerticalAlignment() {#getverticalalignment}

```java
public final DeviceViewportMapping.Verticalalignment getVerticalAlignment()
```

**Returns:** Verticalalignment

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

### setHorizontalAlignment(Horizontalalignment) {#sethorizontalalignment}

```java
public final void setHorizontalAlignment(DeviceViewportMapping.Horizontalalignment value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Horizontalalignment |  |

### setIsotropyValue(Isotropy) {#setisotropyvalue}

```java
public final void setIsotropyValue(DeviceViewportMapping.Isotropy value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Isotropy |  |

### setVerticalAlignment(Verticalalignment) {#setverticalalignment}

```java
public final void setVerticalAlignment(DeviceViewportMapping.Verticalalignment value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Verticalalignment |  |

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

