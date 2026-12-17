---
title: "TiffOptions Class"
linktitle: "TiffOptions"
articleTitle: "TiffOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.TiffOptions class. The tiff file format options. Note that width and height tags will get overwritten on image creation by width ..."
type: docs
weight: 540
url: "/java/com.aspose.cad.imageoptions/tiffoptions/"
keywords: "TiffOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffOptions class

The tiff file format options. Note that width and height tags will get overwritten on image creation by width and height parameters so there is no need to specify them directly. Note that many options return a default value but that does not mean that this option is set explicitly as a tag value. To verify the tag is present use Tags property or the corresponding IsTagPresent method.

```java
public class TiffOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffOptions](#constructor)(TiffExpectedFormat, int) | Initializes a new instance of the `TiffOptions` class. |
| [TiffOptions](#constructor_1)(TiffExpectedFormat) | Initializes a new instance of the `TiffOptions` class. By default little endian convention is used. |
| [TiffOptions](#constructor_2)() | Initializes a new instance of the `TiffOptions` class. By default little endian convention is used. No compression. Rgb profile |
| [TiffOptions](#constructor_3)(TiffOptions) | Initializes a new instance of the `TiffOptions` class. |
| [TiffOptions](#constructor_4)(TiffDataType[]) | Initializes a new instance of the `TiffOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [addTag](#addtag)(TiffDataType) | Adds a new tag. |
| [addTags](#addtags)(TiffDataType[]) | Adds the tags. |
| [equals](#equals)(Object) |  |
| [getAlphaStorage](#getalphastorage)() | Returns the alpha storage option. Values other than `TiffAlphaStorage.Unspecified` are used when more than three samples per pixel are defined. |
| [getArtist](#getartist)() | Returns the artist. |
| [getBitsPerPixel](#getbitsperpixel)() | Returns the bits per pixel. |
| [getBitsPerSample](#getbitspersample)() | Returns the bits per sample. |
| [getByteOrder](#getbyteorder)() | Returns a value indicating the tiff byte order. |
| [getClass](#getclass)() |  |
| [getColorMap](#getcolormap)() | Returns the color map. |
| [getCompression](#getcompression)() | Returns the compression. |
| [getCopyright](#getcopyright)() | Returns the copyright. |
| [getDateTime](#getdatetime)() | Returns the date and time. |
| [getDocumentName](#getdocumentname)() | Returns the name of the document. |
| [getFaxT4Options](#getfaxt4options)() | Returns the fax t4 options. |
| [getFillOrder](#getfillorder)() | Returns the byte bits fill order. |
| [getHalfToneHints](#gethalftonehints)() | Returns the halftone hints. |
| [getIccProfile](#geticcprofile)() | Returns the icc profile stream. |
| [getImageDescription](#getimagedescription)() | Returns the image description. |
| [getImageLength](#getimagelength)() | Returns the image length. |
| [getImageWidth](#getimagewidth)() | Returns the image width. |
| [getInkNames](#getinknames)() | Returns the ink names. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getMaxSampleValue](#getmaxsamplevalue)() | Returns the max sample value. |
| [getMinSampleValue](#getminsamplevalue)() | Returns the min sample value. |
| [getOrientation](#getorientation)() | Returns the orientation. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPageName](#getpagename)() | Returns the page name. |
| [getPageNumber](#getpagenumber)() | Returns the page number tag. |
| [getPalette](#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getPhotometric](#getphotometric)() | Returns the photometric. |
| [getPlanarConfiguration](#getplanarconfiguration)() | Returns the planar configuration. |
| [getPredictor](#getpredictor)() | Returns the predictor for LZW compression. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](#getresolutionsettings)() | Returns the resolution settings. |
| [getResolutionUnit](#getresolutionunit)() | Returns the resolution unit. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getRowsPerStrip](#getrowsperstrip)() | Returns the rows per strip. |
| [getSampleFormat](#getsampleformat)() | Returns the sample format. |
| [getSamplesPerPixel](#getsamplesperpixel)() | Returns the samples per pixel. To change this value, use `setBitsPerSample(int[])`. |
| [getScannerManufacturer](#getscannermanufacturer)() | Returns the scanner manufacturer. |
| [getScannerModel](#getscannermodel)() | Returns the scanner model. |
| [getSmaxSampleValue](#getsmaxsamplevalue)() | Returns the max sample value. The value has a field type which best matches the sample data (Byte, Short or Long type). |
| [getSminSampleValue](#getsminsamplevalue)() | Returns the min sample value. The value has a field type which best matches the sample data (Byte, Short or Long type). |
| [getSoftwareType](#getsoftwaretype)() | Returns the software type. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getStripByteCounts](#getstripbytecounts)() | Returns the strip byte counts. |
| [getStripOffsets](#getstripoffsets)() | Returns the strip offsets. |
| [getSubFileType](#getsubfiletype)() | Returns a general indication of the kind of data contained in this subfile. |
| [getTagByType](#gettagbytype)(int) | Returns the instance of the tag by type. |
| [getTags](#gettags)() | Returns the tags. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTargetPrinter](#gettargetprinter)() | Returns the target printer. |
| [getThreshholding](#getthreshholding)() | Returns the threshholding. |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getTotalPages](#gettotalpages)() | Returns the total pages. |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getValidTagCount](#getvalidtagcount)() | Returns the valid tag count. This is not the total tags count but the number of tags which may be preserved. |
| static [getValidTagsCount](#getvalidtagscount)(TiffDataType[]) | Returns the valid tags count. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getXmpData](#getxmpdata)() | Returns the XMP metadata container. |
| [getXposition](#getxposition)() | Returns the x position. |
| [getXresolution](#getxresolution)() | Returns the x resolution. |
| [getYposition](#getyposition)() | Returns the y position. |
| [getYresolution](#getyresolution)() | Returns the y resolution. |
| [hashCode](#hashcode)() |  |
| [isExtraSamplesPresent](#isextrasamplespresent)() | Returns a value indicating whether the extra samples is present. |
| [isTagPresent](#istagpresent)(int) | Determines whether tag is present in the options or not. |
| [isValid](#isvalid)() | Returns a value indicating whether the `TiffOptions` have been properly configured. Use Validate method as to find the failure reason. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeTag](#removetag)(int) | Removes the tag. |
| [setAlphaStorage](#setalphastorage)(int) | Sets the alpha storage option. Values other than `TiffAlphaStorage.Unspecified` are used when more than three samples per pixel are defined. |
| [setArtist](#setartist)(String) | Sets the artist. |
| [setBitsPerSample](#setbitspersample)(int[]) | Sets the bits per sample. |
| [setByteOrder](#setbyteorder)(int) | Sets a value indicating the tiff byte order. |
| [setColorMap](#setcolormap)(int[]) | Sets the color map. |
| [setCompression](#setcompression)(int) | Sets the compression. |
| [setCopyright](#setcopyright)(String) | Sets the copyright. |
| [setDateTime](#setdatetime)(String) | Sets the date and time. |
| [setDocumentName](#setdocumentname)(String) | Sets the name of the document. |
| [setFaxT4Options](#setfaxt4options)(long) | Sets the fax t4 options. |
| [setFillOrder](#setfillorder)(int) | Sets the byte bits fill order. |
| [setHalfToneHints](#sethalftonehints)(int[]) | Sets the halftone hints. |
| [setImageDescription](#setimagedescription)(String) | Sets the image description. |
| [setImageLength](#setimagelength)(long) | Sets the image length. |
| [setImageWidth](#setimagewidth)(long) | Sets the image width. |
| [setInkNames](#setinknames)(String) | Sets the ink names. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setMaxSampleValue](#setmaxsamplevalue)(int[]) | Sets the max sample value. |
| [setMinSampleValue](#setminsamplevalue)(int[]) | Sets the min sample value. |
| [setOrientation](#setorientation)(int) | Sets the orientation. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPageName](#setpagename)(String) | Sets the page name. |
| [setPageNumber](#setpagenumber)(int[]) | Sets the page number tag. |
| [setPalette](#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setPhotometric](#setphotometric)(int) | Sets the photometric. |
| [setPlanarConfiguration](#setplanarconfiguration)(int) | Sets the planar configuration. |
| [setPredictor](#setpredictor)(int) | Sets the predictor for LZW compression. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setResolutionUnit](#setresolutionunit)(int) | Sets the resolution unit. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setRowsPerStrip](#setrowsperstrip)(long) | Sets the rows per strip. |
| [setSampleFormat](#setsampleformat)(int[]) | Sets the sample format. |
| [setScannerManufacturer](#setscannermanufacturer)(String) | Sets the scanner manufacturer. |
| [setScannerModel](#setscannermodel)(String) | Sets the scanner model. |
| [setSmaxSampleValue](#setsmaxsamplevalue)(long[]) | Sets the max sample value. The value has a field type which best matches the sample data (Byte, Short or Long type). |
| [setSminSampleValue](#setsminsamplevalue)(long[]) | Sets the min sample value. The value has a field type which best matches the sample data (Byte, Short or Long type). |
| [setSoftwareType](#setsoftwaretype)(String) | Sets the software type. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setStripByteCounts](#setstripbytecounts)(long[]) | Sets the strip byte counts. |
| [setStripOffsets](#setstripoffsets)(long[]) | Sets the strip offsets. |
| [setSubFileType](#setsubfiletype)(long) | Sets a general indication of the kind of data contained in this subfile. |
| [setTags](#settags)(TiffDataType[]) | Sets the tags. |
| [setTargetPrinter](#settargetprinter)(String) | Sets the target printer. |
| [setThreshholding](#setthreshholding)(int) | Sets the threshholding. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [setXposition](#setxposition)(TiffRational) | Sets the x position. |
| [setXresolution](#setxresolution)(TiffRational) | Sets the x resolution. |
| [setYposition](#setyposition)(TiffRational) | Sets the y position. |
| [setYresolution](#setyresolution)(TiffRational) | Sets the y resolution. |
| [toString](#tostring)() |  |
| [validate](#validate)() | Validates if options have valid combination of tags |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TiffOptions(TiffExpectedFormat, int) {#constructor}

Initializes a new instance of the `TiffOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| expectedFormat | TiffExpectedFormat | The expected tiff file format. |
| byteOrder | int | The tiff file format byte order to use. |

### TiffOptions(TiffExpectedFormat) {#constructor_1}

Initializes a new instance of the `TiffOptions` class. By default little endian convention is used.

| Parameter | Type | Description |
| --- | --- | --- |
| expectedFormat | TiffExpectedFormat | The expected tiff file format. |

### TiffOptions() {#constructor_2}

Initializes a new instance of the [`TiffOptions`](../tiffoptions/) class.
By default little endian convention is used. No compression. Rgb profile

### TiffOptions(TiffOptions) {#constructor_3}

Initializes a new instance of the `TiffOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| options | TiffOptions | The options to copy from. |

### TiffOptions(TiffDataType[]) {#constructor_4}

Initializes a new instance of the `TiffOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| tags | TiffDataType[] | The tags to initialize options with. |

### addTag(TiffDataType) {#addtag}

Adds a new tag.

```java
public void addTag(TiffDataType tagToAdd)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tagToAdd | TiffDataType | The tag to add. |

### addTags(TiffDataType[]) {#addtags}

Adds the tags.

```java
public void addTags(TiffDataType[] tagsToAdd)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tagsToAdd | TiffDataType[] | The tags to add. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAlphaStorage() {#getalphastorage}

Returns the alpha storage option. Values other than `TiffAlphaStorage.Unspecified` are used when more than three samples per pixel are defined.

```java
public int getAlphaStorage()
```

**Returns:** The alpha storage option.

### getArtist() {#getartist}

Returns the artist.

```java
public String getArtist()
```

**Returns:** The artist.

### getBitsPerPixel() {#getbitsperpixel}

Returns the bits per pixel.

```java
public int getBitsPerPixel()
```

**Returns:** The bits per pixel.

### getBitsPerSample() {#getbitspersample}

Returns the bits per sample.

When setting this value keep in mind that it will also set SamplesPerPixel value to array length. These 2 properties are very tightly coupled so may be set alltogether only.

```java
public int[] getBitsPerSample()
```

**Returns:** The bits per sample value.

### getByteOrder() {#getbyteorder}

Returns a value indicating the tiff byte order.

```java
public int getByteOrder()
```

**Returns:** a value indicating the tiff byte order.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorMap() {#getcolormap}

Returns the color map.

```java
public int[] getColorMap()
```

**Returns:** The color map.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) | The color map may be defined for samples per pixel equal to 1 only. or The bits per sample are not defined. |
| ArgumentOutOfRangeException | value;The array length must correspond to the followign formula: 3 * (2**BitsPerSample). |
| ArgumentNullException | value |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) |  |
| ArgumentOutOfRangeException | value;The array length must correspond to the followign formula: 3 * (2**BitsPerSample). |

### getCompression() {#getcompression}

Returns the compression.

```java
public int getCompression()
```

**Returns:** The compression.

### getCopyright() {#getcopyright}

Returns the copyright.

```java
public String getCopyright()
```

**Returns:** The copyright.

### getDateTime() {#getdatetime}

Returns the date and time.

```java
public String getDateTime()
```

**Returns:** The date and time.

### getDocumentName() {#getdocumentname}

Returns the name of the document.

```java
public String getDocumentName()
```

**Returns:** The name of the document.

### getFaxT4Options() {#getfaxt4options}

Returns the fax t4 options.

```java
public long getFaxT4Options()
```

**Returns:** The fax t4 options.

### getFillOrder() {#getfillorder}

Returns the byte bits fill order.

```java
public int getFillOrder()
```

**Returns:** The byte bits fill order.

### getHalfToneHints() {#gethalftonehints}

Returns the halftone hints.

```java
public int[] getHalfToneHints()
```

**Returns:** The halftone hints.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| ArgumentOutOfRangeException | value;Halftone hints array length must be equal to 2. |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;Halftone hints array length must be equal to 2. |

### getIccProfile() {#geticcprofile}

Returns the icc profile stream.

```java
public byte[] getIccProfile()
```

**Returns:** The icc profile.

### getImageDescription() {#getimagedescription}

Returns the image description.

```java
public String getImageDescription()
```

**Returns:** The image description.

### getImageLength() {#getimagelength}

Returns the image length.

```java
public long getImageLength()
```

**Returns:** The image length.

### getImageWidth() {#getimagewidth}

Returns the image width.

```java
public long getImageWidth()
```

**Returns:** The image width.

### getInkNames() {#getinknames}

Returns the ink names.

```java
public String getInkNames()
```

**Returns:** The ink names.

### getMaxSampleValue() {#getmaxsamplevalue}

Returns the max sample value.

```java
public int[] getMaxSampleValue()
```

**Returns:** The max sample value.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### getMinSampleValue() {#getminsamplevalue}

Returns the min sample value.

```java
public int[] getMinSampleValue()
```

**Returns:** The min sample value.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### getOrientation() {#getorientation}

Returns the orientation.

```java
public int getOrientation()
```

**Returns:** The orientation.

### getPageName() {#getpagename}

Returns the page name.

```java
public String getPageName()
```

**Returns:** The page name.

### getPageNumber() {#getpagenumber}

Returns the page number tag.

```java
public int[] getPageNumber()
```

**Returns:** The page number tag.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| ArgumentOutOfRangeException | value;Expected 2 values in the array: PageNumber[0] is the page number and PageNumber[1] is the total number of pages in the document. |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;Expected 2 values in the array: PageNumber[0] is the page number and PageNumber[1] is the total number of pages in the document. |

### getPalette() {#getpalette}

Returns the color palette.

```java
public IColorPalette getPalette()
```

**Returns:** The color palette.

### getPhotometric() {#getphotometric}

Returns the photometric.

```java
public int getPhotometric()
```

**Returns:** The photometric.

### getPlanarConfiguration() {#getplanarconfiguration}

Returns the planar configuration.

```java
public int getPlanarConfiguration()
```

**Returns:** The planar configuration.

### getPredictor() {#getpredictor}

Returns the predictor for LZW compression.

```java
public int getPredictor()
```

**Returns:** The predictor type.

### getResolutionSettings() {#getresolutionsettings}

Returns the resolution settings.

```java
public ResolutionSetting getResolutionSettings()
```

**Returns:** the resolution settings.

### getResolutionUnit() {#getresolutionunit}

Returns the resolution unit.

```java
public int getResolutionUnit()
```

**Returns:** The resolution unit.

### getRowsPerStrip() {#getrowsperstrip}

Returns the rows per strip.

```java
public long getRowsPerStrip()
```

**Returns:** The rows per strip.

### getSampleFormat() {#getsampleformat}

Returns the sample format.

```java
public int[] getSampleFormat()
```

**Returns:** The sample format.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value. |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### getSamplesPerPixel() {#getsamplesperpixel}

Returns the samples per pixel. To change this value, use `setBitsPerSample(int[])`.

```java
public int getSamplesPerPixel()
```

**Returns:** The samples per pixel.

### getScannerManufacturer() {#getscannermanufacturer}

Returns the scanner manufacturer.

```java
public String getScannerManufacturer()
```

**Returns:** The scanner manufacturer.

### getScannerModel() {#getscannermodel}

Returns the scanner model.

```java
public String getScannerModel()
```

**Returns:** The scanner model.

### getSmaxSampleValue() {#getsmaxsamplevalue}

Returns the max sample value. The value has a field type which best matches the sample data (Byte, Short or Long type).

```java
public long[] getSmaxSampleValue()
```

**Returns:** The max sample value.

### getSminSampleValue() {#getsminsamplevalue}

Returns the min sample value. The value has a field type which best matches the sample data (Byte, Short or Long type).

```java
public long[] getSminSampleValue()
```

**Returns:** The min sample value.

### getSoftwareType() {#getsoftwaretype}

Returns the software type.

```java
public String getSoftwareType()
```

**Returns:** The software type.

### getStripByteCounts() {#getstripbytecounts}

Returns the strip byte counts.

```java
public long[] getStripByteCounts()
```

**Returns:** The strip byte counts.

### getStripOffsets() {#getstripoffsets}

Returns the strip offsets.

```java
public long[] getStripOffsets()
```

**Returns:** The strip offsets.

### getSubFileType() {#getsubfiletype}

Returns a general indication of the kind of data contained in this subfile.

```java
public long getSubFileType()
```

**Returns:** The general indication of the kind of data contained in this subfile.

### getTagByType(int) {#gettagbytype}

Returns the instance of the tag by type.

```java
public TiffDataType getTagByType(int tagKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tagKey | int | The tag key. |

**Returns:** Instance of the tag if exists or null otherwise.

### getTags() {#gettags}

Returns the tags.

```java
public TiffDataType[] getTags()
```

**Returns:** The tags.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getTargetPrinter() {#gettargetprinter}

Returns the target printer.

```java
public String getTargetPrinter()
```

**Returns:** The target printer.

### getThreshholding() {#getthreshholding}

Returns the threshholding.

```java
public int getThreshholding()
```

**Returns:** The threshholding.

### getTotalPages() {#gettotalpages}

Returns the total pages.

```java
public int getTotalPages()
```

**Returns:** The total pages.

### getValidTagCount() {#getvalidtagcount}

Returns the valid tag count. This is not the total tags count but the number of tags which may be preserved.

```java
public int getValidTagCount()
```

**Returns:** The valid tag count.

### getValidTagsCount(TiffDataType[]) {#getvalidtagscount}

Returns the valid tags count.

```java
public static int getValidTagsCount(TiffDataType[] tags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tags | TiffDataType[] | The tags to validate. |

**Returns:** The valid tags count.

### getXmpData() {#getxmpdata}

Returns the XMP metadata container.

```java
public XmpPacketWrapper getXmpData()
```

**Returns:** The XMP data container.

### getXposition() {#getxposition}

Returns the x position.

```java
public TiffRational getXposition()
```

**Returns:** The x position.

### getXresolution() {#getxresolution}

Returns the x resolution.

```java
public TiffRational getXresolution()
```

**Returns:** The x resolution.

### getYposition() {#getyposition}

Returns the y position.

```java
public TiffRational getYposition()
```

**Returns:** The y position.

### getYresolution() {#getyresolution}

Returns the y resolution.

```java
public TiffRational getYresolution()
```

**Returns:** The y resolution.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isExtraSamplesPresent() {#isextrasamplespresent}

Returns a value indicating whether the extra samples is present.

```java
public boolean isExtraSamplesPresent()
```

**Returns:** `true` if the extra samples is present; otherwise, `false`.

### isTagPresent(int) {#istagpresent}

Determines whether tag is present in the options or not.

```java
public boolean isTagPresent(int tag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tag | int | The tag id to check. |

**Returns:** `true` if tag is present; otherwise, `false`.

### isValid() {#isvalid}

Returns a value indicating whether the `TiffOptions` have been properly configured. Use Validate method as to find the failure reason.

```java
public boolean isValid()
```

**Returns:** `true` if TiffOptions are properly configured; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeTag(int) {#removetag}

Removes the tag.

```java
public boolean removeTag(int tag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tag | int | The tag to remove. |

**Returns:** true if successfully removed

### setAlphaStorage(int) {#setalphastorage}

Sets the alpha storage option. Values other than `TiffAlphaStorage.Unspecified` are used when more than three samples per pixel are defined.

```java
public void setAlphaStorage(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The alpha storage option. |

### setArtist(String) {#setartist}

Sets the artist.

```java
public void setArtist(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The artist. |

### setBitsPerSample(int[]) {#setbitspersample}

Sets the bits per sample.

When setting this value keep in mind that it will also set SamplesPerPixel value to array length. These 2 properties are very tightly coupled so may be set alltogether only.

```java
public void setBitsPerSample(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The bits per sample value. |

### setByteOrder(int) {#setbyteorder}

Sets a value indicating the tiff byte order.

```java
public void setByteOrder(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setColorMap(int[]) {#setcolormap}

Sets the color map.

```java
public void setColorMap(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The color map. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) | The color map may be defined for samples per pixel equal to 1 only. or The bits per sample are not defined. |
| ArgumentOutOfRangeException | value;The array length must correspond to the followign formula: 3 * (2**BitsPerSample). |

### setCompression(int) {#setcompression}

Sets the compression.

```java
public void setCompression(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The compression. |

### setCopyright(String) {#setcopyright}

Sets the copyright.

```java
public void setCopyright(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The copyright. |

### setDateTime(String) {#setdatetime}

Sets the date and time.

```java
public void setDateTime(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The date and time. |

### setDocumentName(String) {#setdocumentname}

Sets the name of the document.

```java
public void setDocumentName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the document. |

### setFaxT4Options(long) {#setfaxt4options}

Sets the fax t4 options.

```java
public void setFaxT4Options(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The fax t4 options. |

### setFillOrder(int) {#setfillorder}

Sets the byte bits fill order.

```java
public void setFillOrder(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The byte bits fill order. |

### setHalfToneHints(int[]) {#sethalftonehints}

Sets the halftone hints.

```java
public void setHalfToneHints(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The halftone hints. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;Halftone hints array length must be equal to 2. |

### setImageDescription(String) {#setimagedescription}

Sets the image description.

```java
public void setImageDescription(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The image description. |

### setImageLength(long) {#setimagelength}

Sets the image length.

```java
public void setImageLength(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The image length. |

### setImageWidth(long) {#setimagewidth}

Sets the image width.

```java
public void setImageWidth(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The image width. |

### setInkNames(String) {#setinknames}

Sets the ink names.

```java
public void setInkNames(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The ink names. |

### setMaxSampleValue(int[]) {#setmaxsamplevalue}

Sets the max sample value.

```java
public void setMaxSampleValue(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The max sample value. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### setMinSampleValue(int[]) {#setminsamplevalue}

Sets the min sample value.

```java
public void setMinSampleValue(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The min sample value. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### setOrientation(int) {#setorientation}

Sets the orientation.

```java
public void setOrientation(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The orientation. |

### setPageName(String) {#setpagename}

Sets the page name.

```java
public void setPageName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The page name. |

### setPageNumber(int[]) {#setpagenumber}

Sets the page number tag.

```java
public void setPageNumber(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The page number tag. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;Expected 2 values in the array: PageNumber[0] is the page number and PageNumber[1] is the total number of pages in the document. |

### setPalette(IColorPalette) {#setpalette}

Sets the color palette.

```java
public void setPalette(IColorPalette value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IColorPalette | The color palette. |

### setPhotometric(int) {#setphotometric}

Sets the photometric.

```java
public void setPhotometric(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The photometric. |

### setPlanarConfiguration(int) {#setplanarconfiguration}

Sets the planar configuration.

```java
public void setPlanarConfiguration(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The planar configuration. |

### setPredictor(int) {#setpredictor}

Sets the predictor for LZW compression.

```java
public void setPredictor(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The predictor type. |

### setResolutionSettings(ResolutionSetting) {#setresolutionsettings}

Sets the resolution settings.

```java
public void setResolutionSettings(ResolutionSetting value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ResolutionSetting | The value to set. |

### setResolutionUnit(int) {#setresolutionunit}

Sets the resolution unit.

```java
public void setResolutionUnit(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The resolution unit. |

### setRowsPerStrip(long) {#setrowsperstrip}

Sets the rows per strip.

```java
public void setRowsPerStrip(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The rows per strip. |

### setSampleFormat(int[]) {#setsampleformat}

Sets the sample format.

```java
public void setSampleFormat(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The sample format. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | value |
| ArgumentOutOfRangeException | value;The array length must correspond to the samples per pixel count. |

### setScannerManufacturer(String) {#setscannermanufacturer}

Sets the scanner manufacturer.

```java
public void setScannerManufacturer(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The scanner manufacturer. |

### setScannerModel(String) {#setscannermodel}

Sets the scanner model.

```java
public void setScannerModel(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The scanner model. |

### setSmaxSampleValue(long[]) {#setsmaxsamplevalue}

Sets the max sample value. The value has a field type which best matches the sample data (Byte, Short or Long type).

```java
public void setSmaxSampleValue(long[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long[] | The max sample value. |

### setSminSampleValue(long[]) {#setsminsamplevalue}

Sets the min sample value. The value has a field type which best matches the sample data (Byte, Short or Long type).

```java
public void setSminSampleValue(long[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long[] | The min sample value. |

### setSoftwareType(String) {#setsoftwaretype}

Sets the software type.

```java
public void setSoftwareType(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The software type. |

### setStripByteCounts(long[]) {#setstripbytecounts}

Sets the strip byte counts.

```java
public void setStripByteCounts(long[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long[] | The strip byte counts. |

### setStripOffsets(long[]) {#setstripoffsets}

Sets the strip offsets.

```java
public void setStripOffsets(long[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long[] | The strip offsets. |

### setSubFileType(long) {#setsubfiletype}

Sets a general indication of the kind of data contained in this subfile.

```java
public void setSubFileType(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The general indication of the kind of data contained in this subfile. |

### setTags(TiffDataType[]) {#settags}

Sets the tags.

```java
public void setTags(TiffDataType[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffDataType[] | The tags. |

### setTargetPrinter(String) {#settargetprinter}

Sets the target printer.

```java
public void setTargetPrinter(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The target printer. |

### setThreshholding(int) {#setthreshholding}

Sets the threshholding.

```java
public void setThreshholding(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The threshholding. |

### setXmpData(XmpPacketWrapper) {#setxmpdata}

Sets the XMP metadata container.

```java
public void setXmpData(XmpPacketWrapper value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | XmpPacketWrapper | The XMP data container. |

### setXposition(TiffRational) {#setxposition}

Sets the x position.

```java
public void setXposition(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | The x position. |

### setXresolution(TiffRational) {#setxresolution}

Sets the x resolution.

```java
public void setXresolution(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | The x resolution. |

### setYposition(TiffRational) {#setyposition}

Sets the y position.

```java
public void setYposition(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | The y position. |

### setYresolution(TiffRational) {#setyresolution}

Sets the y resolution.

```java
public void setYresolution(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | The y resolution. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### validate() {#validate}

Validates if options have valid combination of tags

```java
public void validate()
```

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

* class [ImageOptionsBase](../imageoptionsbase/)
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

