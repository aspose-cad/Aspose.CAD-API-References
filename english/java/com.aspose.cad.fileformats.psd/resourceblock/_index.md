---
title: "ResourceBlock Class"
linktitle: "ResourceBlock"
articleTitle: "ResourceBlock"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.ResourceBlock class. The resource block."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.psd/resourceblock/"
keywords: "ResourceBlock, com.aspose.cad.fileformats.psd, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ResourceBlock class

The resource block.

```java
public abstract class ResourceBlock
```

## Constructors

| Name | Description |
| --- | --- |
| [ResourceBlock](#constructor)() | Initializes a new instance of the ResourceBlock class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| abstract [getDataSize](#getdatasize)() | Returns the resource data size in bytes. |
| [getID](#getid)() | Returns the unique identifier for the resource. |
| abstract [getMinimalVersion](#getminimalversion)() | Returns the minimal required PSD version. |
| [getName](#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getSignature](#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](#getsize)() | Returns the resource block size in bytes including its data. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setID](#setid)(short) | Sets the unique identifier for the resource. |
| [setName](#setname)(String) | Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [toString](#tostring)() |  |
| [validateValues](#validatevalues)() | Validates the resource values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static RESOUCE_BLOCK_SIGNATURE | The resource signature. |

## Other Members

| Name | Description |
| --- | --- |
| enum [ResourceBlockState](../../com.aspose.cad.fileformats.psd/resourceblock.resourceblockstate) | Represents resource block state. |

### ResourceBlock() {#constructor}

Initializes a new instance of the ResourceBlock class.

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
public abstract int getDataSize()
```

**Returns:** The resource data size.

### getID() {#getid}

Returns the unique identifier for the resource.

```java
public short getID()
```

**Returns:** The unique identifier for the resource.

### getMinimalVersion() {#getminimalversion}

Returns the minimal required PSD version.

```java
public abstract int getMinimalVersion()
```

**Returns:** The minimal PSD version.

### getName() {#getname}

Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0).

```java
public String getName()
```

**Returns:** The resource name.

### getSignature() {#getsignature}

Returns the resource signature. Should be always '8BIM'.

```java
public int getSignature()
```

**Returns:** The resource signature.

### getSize() {#getsize}

Returns the resource block size in bytes including its data.

```java
public int getSize()
```

**Returns:** The resource block size.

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

### save(StreamContainer) {#save}

Saves the resource block to the specified stream.

```java
public void save(StreamContainer stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | StreamContainer | The stream to save the resource block to. |

### setID(short) {#setid}

Sets the unique identifier for the resource.

```java
public void setID(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The unique identifier for the resource. |

### setName(String) {#setname}

Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0).

```java
public void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The resource name. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### validateValues() {#validatevalues}

Validates the resource values.

```java
public void validateValues()
```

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

* namespace [com.aspose.cad.fileformats.psd](../../com.aspose.cad.fileformats.psd/)
* assembly [Aspose.CAD](../../)

