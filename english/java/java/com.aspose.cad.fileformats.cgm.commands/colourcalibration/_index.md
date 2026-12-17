---
title: "ColourCalibration Class"
linktitle: "ColourCalibration"
articleTitle: "ColourCalibration"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.ColourCalibration class. Class=1, Element=20"
type: docs
weight: 500
url: "/java/com.aspose.cad.fileformats.cgm.commands/colourcalibration/"
keywords: "ColourCalibration, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ColourCalibration class

Class=1, Element=20

```java
public class ColourCalibration extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [ColourCalibration](#constructor)(CgmFile) | Initializes a new instance of the ColourCalibration class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getBa](#getba)() |  |
| [getBb](#getbb)() |  |
| [getBc](#getbc)() |  |
| [getCalibrationSelection](#getcalibrationselection)() |  |
| [getClass](#getclass)() |  |
| [getCmykGridLocations](#getcmykgridlocations)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getGa](#getga)() |  |
| [getGb](#getgb)() |  |
| [getGc](#getgc)() |  |
| [getLookupB](#getlookupb)() |  |
| [getLookupG](#getlookupg)() |  |
| [getLookupR](#getlookupr)() |  |
| [getNumberOfGridLocations](#getnumberofgridlocations)() |  |
| [getRa](#getra)() |  |
| [getRb](#getrb)() |  |
| [getRc](#getrc)() |  |
| [getReferenceX](#getreferencex)() |  |
| [getReferenceY](#getreferencey)() |  |
| [getReferenceZ](#getreferencez)() |  |
| [getTableEntries](#gettableentries)() |  |
| [getXb](#getxb)() |  |
| [getXg](#getxg)() |  |
| [getXr](#getxr)() |  |
| [getXyzGridLocations](#getxyzgridlocations)() |  |
| [getYb](#getyb)() |  |
| [getYg](#getyg)() |  |
| [getYr](#getyr)() |  |
| [getZb](#getzb)() |  |
| [getZg](#getzg)() |  |
| [getZr](#getzr)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setBa](#setba)(double) |  |
| [setBb](#setbb)(double) |  |
| [setBc](#setbc)(double) |  |
| [setCalibrationSelection](#setcalibrationselection)(int) |  |
| [setCmykGridLocations](#setcmykgridlocations)(List&lt;?&gt;) |  |
| [setGa](#setga)(double) |  |
| [setGb](#setgb)(double) |  |
| [setGc](#setgc)(double) |  |
| [setLookupB](#setlookupb)(List&lt;Tuple&lt;Double,Double&gt;&gt;) |  |
| [setLookupG](#setlookupg)(List&lt;Tuple&lt;Double,Double&gt;&gt;) |  |
| [setLookupR](#setlookupr)(List&lt;Tuple&lt;Double,Double&gt;&gt;) |  |
| [setNumberOfGridLocations](#setnumberofgridlocations)(int) |  |
| [setRa](#setra)(double) |  |
| [setRb](#setrb)(double) |  |
| [setRc](#setrc)(double) |  |
| [setReferenceX](#setreferencex)(double) |  |
| [setReferenceY](#setreferencey)(double) |  |
| [setReferenceZ](#setreferencez)(double) |  |
| [setTableEntries](#settableentries)(int) |  |
| [setXb](#setxb)(double) |  |
| [setXg](#setxg)(double) |  |
| [setXr](#setxr)(double) |  |
| [setXyzGridLocations](#setxyzgridlocations)(List&lt;Tuple3&lt;Double,Double,Double&gt;&gt;) |  |
| [setYb](#setyb)(double) |  |
| [setYg](#setyg)(double) |  |
| [setYr](#setyr)(double) |  |
| [setZb](#setzb)(double) |  |
| [setZg](#setzg)(double) |  |
| [setZr](#setzr)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### ColourCalibration(CgmFile) {#constructor}

Initializes a new instance of the ColourCalibration class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBa() {#getba}

```java
public final double getBa()
```

**Returns:** double

### getBb() {#getbb}

```java
public final double getBb()
```

**Returns:** double

### getBc() {#getbc}

```java
public final double getBc()
```

**Returns:** double

### getCalibrationSelection() {#getcalibrationselection}

```java
public final int getCalibrationSelection()
```

**Returns:** int

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCmykGridLocations() {#getcmykgridlocations}

```java
public final <T> List<T> getCmykGridLocations()
```

**Returns:** <T> List<T>

### getGa() {#getga}

```java
public final double getGa()
```

**Returns:** double

### getGb() {#getgb}

```java
public final double getGb()
```

**Returns:** double

### getGc() {#getgc}

```java
public final double getGc()
```

**Returns:** double

### getLookupB() {#getlookupb}

```java
public final List<Tuple<Double,Double>> getLookupB()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Tuple](../../../com.aspose.cad/tuple/)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html), [Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>>

### getLookupG() {#getlookupg}

```java
public final List<Tuple<Double,Double>> getLookupG()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Tuple](../../../com.aspose.cad/tuple/)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html), [Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>>

### getLookupR() {#getlookupr}

```java
public final List<Tuple<Double,Double>> getLookupR()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Tuple](../../../com.aspose.cad/tuple/)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html), [Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>>

### getNumberOfGridLocations() {#getnumberofgridlocations}

```java
public final int getNumberOfGridLocations()
```

**Returns:** int

### getRa() {#getra}

```java
public final double getRa()
```

**Returns:** double

### getRb() {#getrb}

```java
public final double getRb()
```

**Returns:** double

### getRc() {#getrc}

```java
public final double getRc()
```

**Returns:** double

### getReferenceX() {#getreferencex}

```java
public final double getReferenceX()
```

**Returns:** double

### getReferenceY() {#getreferencey}

```java
public final double getReferenceY()
```

**Returns:** double

### getReferenceZ() {#getreferencez}

```java
public final double getReferenceZ()
```

**Returns:** double

### getTableEntries() {#gettableentries}

```java
public final int getTableEntries()
```

**Returns:** int

### getXb() {#getxb}

```java
public final double getXb()
```

**Returns:** double

### getXg() {#getxg}

```java
public final double getXg()
```

**Returns:** double

### getXr() {#getxr}

```java
public final double getXr()
```

**Returns:** double

### getXyzGridLocations() {#getxyzgridlocations}

```java
public final List<Tuple3<Double,Double,Double>> getXyzGridLocations()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Tuple3](../../../com.aspose.cad/tuple3/)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html), [Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html), [Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>>

### getYb() {#getyb}

```java
public final double getYb()
```

**Returns:** double

### getYg() {#getyg}

```java
public final double getYg()
```

**Returns:** double

### getYr() {#getyr}

```java
public final double getYr()
```

**Returns:** double

### getZb() {#getzb}

```java
public final double getZb()
```

**Returns:** double

### getZg() {#getzg}

```java
public final double getZg()
```

**Returns:** double

### getZr() {#getzr}

```java
public final double getZr()
```

**Returns:** double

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

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### setBa(double) {#setba}

```java
public final void setBa(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setBb(double) {#setbb}

```java
public final void setBb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setBc(double) {#setbc}

```java
public final void setBc(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setCalibrationSelection(int) {#setcalibrationselection}

```java
public final void setCalibrationSelection(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setCmykGridLocations(List&lt;?&gt;) {#setcmykgridlocations}

```java
public final void setCmykGridLocations(List<?> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<?> |  |

### setGa(double) {#setga}

```java
public final void setGa(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setGb(double) {#setgb}

```java
public final void setGb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setGc(double) {#setgc}

```java
public final void setGc(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setLookupB(List&lt;Tuple&lt;Double,Double&gt;&gt;) {#setlookupb}

```java
public final void setLookupB(List<Tuple<Double,Double>> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Tuple<Double,Double>> |  |

### setLookupG(List&lt;Tuple&lt;Double,Double&gt;&gt;) {#setlookupg}

```java
public final void setLookupG(List<Tuple<Double,Double>> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Tuple<Double,Double>> |  |

### setLookupR(List&lt;Tuple&lt;Double,Double&gt;&gt;) {#setlookupr}

```java
public final void setLookupR(List<Tuple<Double,Double>> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Tuple<Double,Double>> |  |

### setNumberOfGridLocations(int) {#setnumberofgridlocations}

```java
public final void setNumberOfGridLocations(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setRa(double) {#setra}

```java
public final void setRa(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setRb(double) {#setrb}

```java
public final void setRb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setRc(double) {#setrc}

```java
public final void setRc(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setReferenceX(double) {#setreferencex}

```java
public final void setReferenceX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setReferenceY(double) {#setreferencey}

```java
public final void setReferenceY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setReferenceZ(double) {#setreferencez}

```java
public final void setReferenceZ(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTableEntries(int) {#settableentries}

```java
public final void setTableEntries(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setXb(double) {#setxb}

```java
public final void setXb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setXg(double) {#setxg}

```java
public final void setXg(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setXr(double) {#setxr}

```java
public final void setXr(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setXyzGridLocations(List&lt;Tuple3&lt;Double,Double,Double&gt;&gt;) {#setxyzgridlocations}

```java
public final void setXyzGridLocations(List<Tuple3<Double,Double,Double>> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Tuple3<Double,Double,Double>> |  |

### setYb(double) {#setyb}

```java
public final void setYb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setYg(double) {#setyg}

```java
public final void setYg(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setYr(double) {#setyr}

```java
public final void setYr(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setZb(double) {#setzb}

```java
public final void setZb(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setZg(double) {#setzg}

```java
public final void setZg(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setZr(double) {#setzr}

```java
public final void setZr(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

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

### writeAsBinary(IBinaryWriter) {#writeasbinary}

Writes/exports the command as binary mode

```java
public void writeAsBinary(IBinaryWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IBinaryWriter | The writer to write the binary content to. |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

