---
title: "CadParameter Class"
linktitle: "CadParameter"
articleTitle: "CadParameter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadparameters.CadParameter class. Parameter generic base class"
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.cad.cadparameters/cadparameter/"
keywords: "CadParameter, com.aspose.cad.fileformats.cad.cadparameters, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadParameter class

Parameter generic base class

```java
public abstract class CadParameter
```

## Constructors

| Name | Description |
| --- | --- |
| [CadParameter](#constructor)(int) | Initializes a new instance of the `CadParameter` class. |
| [CadParameter](#constructor_1)() | Initializes a new instance of the `CadParameter` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getType](#gettype)() | Returns the type. |
| [hashCode](#hashcode)() |  |
| [init](#init)(int, CadCodeValue) | Initialize the specified type. |
| [init](#init_1)(int, Object) | Initialize the specified type. |
| abstract [init](#init_2)(CadCodeValue) | Initialize the specified value. |
| abstract [init](#init_3)(Object) | Initialize the specified value. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadParameter(int) {#constructor}

Initializes a new instance of the [`CadParameter`](../cadparameter/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | The type of the parameter. |

### CadParameter() {#constructor_1}

Initializes a new instance of the [`CadParameter`](../cadparameter/) class.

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

### getType() {#gettype}

Returns the type.

```java
public final int getType()
```

**Returns:** The type.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### init(int, CadCodeValue) {#init}

Initialize the specified type.

```java
public final void init(int type, CadCodeValue value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | The type of the parameter. |
| value | CadCodeValue | The value of the parameter. |

### init(int, Object) {#init_1}

Initialize the specified type.

```java
public final void init(int type, Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | The type of the parameter. |
| value | Object | The value of the parameter. |

### init(CadCodeValue) {#init_2}

Initialize the specified value.

```java
public abstract void init(CadCodeValue value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadCodeValue | The value of the parameter. |

### init(Object) {#init_3}

Initialize the specified value.

```java
public abstract void init(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The value of the parameter. |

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

* namespace [com.aspose.cad.fileformats.cad.cadparameters](../../com.aspose.cad.fileformats.cad.cadparameters/)
* assembly [Aspose.CAD](../../)

