---
title: "DracoImageSizeEstimatorDescriptor Class"
linktitle: "DracoImageSizeEstimatorDescriptor"
articleTitle: "DracoImageSizeEstimatorDescriptor"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.exporters.descriptors.DracoImageSizeEstimatorDescriptor class. Descriptor for DRACO image type size estimator."
type: docs
weight: 20
url: "/java/com.aspose.cad.exporters.descriptors/dracoimagesizeestimatordescriptor/"
keywords: "DracoImageSizeEstimatorDescriptor, com.aspose.cad.exporters.descriptors, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DracoImageSizeEstimatorDescriptor class

Descriptor for DRACO image type size estimator.

```java
public class DracoImageSizeEstimatorDescriptor implements com.aspose.cad_internal.IImageSizeEstimatorDescriptor
```

## Constructors

| Name | Description |
| --- | --- |
| [DracoImageSizeEstimatorDescriptor](#constructor)() | Initializes a new instance of the DracoImageSizeEstimatorDescriptor class. |

## Methods

| Name | Description |
| --- | --- |
| [canEstimate](#canestimate)(Image) | whether it can estimate given image |
| [createInstance](#createinstance)(Image, int) | Creates image size estimator instance |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getSupportedFormats](#getsupportedformats)() | Supported formats. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DracoImageSizeEstimatorDescriptor() {#constructor}

Initializes a new instance of the DracoImageSizeEstimatorDescriptor class.

### canEstimate(Image) {#canestimate}

whether it can estimate given image

```java
public final boolean canEstimate(Image image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | Image | Image to check |

**Returns:** `true` if this estimator can estimate the image

### createInstance(Image, int) {#createinstance}

Creates image size estimator instance

```java
public final com.aspose.cad_internal.IImageSizeEstimator createInstance(Image image, int page)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | Image | Image |
| page | int | Page of the image to estimate |

**Returns:** Size estimator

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

### getSupportedFormats() {#getsupportedformats}

Supported formats.

```java
public final com.aspose.ms.System.Collections.Generic.List<FileFormat> getSupportedFormats()
```

**Returns:** supported formats.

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

* namespace [com.aspose.cad.exporters.descriptors](../../com.aspose.cad.exporters.descriptors/)
* assembly [Aspose.CAD](../../)

