---
title: "BaseBuilder Class"
linktitle: "BaseBuilder"
articleTitle: "BaseBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.geometry.BaseBuilder class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.geometry/basebuilder/"
keywords: "BaseBuilder, com.aspose.cad.fileformats.glb.geometry, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BaseBuilder class



```java
public abstract class BaseBuilder
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtras](#getextras)() | Returns the custom data of this object. |
| [getName](#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtras](#setextras)(JsonContent) | Sets the custom data of this object. |
| [setName](#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getExtras() {#getextras}

Returns the custom data of this object.

```java
public final JsonContent getExtras()
```

**Returns:** the custom data of this object.

### getName() {#getname}

Returns the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`BaseBuilder.getName()`](./getname/)/[`BaseBuilder.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public final String getName()
```

**Returns:** the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`BaseBuilder.getName()`](./getname/)/[`BaseBuilder.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead.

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

### setExtras(JsonContent) {#setextras}

Sets the custom data of this object.

```java
public final void setExtras(JsonContent value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonContent | the custom data of this object. |

### setName(String) {#setname}

Sets the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`BaseBuilder.getName()`](./getname/)/[`BaseBuilder.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`BaseBuilder.getName()`](./getname/)/[`BaseBuilder.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead. |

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

* namespace [com.aspose.cad.fileformats.glb.geometry](../../com.aspose.cad.fileformats.glb.geometry/)
* assembly [Aspose.CAD](../../)

