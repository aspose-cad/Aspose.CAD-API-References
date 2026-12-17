---
title: "TransparencyIndexResource Class"
linktitle: "TransparencyIndexResource"
articleTitle: "TransparencyIndexResource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.resources.TransparencyIndexResource class. The transparency index resource block."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.psd.resources/transparencyindexresource/"
keywords: "TransparencyIndexResource, com.aspose.cad.fileformats.psd.resources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TransparencyIndexResource class

The transparency index resource block.

```java
public final class TransparencyIndexResource extends ResourceBlock
```

## Constructors

| Name | Description |
| --- | --- |
| [TransparencyIndexResource](#constructor)() | Initializes a new instance of the `TransparencyIndexResource` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDataSize](#getdatasize)() | Returns the resource data size in bytes. |
| [getID](../../com.aspose.cad.fileformats.psd/resourceblock/#getid)() | Returns the unique identifier for the resource. |
| [getMinimalVersion](#getminimalversion)() | Returns the minimal required psd version. |
| [getName](../../com.aspose.cad.fileformats.psd/resourceblock/#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getSignature](../../com.aspose.cad.fileformats.psd/resourceblock/#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](../../com.aspose.cad.fileformats.psd/resourceblock/#getsize)() | Returns the resource block size in bytes including its data. |
| [getTransparencyIndex](#gettransparencyindex)() | Returns the transparency color index. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad.fileformats.psd/resourceblock/#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setID](../../com.aspose.cad.fileformats.psd/resourceblock/#setid)(short) | Sets the unique identifier for the resource. |
| [setName](../../com.aspose.cad.fileformats.psd/resourceblock/#setname)(String) | Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [setTransparencyIndex](#settransparencyindex)(short) | Sets the transparency color index. |
| [toString](#tostring)() |  |
| [validateValues](../../com.aspose.cad.fileformats.psd/resourceblock/#validatevalues)() | Validates the resource values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static [RESOUCE_BLOCK_SIGNATURE](../../com.aspose.cad.fileformats.psd/resourceblock/resouce_block_signature/) | The resource signature. |

### TransparencyIndexResource() {#constructor}

Initializes a new instance of the `TransparencyIndexResource` class.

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

### getDataSize() {#getdatasize}

Returns the resource data size in bytes.

```java
public int getDataSize()
```

**Returns:** The resource data size.

### getMinimalVersion() {#getminimalversion}

Returns the minimal required psd version.

```java
public int getMinimalVersion()
```

**Returns:** The minimal psd version.

### getTransparencyIndex() {#gettransparencyindex}

Returns the transparency color index.

```java
public short getTransparencyIndex()
```

**Returns:** The transparency color index.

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

### setTransparencyIndex(short) {#settransparencyindex}

Sets the transparency color index.

```java
public void setTransparencyIndex(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The transparency color index. |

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

* class [ResourceBlock](../../com.aspose.cad.fileformats.psd/resourceblock/)
* namespace [com.aspose.cad.fileformats.psd.resources](../../com.aspose.cad.fileformats.psd.resources/)
* assembly [Aspose.CAD](../../)

