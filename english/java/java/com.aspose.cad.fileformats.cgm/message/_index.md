---
title: "Message Class"
linktitle: "Message"
articleTitle: "Message"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.Message class."
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.cgm/message/"
keywords: "Message, com.aspose.cad.fileformats.cgm, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Message class



```java
public class Message
```

## Constructors

| Name | Description |
| --- | --- |
| [Message](#constructor)(Severity, ClassCode, int, String, String) | Initialize a new message |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCommandDescription](#getcommanddescription)() |  |
| [getElementClass](#getelementclass)() |  |
| [getElementId](#getelementid)() |  |
| [getSeverity](#getseverity)() |  |
| [getText](#gettext)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Message(Severity, ClassCode, int, String, String) {#constructor}

Initialize a new message

| Parameter | Type | Description |
| --- | --- | --- |
| severity | Severity | The severity of the message |
| elementClass | ClassCode | The corresponding element class |
| elementId | int | The corresponding element ID |
| message | String | A message |
| commandDescription | String | The command description (optional), typically the output of the ToString() method for the command |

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

### getCommandDescription() {#getcommanddescription}

```java
public final String getCommandDescription()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getElementClass() {#getelementclass}

```java
public final ClassCode getElementClass()
```

**Returns:** [ClassCode](../../../com.aspose.cad.fileformats.cgm.enums/classcode/)

### getElementId() {#getelementid}

```java
public final int getElementId()
```

**Returns:** int

### getSeverity() {#getseverity}

```java
public final Severity getSeverity()
```

**Returns:** [Severity](../../../com.aspose.cad.fileformats.cgm.enums/severity/)

### getText() {#gettext}

```java
public final String getText()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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

* namespace [com.aspose.cad.fileformats.cgm](../../com.aspose.cad.fileformats.cgm/)
* assembly [Aspose.CAD](../../)

