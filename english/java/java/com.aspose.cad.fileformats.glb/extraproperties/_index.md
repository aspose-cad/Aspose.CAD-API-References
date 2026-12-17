---
title: "ExtraProperties Class"
linktitle: "ExtraProperties"
articleTitle: "ExtraProperties"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.ExtraProperties class. Represents the base class for all glTF 2 Schema objects. Defines the `Extras`(ExtraProperties.getExtras..."
type: docs
weight: 180
url: "/java/com.aspose.cad.fileformats.glb/extraproperties/"
keywords: "ExtraProperties, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ExtraProperties class

Represents the base class for all glTF 2 Schema objects.

Defines the `Extras`([`ExtraProperties.getExtras()`](./getextras/)/[`ExtraProperties.setExtras(JsonContent)`](./setextras/)) property for every glTF object.

```java
public abstract class ExtraProperties extends JsonSerializable implements com.aspose.cad_internal.fileformats.glb.IExtraProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [ExtraProperties](#constructor)(JsonSerializable) | Initializes a new instance of the ExtraProperties class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](#getextras)() | Returns the extras content of this instance. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](#removeextensions)(T) |  |
| [removeExtensions](#removeextensions_1)(Class&lt;T&gt;) |  |
| [setExtension](#setextension)(T) |  |
| [setExtras](#setextras)(JsonContent) | Sets the extras content of this instance. |
| [toString](#tostring)() |  |
| [useExtension](#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ExtraProperties(JsonSerializable) {#constructor}

Initializes a new instance of the ExtraProperties class.

| Parameter | Type | Description |
| --- | --- | --- |
| node | JsonSerializable |  |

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

### getExtension(Class&lt;T&gt;) {#getextension}

```java
public final <T extends JsonSerializable> T getExtension(Class<T> typeOfT)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfT | Class<T> |  |

**Returns:** <T extends JsonSerializable> T

### getExtensions() {#getextensions}

Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericCollection<JsonSerializable> getExtensions()
```

**Returns:** a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances.

### getExtras() {#getextras}

Returns the extras content of this instance.

```java
public final JsonContent getExtras()
```

**Returns:** the extras content of this instance.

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

### removeExtensions(T) {#removeextensions}

```java
public final <T extends JsonSerializable> void removeExtensions(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T |  |

**Returns:** <T extends JsonSerializable> void

### removeExtensions(Class&lt;T&gt;) {#removeextensions_1}

```java
public final <T extends JsonSerializable> void removeExtensions(Class<T> typeOfT)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfT | Class<T> |  |

**Returns:** <T extends JsonSerializable> void

### setExtension(T) {#setextension}

```java
public final <T extends JsonSerializable> void setExtension(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T |  |

**Returns:** <T extends JsonSerializable> void

### setExtras(JsonContent) {#setextras}

Sets the extras content of this instance.

```java
public final void setExtras(JsonContent value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonContent | the extras content of this instance. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useExtension(Class&lt;T&gt;) {#useextension}

```java
public final <T extends JsonSerializable> T useExtension(Class<T> typeOfT)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfT | Class<T> |  |

**Returns:** <T extends JsonSerializable> T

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

* class [JsonSerializable](../../com.aspose.cad.fileformats.glb.io/jsonserializable/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

