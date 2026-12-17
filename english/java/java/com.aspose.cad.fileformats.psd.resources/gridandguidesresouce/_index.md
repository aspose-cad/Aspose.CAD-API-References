---
title: "GridAndGuidesResouce Class"
linktitle: "GridAndGuidesResouce"
articleTitle: "GridAndGuidesResouce"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.resources.GridAndGuidesResouce class. Represents the grid and guides resource."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.psd.resources/gridandguidesresouce/"
keywords: "GridAndGuidesResouce, com.aspose.cad.fileformats.psd.resources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GridAndGuidesResouce class

Represents the grid and guides resource.

```java
public final class GridAndGuidesResouce extends ResourceBlock
```

## Constructors

| Name | Description |
| --- | --- |
| [GridAndGuidesResouce](#constructor)() | Initializes a new instance of the `GridAndGuidesResouce` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDataSize](#getdatasize)() | Returns the resource data size in bytes. |
| [getGridCycleX](#getgridcyclex)() | Returns the horizontal grid cycle. The default is 576. |
| [getGridCycleY](#getgridcycley)() | Returns the vertical grid cycle. The default is 576. |
| [getGuideCount](#getguidecount)() | Returns the guide resource blocks count. |
| [getHeaderVersion](#getheaderversion)() | Returns the header version. This value should be always 1. |
| [getID](../../com.aspose.cad.fileformats.psd/resourceblock/#getid)() | Returns the unique identifier for the resource. |
| [getMinimalVersion](#getminimalversion)() | Returns the minimal required psd version. |
| [getName](../../com.aspose.cad.fileformats.psd/resourceblock/#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getSignature](../../com.aspose.cad.fileformats.psd/resourceblock/#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](../../com.aspose.cad.fileformats.psd/resourceblock/#getsize)() | Returns the resource block size in bytes including its data. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad.fileformats.psd/resourceblock/#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setGridCycleX](#setgridcyclex)(int) | Sets the horizontal grid cycle. The default is 576. |
| [setGridCycleY](#setgridcycley)(int) | Sets the vertical grid cycle. The default is 576. |
| [setHeaderVersion](#setheaderversion)(int) | Sets the header version. This value should be always 1. |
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

### GridAndGuidesResouce() {#constructor}

Initializes a new instance of the `GridAndGuidesResouce` class.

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

### getGridCycleX() {#getgridcyclex}

Returns the horizontal grid cycle. The default is 576.

```java
public int getGridCycleX()
```

**Returns:** The horizontal grid cycle.

### getGridCycleY() {#getgridcycley}

Returns the vertical grid cycle. The default is 576.

```java
public int getGridCycleY()
```

**Returns:** The vertical grid cycle.

### getGuideCount() {#getguidecount}

Returns the guide resource blocks count.

```java
public int getGuideCount()
```

**Returns:** The guide resource blocks count.

### getHeaderVersion() {#getheaderversion}

Returns the header version. This value should be always 1.

```java
public int getHeaderVersion()
```

**Returns:** The header version.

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

### setGridCycleX(int) {#setgridcyclex}

Sets the horizontal grid cycle. The default is 576.

```java
public void setGridCycleX(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The horizontal grid cycle. |

### setGridCycleY(int) {#setgridcycley}

Sets the vertical grid cycle. The default is 576.

```java
public void setGridCycleY(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The vertical grid cycle. |

### setHeaderVersion(int) {#setheaderversion}

Sets the header version. This value should be always 1.

```java
public void setHeaderVersion(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The header version. |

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

