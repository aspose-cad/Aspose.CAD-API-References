---
title: "DwfLayersList Class"
linktitle: "DwfLayersList"
articleTitle: "DwfLayersList"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.DwfLayersList class. Layer tables list"
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.dwf/dwflayerslist/"
keywords: "DwfLayersList, com.aspose.cad.fileformats.dwf, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfLayersList class

Layer tables list

```java
public final class DwfLayersList implements com.aspose.ms.System.Collections.Generic.IGenericCollection<DwfWhipLayer>, com.aspose.ms.System.Collections.Generic.IGenericEnumerable<DwfWhipLayer>
```

## Methods

| Name | Description |
| --- | --- |
| [addItem](#additem)(DwfWhipLayer) | Adds an item to the DwfLayersList |
| [clear](#clear)() | Removes all items from the DwfLayersList |
| [containsItem](#containsitem)(DwfWhipLayer) | Determines whether the DwfLayersList contains a specific value. |
| [copyToTArray](#copytotarray)(DwfWhipLayer[], int) | Copies the elements of DwfLayersList to an System.Array, starting at a particular System.Array index. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getLayerByName](#getlayerbyname)(String) | Returns first layer by name. |
| [getLayersByName](#getlayersbyname)(String) | Returns layer by name. |
| [getLayersByNames](#getlayersbynames)(String[]) | Returns layers by names. |
| [getLayersNames](#getlayersnames)() | Returns the layers names. |
| [hashCode](#hashcode)() |  |
| [isReadOnly](#isreadonly)() | Returns a value indicating whether the DwfLayersList is read-only. |
| [iterator](#iterator)() | Enumeration of layers. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeItem](#removeitem)(DwfWhipLayer) | Removes the first occurrence of a specific object from the DwfLayersList. |
| [size](#size)() | Gets the number of elements contained in the DwfLayersList. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### addItem(DwfWhipLayer) {#additem}

Adds an item to the DwfLayersList

```java
public void addItem(DwfWhipLayer item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DwfWhipLayer | The object to add to the collection |

### clear() {#clear}

Removes all items from the DwfLayersList

```java
public void clear()
```

### containsItem(DwfWhipLayer) {#containsitem}

Determines whether the DwfLayersList contains a specific value.

```java
public boolean containsItem(DwfWhipLayer item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DwfWhipLayer | the object to locate in the collection |

**Returns:** true if item is found in the collection otherwise false

### copyToTArray(DwfWhipLayer[], int) {#copytotarray}

Copies the elements of DwfLayersList to an System.Array, starting at a particular System.Array index.

```java
public void copyToTArray(DwfWhipLayer[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | DwfWhipLayer[] | the one-dimensional array that is the destination of the elements copied |
| arrayIndex | int | the zero-based index in array at which copying begins |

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

### getLayerByName(String) {#getlayerbyname}

Returns first layer by name.

```java
public DwfWhipLayer getLayerByName(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of layer. |

**Returns:** The layer or null if layer with "name" does not exist in the collection`DwfWhipLayer`

### getLayersByName(String) {#getlayersbyname}

Returns layer by name.

```java
public final DwfWhipLayer[] getLayersByName(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of layer. |

**Returns:** The layers collection of`DwfWhipLayer`

### getLayersByNames(String[]) {#getlayersbynames}

Returns layers by names.

```java
public List<DwfWhipLayer> getLayersByNames(String[] layersNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| layersNames | String[] | Array names of layers. |

**Returns:** The list of `DwfWhipLayer`layer objects

### getLayersNames() {#getlayersnames}

Returns the layers names.

```java
public List<String> getLayersNames()
```

**Returns:** The list of `string`layers names

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isReadOnly() {#isreadonly}

Returns a value indicating whether the DwfLayersList is read-only.

```java
public boolean isReadOnly()
```

**Returns:** a value indicating whether the DwfLayersList is read-only.

### iterator() {#iterator}

Enumeration of layers.

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerator<DwfWhipLayer> iterator()
```

**Returns:** Enumerator of layers`DwfWhipLayer`

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeItem(DwfWhipLayer) {#removeitem}

Removes the first occurrence of a specific object from the DwfLayersList.

```java
public boolean removeItem(DwfWhipLayer item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DwfWhipLayer | item to remove from collection |

**Returns:** Result of removing

### size() {#size}

Gets the number of elements contained in the DwfLayersList.

```java
public int size()
```

**Returns:** int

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

* namespace [com.aspose.cad.fileformats.dwf](../../com.aspose.cad.fileformats.dwf/)
* assembly [Aspose.CAD](../../)

