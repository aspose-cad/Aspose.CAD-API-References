---
title: "CadHeader Class"
linktitle: "CadHeader"
articleTitle: "CadHeader"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadHeader class. Class describing Cad header"
type: docs
weight: 670
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadheader/"
keywords: "CadHeader, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadHeader class

Class describing Cad header

```java
public class CadHeader
```

## Constructors

| Name | Description |
| --- | --- |
| [CadHeader](#constructor)() | Initializes a new instance of the `CadHeader` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAcadVersion](#getacadversion)() | Returns the acad version. |
| [getAppInfo](#getappinfo)() | Returns the (DWG) app information. |
| [getClass](#getclass)() |  |
| [getHeaderProperties](#getheaderproperties)() | Returns the header properties. |
| [getPropertiesSummaryInfoWrapper](#getpropertiessummaryinfowrapper)() | Returns the summary information wrapper for the CAD header properties. |
| [getSummaryInfo](#getsummaryinfo)() | Returns the (DWG) summary information. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAppInfo](#setappinfo)(AppInfoData) | Sets the (DWG) app information. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Other Members

| Name | Description |
| --- | --- |
| class [SummaryInfoWrapper](../../com.aspose.cad.fileformats.cad.cadobjects/cadheader.summaryinfowrapper) | The summary info wrapper for Cad (Dxf and Dwg) header. |

### CadHeader() {#constructor}

Initializes a new instance of the `CadHeader` class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAcadVersion() {#getacadversion}

Returns the acad version.

```java
public CadAcadVersion getAcadVersion()
```

**Returns:** The acad version.

### getAppInfo() {#getappinfo}

Returns the (DWG) app information.

```java
public final AppInfoData getAppInfo()
```

**Returns:** the (DWG) app information.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getHeaderProperties() {#getheaderproperties}

Returns the header properties.

```java
public Map<CadHeaderAttribute,List<CadParameter>> getHeaderProperties()
```

**Returns:** The header properties.

### getPropertiesSummaryInfoWrapper() {#getpropertiessummaryinfowrapper}

Returns the summary information wrapper for the CAD header properties.

```java
public final CadHeader.SummaryInfoWrapper getPropertiesSummaryInfoWrapper()
```

**Returns:** the summary information wrapper for the CAD header properties

### getSummaryInfo() {#getsummaryinfo}

Returns the (DWG) summary information.

```java
public final SummaryInfoData getSummaryInfo()
```

**Returns:** The summary information.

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

### setAppInfo(AppInfoData) {#setappinfo}

Sets the (DWG) app information.

```java
public final void setAppInfo(AppInfoData value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AppInfoData | The value to set. |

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

