---
title: "Source Class"
linktitle: "Source"
articleTitle: "Source"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Source class. The source. The source element declares a data repository that provides values according..."
type: docs
weight: 1080
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/source/"
keywords: "Source, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Source class

The source.
The source element declares a data repository that provides values according to the semantics of an input element that refers to it.

```java
public class Source extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Source](#constructor)() | Initializes a new instance of the Source class. |
| [Source](#constructor_1)() | Initializes a new instance of the Source class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAsset](#getasset)() | Returns the asset. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getId](#getid)() | Returns the id. |
| [getItem](#getitem)() | Returns the source item. |
| [getName](#getname)() | Returns the name. |
| abstract [getStreamContainer](#getstreamcontainer)() | Returns the stream container. |
| [getTechnique](#gettechnique)() | Returns the technique. This element may contain any number of non-common profile techniques. |
| [getTechniqueCommon](#gettechniquecommon)() | Returns the technique common. The technique common specifies the common method for accessing this source element's data. |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [setAsset](#setasset)(Asset) | Sets the asset. |
| [setId](#setid)(String) | Sets the id. |
| [setItem](#setitem)(Object) | Sets the source item. |
| [setName](#setname)(String) | Sets the name. |
| [setTechnique](#settechnique)(Technique[]) | Sets the technique. This element may contain any number of non-common profile techniques. |
| [setTechniqueCommon](#settechniquecommon)(TechniqueCommon) | Sets the technique common. The technique common specifies the common method for accessing this source element's data. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Source() {#constructor}

Initializes a new instance of the Source class.

### Source() {#constructor_1}

Initializes a new instance of the Source class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset.

```java
public final Asset getAsset()
```

**Returns:** the asset.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getId() {#getid}

Returns the id.

```java
public final String getId()
```

**Returns:** the id.

### getItem() {#getitem}

Returns the source item.

```java
public final Object getItem()
```

**Returns:** the source item.

### getName() {#getname}

Returns the name.

```java
public final String getName()
```

**Returns:** the name.

### getStreamContainer() {#getstreamcontainer}

Returns the stream container.

```java
public abstract StreamContainer getStreamContainer()
```

**Returns:** the stream container.

Use with caution. You will need to dispose the stream container after retrieval.

### getTechnique() {#gettechnique}

Returns the technique. This element may contain any number of non-common profile techniques.

```java
public final Technique[] getTechnique()
```

**Returns:** the technique. This element may contain any number of non-common profile techniques.

### getTechniqueCommon() {#gettechniquecommon}

Returns the technique common. The technique common specifies the common method for accessing this source element's data.

```java
public final TechniqueCommon getTechniqueCommon()
```

**Returns:** the technique common. The technique common specifies the common method for accessing this source element's data.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setAsset(Asset) {#setasset}

Sets the asset.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | the asset. |

### setId(String) {#setid}

Sets the id.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. |

### setItem(Object) {#setitem}

Sets the source item.

```java
public final void setItem(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The value to set. |

### setName(String) {#setname}

Sets the name.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. |

### setTechnique(Technique[]) {#settechnique}

Sets the technique. This element may contain any number of non-common profile techniques.

```java
public final void setTechnique(Technique[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Technique[] | the technique. This element may contain any number of non-common profile techniques. |

### setTechniqueCommon(TechniqueCommon) {#settechniquecommon}

Sets the technique common. The technique common specifies the common method for accessing this source element's data.

```java
public final void setTechniqueCommon(TechniqueCommon value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TechniqueCommon | the technique common. The technique common specifies the common method for accessing this source element's data. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

