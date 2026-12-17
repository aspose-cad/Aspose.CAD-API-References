---
title: "StpImage Class"
linktitle: "StpImage"
articleTitle: "StpImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.StpImage class. STP image class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.stp/stpimage/"
keywords: "StpImage, com.aspose.cad.fileformats.stp, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StpImage class

STP image class.

```java
public class StpImage extends Image
```

## Constructors

| Name | Description |
| --- | --- |
| [StpImage](#constructor)() | Initializes a new instance of the StpImage class. |

## Methods

| Name | Description |
| --- | --- |
| [append](#append)(StpImage) | Appends the content of another STP image. This feature allows you to merge the content of a different STP images. In the example below, models are loaded from files and then merged into a single image.The resulting STP image will contain all the primitives from each of the loaded STP files. |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying [`DataStreamSupporter.getDataStreamContainer()`](../../com.aspose.cad/datastreamsupporter/getdatastreamcontainer/). |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [copyHeaderValues](#copyheadervalues)(StpImage) |  |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getAuthor](#getauthor)() |  |
| [getAuthorization](#getauthorization)() |  |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/getsize/); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getCollections](#getcollections)() | Useful collections for simplification of iterating through STP data. |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](#getdepth)() | Returns the image depth. The image depth. |
| [getDescription](#getdescription)() |  |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the image height. The image height. |
| [getImplementationLevel](#getimplementationlevel)() |  |
| [getItems](#getitems)() |  |
| [getLogicalModelsTree](#getlogicalmodelstree)() | Outputs LogicalModels tree structure to string. |
| [getName](#getname)() |  |
| [getOrganization](#getorganization)() |  |
| [getOriginatingSystem](#getoriginatingsystem)() |  |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getPreprocessorVersion](#getpreprocessorversion)() |  |
| [getSchemas](#getschemas)() |  |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](../../com.aspose.cad/image/#getstrings)() | Returns all string values from image. |
| [getTimestamp](#gettimestamp)() |  |
| [getTopLevelItems](#gettoplevelitems)() | Returns all top-level items (i.e., not referenced by any other item) in the file. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getUnsupportedSchemas](#getunsupportedschemas)() |  |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width. The image width. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | The image facet objects. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setAuthor](#setauthor)(String) |  |
| [setAuthorization](#setauthorization)(String) |  |
| [setDescription](#setdescription)(String) |  |
| [setImplementationLevel](#setimplementationlevel)(String) |  |
| [setName](#setname)(String) |  |
| [setOrganization](#setorganization)(String) |  |
| [setOriginatingSystem](#setoriginatingsystem)(String) |  |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [setPreprocessorVersion](#setpreprocessorversion)(String) |  |
| [setTimestamp](#settimestamp)(Date) |  |
| [toString](#tostring)() |  |
| [updateSize](#updatesize)() | Updates size of an image. MinPoint, MaxPoint, Width, Height and Depth properties of image are updated. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StpImage() {#constructor}

Initializes a new instance of the StpImage class.

### append(StpImage) {#append}

Appends the content of another STP image.
This feature allows you to merge the content of a different STP images. In the example
below, models are loaded from files and then merged into a single image.The resulting
STP image will contain all the primitives from each of the loaded STP files.

```java
public final void append(StpImage imageToAppend)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageToAppend | StpImage |  |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying [`DataStreamSupporter.getDataStreamContainer()`](../../com.aspose.cad/datastreamsupporter/getdatastreamcontainer/).

```java
public void cacheData()
```

### copyHeaderValues(StpImage) {#copyheadervalues}

```java
public final void copyHeaderValues(StpImage sourceImage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceImage | StpImage |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAuthor() {#getauthor}

```java
public final String getAuthor()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getAuthorization() {#getauthorization}

```java
public final String getAuthorization()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCollections() {#getcollections}

Useful collections for simplification of iterating through STP data.

```java
public final StepCollections getCollections()
```

**Returns:** useful collections for simplification of iterating through STP data.

### getDepth() {#getdepth}

Returns the image depth.
The image depth.

```java
public int getDepth()
```

**Returns:** the image depth.

### getDescription() {#getdescription}

```java
public final String getDescription()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getHeight() {#getheight}

Returns the image height.
The image height.

```java
public int getHeight()
```

**Returns:** the image height.

### getImplementationLevel() {#getimplementationlevel}

```java
public final String getImplementationLevel()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getItems() {#getitems}

```java
public final List<StepRepresentationItem> getItems()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[StepRepresentationItem](../../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/)>

### getLogicalModelsTree() {#getlogicalmodelstree}

Outputs LogicalModels tree structure to string.

```java
public final String getLogicalModelsTree()
```

**Returns:** Output string.

### getName() {#getname}

```java
public final String getName()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getOrganization() {#getorganization}

```java
public final String getOrganization()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getOriginatingSystem() {#getoriginatingsystem}

```java
public final String getOriginatingSystem()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getPreprocessorVersion() {#getpreprocessorversion}

```java
public final String getPreprocessorVersion()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getSchemas() {#getschemas}

```java
public final Set<Integer> getSchemas()
```

**Returns:** [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)>

### getTimestamp() {#gettimestamp}

```java
public final Date getTimestamp()
```

**Returns:** [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html)

### getTopLevelItems() {#gettoplevelitems}

Returns all top-level items (i.e., not referenced by any other item) in the file.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericCollection<StepRepresentationItem> getTopLevelItems()
```

**Returns:** all top-level items (i.e., not referenced by any other item) in the file.

### getUnsupportedSchemas() {#getunsupportedschemas}

```java
public final List<String> getUnsupportedSchemas()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)>

### getWidth() {#getwidth}

Returns the image width.
The image width.

```java
public int getWidth()
```

**Returns:** the image width.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

The image facet objects.

Returns a value indicating whether object's data is cached currently and no data reading is required.

`true` if object's data is cached; otherwise, `false`.

```java
public boolean isCached()
```

**Returns:** the image facet objects. Returns a value indicating whether object's data is cached currently and no data reading is required. `true` if object's data is cached; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAuthor(String) {#setauthor}

```java
public final void setAuthor(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setAuthorization(String) {#setauthorization}

```java
public final void setAuthorization(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setDescription(String) {#setdescription}

```java
public final void setDescription(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setImplementationLevel(String) {#setimplementationlevel}

```java
public final void setImplementationLevel(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setName(String) {#setname}

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setOrganization(String) {#setorganization}

```java
public final void setOrganization(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setOriginatingSystem(String) {#setoriginatingsystem}

```java
public final void setOriginatingSystem(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setPreprocessorVersion(String) {#setpreprocessorversion}

```java
public final void setPreprocessorVersion(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setTimestamp(Date) {#settimestamp}

```java
public final void setTimestamp(Date value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Date |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### updateSize() {#updatesize}

Updates size of an image.
MinPoint, MaxPoint, Width, Height and Depth properties of image are updated.

```java
public final void updateSize()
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

* class [Image](../../com.aspose.cad/image/)
* namespace [com.aspose.cad.fileformats.stp](../../com.aspose.cad.fileformats.stp/)
* assembly [Aspose.CAD](../../)

