---
title: "TiffTags Class"
linktitle: "TiffTags"
articleTitle: "TiffTags"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.enums.TiffTags class. The tiff tag enum."
type: docs
weight: 170
url: "/java/com.aspose.cad.fileformats.tiff.enums/tifftags/"
keywords: "TiffTags, com.aspose.cad.fileformats.tiff.enums, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffTags class

The tiff tag enum.

```java
public final class TiffTags extends com.aspose.ms.System.Enum
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static Artist | Creator of image. |
| static BadFaxLines | Lines with wrong pixel count. |
| static BitsPerSample | Bits per channel (sample). |
| static CellLength | [obsoleted by TIFF rev. 5.0]` ` Dithering matrix height. |
| static CellWidth | [obsoleted by TIFF rev. 5.0]` ` Dithering matrix width. |
| static CleanFaxData | Regenerated line info. |
| static ClipPath | ClipPath. Introduced post TIFF rev 6.0 by Adobe TIFF technote 2. |
| static ColorMap | RGB map for pallette image. |
| static ColorResponseUnit | [obsoleted by TIFF rev. 6.0]` ` Color curve accuracy. |
| static Compression | Data compression technique. |
| static ConsecutiveBadFaxLines | Max consecutive bad lines. |
| static Copyright | Copyright string. This tag is listed in the TIFF rev. 6.0 w/ unknown ownership. |
| static DateTime | Creation date and time. |
| static DocumentName | Name of document which holds for image. |
| static DotRange | 0% and 100% dot codes. |
| static ExifIfdPointer | A pointer to the Exif IFD. |
| static ExtraSamples | Information about extra samples. |
| static FillOrder | Data order within a byte. |
| static FreeByteCounts | [obsoleted by TIFF rev. 5.0]` ` Sizes of free blocks. |
| static FreeOffsets | [obsoleted by TIFF rev. 5.0]` ` Byte offset to free block. |
| static GrayResponseCurve | [obsoleted by TIFF rev. 6.0]` ` Gray scale response curve. |
| static GrayResponseUnit | [obsoleted by TIFF rev. 6.0]` ` Gray scale curve accuracy. |
| static HalftoneHints | Highlight + shadow info. |
| static HostComputer | Machine where created. |
| static IccProfile | The embedded ICC device profile |
| static ImageDescription | Information about image. |
| static ImageLength | Image height in pixels. |
| static ImageWidth | Image width in pixels. |
| static Indexed | Indexed. Introduced post TIFF rev 6.0 by Adobe TIFF Technote 3. |
| static InkNames | ASCII names of inks. |
| static InkSet | Inks in separated image. |
| static JpegACtables | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` AC coefficient offsets. |
| static JpegDCtables | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` DCT table offsets. |
| static JpegInerchangeFormat | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` Pointer to SOI marker. |
| static JpegInterchangeFormatLength | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` JFIF stream length |
| static JpegLosslessPredictors | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` Lossless proc predictor. |
| static JpegPointTransform | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` Lossless point transform. |
| static JpegProc | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` JPEG processing algorithm. |
| static JpegQTables | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` Q matrice offsets. |
| static JpegRestartInterval | [obsoleted by Technical Note #2 which specifies a revised JPEG-in-TIFF scheme]` ` Restart interval length. |
| static JpegTables | JPEG table stream. Introduced post TIFF rev 6.0. |
| static Make | Scanner manufacturer name. |
| static MaxSampleValue | [obsoleted by TIFF rev. 5.0]` ` Maximum sample value. |
| static MinSampleValue | [obsoleted by TIFF rev. 5.0]` ` Minimum sample value. |
| static Model | Scanner model name/number. |
| static NumberOfInks | Number of inks. |
| static OpiImageid | OPI ImageID. Introduced post TIFF rev 6.0 by Adobe TIFF technote. |
| static OpiProxy | OPI Proxy. Introduced post TIFF rev 6.0 by Adobe TIFF technote. |
| static Orientation | [obsoleted by TIFF rev. 5.0]` ` Image orientation. |
| static OsubfileType | [obsoleted by TIFF rev. 5.0]` ` Kind of data in subfile. |
| static PageName | Page name image is from. |
| static PageNumber | Page numbers of multi-page. |
| static Photometric | Photometric interpretation. |
| static PhotoshopResources | Photoshop image resources. |
| static PlanarConfig | Storage organization. |
| static Predictor | Prediction scheme w/ LZW. |
| static PrimaryChromaticities | Primary chromaticities. |
| static ReferenceBlackWhite | Colorimetry info. |
| static Refpts | Image reference points. Private tag registered to Island Graphics. |
| static ResolutionUnit | Units of resolutions. |
| static RowsPerStrip | Rows per strip of data. |
| static SampleFormat | Data sample format. |
| static SamplesPerPixel | Samples per pixel. |
| static SmaxSampleValue | Variable MaxSampleValue. |
| static SminSampleValue | Variable MinSampleValue. |
| static Software | Name & release. |
| static StripByteCounts | Bytes counts for strips. |
| static StripOffsets | Offsets to data strips. |
| static SubFileType | Subfile data descriptor. |
| static SubIfd | Subimage descriptors. |
| static T4Options | TIFF 6.0 proper name alias for GROUP3OPTIONS. Options for CCITT Group 3 fax encoding. 32 flag bits. |
| static T6Options | Options for CCITT Group 4 fax encoding. 32 flag bits. TIFF 6.0 proper name alias for GROUP4OPTIONS. |
| static TargetPrinter | Separation target. |
| static Thresholding | [obsoleted by TIFF rev. 5.0]` ` Thresholding used on data. |
| static TileByteCounts | Byte counts for tiles. |
| static TileLength | Tile height in pixels. |
| static TileOffsets | Offsets to data tiles. |
| static TileWidth | Tile width in pixels. |
| static TransferFunction | Colorimetry info. |
| static TransferRange | Variable TransferRange |
| static WhitePoint | Image white point. |
| static XPAuthor | Image Author, used by Windows Explorer. The [`TiffTags.XPAuthor`](./xpauthor/) is ignored by Windows Explorer if the [`TiffTags.Artist`](./artist/) tag exists. |
| static XPComment | Comment on image, used by Windows Explorer. |
| static XPKeywords | Image Keywords, used by Windows Explorer. |
| static XPSubject | Subject image, used by Windows Explorer. |
| static XPTitle | Information about image, used by Windows Explorer. The [`TiffTags.XPTitle`](./xptitle/) is ignored by Windows Explorer if the [`TiffTags.ImageDescription`](./imagedescription/) tag exists. |
| static Xclippathunits | XClipPathUnits. Introduced post TIFF rev 6.0 by Adobe TIFF technote 2. |
| static XmlPacket | XML packet. Introduced post TIFF rev 6.0 by Adobe XMP Specification, January 2004. |
| static Xposition | X page offset of image lhs. |
| static Xresolution | Pixels/resolution in x. |
| static YcbcrCoefficients | From RGB to YCbCr transform. |
| static YcbcrPositioning | Subsample positioning. |
| static YcbcrSubSampling | YCbCr subsampling factors. |
| static Yclippathunits | YClipPathUnits. Introduced post TIFF rev 6.0 by Adobe TIFF technote 2. |
| static Yposition | Y page offset of image lhs. |
| static Yresolution | Pixels/resolution in y. |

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

* namespace [com.aspose.cad.fileformats.tiff.enums](../../com.aspose.cad.fileformats.tiff.enums/)
* assembly [Aspose.CAD](../../)

