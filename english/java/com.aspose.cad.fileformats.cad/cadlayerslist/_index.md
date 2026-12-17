---
title: "CadLayersList Class"
linktitle: "CadLayersList"
articleTitle: "CadLayersList"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadLayersList class. Layer tables list Since the name is not unique, we use List as a container"
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.cad/cadlayerslist/"
keywords: "CadLayersList, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadLayersList class

Layer tables list Since the name is not unique, we use List as a container

```java
public class CadLayersList extends NonGenericList implements com.aspose.ms.System.ICloneable, com.aspose.cad_internal.dxf.core.fileformats.cad.ICadSymbolTableGroupCodes
```

## Constructors

| Name | Description |
| --- | --- |
| [CadLayersList](#constructor)() | Initializes a new instance of the `CadLayersList` class. |

## Methods

| Name | Description |
| --- | --- |
| [addItem](../../com.aspose.cad/nongenericlist/#additem)(Object) | Adds an item to the `java.util.List`. |
| [addRange](#addrange)(CadLayerTable[]) | Adds the range of the objects to container. |
| [clear](../../com.aspose.cad/nongenericlist/#clear)() | Removes all items from the `IList`. |
| [contains](../../com.aspose.cad/nongenericlist/#contains)(Object) | Determines whether the `IList` contains a specific value. |
| [copyTo](../../com.aspose.cad/nongenericlist/#copyto)(Array, int) | Copies the elements of this collection to an `Array`, starting at a particular array index. |
| [deepClone](#deepclone)() | The clone. |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](#getapplicationcodescontainer)() | Returns the application codes container. |
| [getCadSymbolTableGroupCodes](#getcadsymboltablegroupcodes)() | Returns the cad symbol table group codes. |
| [getClass](#getclass)() |  |
| [getLayer](#getlayer)(String) | Returns list of layers by name. |
| [getLayersNames](#getlayersnames)() | Returns the layers names. |
| [getSyncRoot](../../com.aspose.cad/nongenericlist/#getsyncroot)() | Returns an object that can be used to synchronize access to this collection. |
| [get_Item](../../com.aspose.cad/nongenericlist/#get_item)(int) | Returns the element at the specified index. |
| [hashCode](#hashcode)() |  |
| [indexOf](../../com.aspose.cad/nongenericlist/#indexof)(Object) | Determines the index of a specific item in the `IList`. |
| [insertItem](../../com.aspose.cad/nongenericlist/#insertitem)(int, Object) | Inserts an item to the `java.util.List` at the specified index. |
| [isFixedSize](../../com.aspose.cad/nongenericlist/#isfixedsize)() | Returns a value indicating whether the `IList` has a fixed size. |
| [isReadOnly](../../com.aspose.cad/nongenericlist/#isreadonly)() | Returns a value indicating whether the `IList` is read-only. |
| [isSynchronized](../../com.aspose.cad/nongenericlist/#issynchronized)() | Returns a value indicating whether access to this collection is synchronized (thread safe). |
| [iterator](../../com.aspose.cad/nongenericlist/#iterator)() | Returns an enumerator that iterates through a collection. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeAt](../../com.aspose.cad/nongenericlist/#removeat)(int) | Removes the `IList` item at the specified index. |
| [removeItem](../../com.aspose.cad/nongenericlist/#removeitem)(Object) | Removes the first occurrence of a specific object from the `java.util.List`. |
| [setApplicationCodesContainer](#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application codes container. |
| [setCadSymbolTableGroupCodes](#setcadsymboltablegroupcodes)(CadSymbolTableGroupCodes) | Sets the cad symbol table group codes. |
| [set_Item](../../com.aspose.cad/nongenericlist/#set_item)(int, Object) | Sets the element at the specified index. |
| [size](../../com.aspose.cad/nongenericlist/#size)() | Gets the number of elements contained in the `T:System.Collections.ICollection`. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadLayersList() {#constructor}

Initializes a new instance of the [`CadLayersList`](../cadlayerslist/) class.

### addRange(CadLayerTable[]) {#addrange}

Adds the range of the objects to container.

```java
public void addRange(CadLayerTable[] objects)
```

| Parameter | Type | Description |
| --- | --- | --- |
| objects | CadLayerTable[] | The objects array. |

### deepClone() {#deepclone}

The clone.

```java
public Object deepClone()
```

**Returns:** The `object`.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicationCodesContainer() {#getapplicationcodescontainer}

Returns the application codes container.

```java
public CadApplicationCodesContainer getApplicationCodesContainer()
```

**Returns:** The application codes container.

### getCadSymbolTableGroupCodes() {#getcadsymboltablegroupcodes}

Returns the cad symbol table group codes.

```java
public final CadSymbolTableGroupCodes getCadSymbolTableGroupCodes()
```

**Returns:** The cad symbol table group codes.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLayer(String) {#getlayer}

Returns list of layers by name.

```java
public CadLayerTable getLayer(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name parameter. |

**Returns:** The list of [`CadLayerTable`](../../com.aspose.cad.fileformats.cad.cadtables/cadlayertable/)

### getLayersNames() {#getlayersnames}

Returns the layers names.

```java
public List<String> getLayersNames()
```

**Returns:** The list of [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true)layers names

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

### setApplicationCodesContainer(CadApplicationCodesContainer) {#setapplicationcodescontainer}

Sets the application codes container.

```java
public void setApplicationCodesContainer(CadApplicationCodesContainer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadApplicationCodesContainer | The application codes container. |

### setCadSymbolTableGroupCodes(CadSymbolTableGroupCodes) {#setcadsymboltablegroupcodes}

Sets the cad symbol table group codes.

```java
public final void setCadSymbolTableGroupCodes(CadSymbolTableGroupCodes value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadSymbolTableGroupCodes | The cad symbol table group codes. |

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

* class [NonGenericList](../../com.aspose.cad/nongenericlist/)
* namespace [com.aspose.cad.fileformats.cad](../../com.aspose.cad.fileformats.cad/)
* assembly [Aspose.CAD](../../)

