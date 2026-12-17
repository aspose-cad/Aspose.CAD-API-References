---
title: "UnknownResource Class"
linktitle: "UnknownResource"
articleTitle: "UnknownResource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.resources.UnknownResource class. The unknown resource. When a resource block is not recognized then this resource block is cre..."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.psd.resources/unknownresource/"
keywords: "UnknownResource, com.aspose.cad.fileformats.psd.resources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## UnknownResource class

The unknown resource. When a resource block is not recognized then this resource block is created.

```java
public final class UnknownResource extends ResourceBlock
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getData](#getdata)() | Returns the resource data. |
| [getDataSize](#getdatasize)() | Returns the resource data size in bytes. |
| [getID](../../com.aspose.cad.fileformats.psd/resourceblock/#getid)() | Returns the unique identifier for the resource. |
| [getMinimalVersion](#getminimalversion)() | Returns the minimal required psd version. |
| [getName](../../com.aspose.cad.fileformats.psd/resourceblock/#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getSignature](../../com.aspose.cad.fileformats.psd/resourceblock/#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](../../com.aspose.cad.fileformats.psd/resourceblock/#getsize)() | Returns the resource block size in bytes including its data. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad.fileformats.psd/resourceblock/#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setID](../../com.aspose.cad.fileformats.psd/resourceblock/#setid)(short) | Sets the unique identifier for the resource. |
| [setName](../../com.aspose.cad.fileformats.psd/resourceblock/#setname)(String) | Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [toString](#tostring)() |  |
| [validateValues](../../com.aspose.cad.fileformats.psd/resourceblock/#validatevalues)() | Validates the resource values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static [RESOUCE_BLOCK_SIGNATURE](../../com.aspose.cad.fileformats.psd/resourceblock/resouce_block_signature/) | The resource signature. |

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

### getData() {#getdata}

Returns the resource data.

```java
public byte[] getData()
```

**Returns:** The resource data.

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

* class [ResourceBlock](../../com.aspose.cad.fileformats.psd/resourceblock/)
* namespace [com.aspose.cad.fileformats.psd.resources](../../com.aspose.cad.fileformats.psd.resources/)
* assembly [Aspose.CAD](../../)

