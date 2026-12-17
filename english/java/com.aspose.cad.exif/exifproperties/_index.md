---
title: "ExifProperties Class"
linktitle: "ExifProperties"
articleTitle: "ExifProperties"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.exif.ExifProperties class. Exif tags list"
type: docs
weight: 30
url: "/java/com.aspose.cad.exif/exifproperties/"
keywords: "ExifProperties, com.aspose.cad.exif, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ExifProperties class

Exif tags list

```java
public final class ExifProperties extends com.aspose.ms.System.Enum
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
| static ApertureValue | The lens aperture value. |
| static Artist | This tag records the name of the camera owner, photographer or image creator. The detailed format is not specified, but it is recommended that the information be written as in the example below for ease of Interoperability. When the field is left blank, it is treated as unknown. Ex.) "Camera owner, John Smith; Photographer, Michael Brown; Image creator, Ken James" |
| static BitsPerSample | The number of bits per image component. In this standard each component of the image is 8 bits, so the value for this tag is 8. |
| static BodySerialNumber | Contains camera body serial number |
| static BrightnessValue | The brightness value. |
| static CFAPattern | Indicates the color filter array (CFA) geometric pattern of the image sensor when a one-chip color area sensor is used. It does not apply to all sensing methods. |
| static CameraOwnerName | Contains camera owner name |
| static ColorSpace | The color space information tag (ColorSpace) is always recorded as the color space specifier. |
| static ComponentsConfiguration | The components configuration. |
| static CompressedBitsPerPixel | Specific to compressed data; states the compressed bits per pixel. |
| static Compression | The compression scheme used for the image data. When a primary image is JPEG compressed, this designation is not necessary and is omitted. |
| static Contrast | This tag indicates the direction of contrast processing applied by the camera when the image was shot. |
| static Copyright | Copyright information. In this standard the tag is used to indicate both the photographer and editor copyrights. It is the copyright notice of the person or organization claiming rights to the image. The Interoperability copyright statement including date and rights should be written in this field; e.g., "Copyright, John Smith, 19xx. All rights reserved.". In this standard the field records both the photographer and editor copyrights, with each recorded in a separate part of the statement. When there is a clear distinction between the photographer and editor copyrights, these are to be written in the order of photographer followed by editor copyright, separated by NULL (in this case since the statement also ends with a NULL, there are two NULL codes). When only the photographer copyright is given, it is terminated by one NULL code . When only the editor copyright is given, the photographer copyright part consists of one space followed by a terminating NULL code, then the editor copyright is given. When the field is left blank, it is treated as unknown. |
| static CustomRendered | This tag indicates the use of special processing on image data, such as rendering geared to output. When special processing is performed, the reader is expected to disable or minimize any further processing. |
| static DateTime | The date and time of image creation. In Exif standard, it is the date and time the file was changed. |
| static DateTimeDigitized | The date time digitized. |
| static DateTimeOriginal | The date and time when the original image data was generated. |
| static DeviceSettingDescription | This tag indicates information on the picture-taking conditions of a particular camera model. The tag is used only to indicate the picture-taking conditions in the reader. |
| static DigitalZoomRatio | This tag indicates the digital zoom ratio when the image was shot. If the numerator of the recorded value is 0, this indicates that digital zoom was not used. |
| static ExifIfdPointer | A pointer to the Exif IFD. Interoperability, Exif IFD has the same structure as that of the IFD specified in TIFF. ordinarily, however, it does not contain image data as in the case of TIFF. |
| static ExifVersion | The exif version. |
| static ExposureBiasValue | The exposure bias value. |
| static ExposureIndex | Indicates the exposure index selected on the camera or input device at the time the image is captured. |
| static ExposureMode | This tag indicates the exposure mode set when the image was shot. In auto-bracketing mode, the camera shoots a series of frames of the same scene at different exposure settings. |
| static ExposureProgram | The class of the program used by the camera to set exposure when the picture is taken. |
| static ExposureTime | Exposure time, given in seconds. |
| static FNumber | The F number. |
| static FileSource | The file source. |
| static Flash | Indicates the status of flash when the image was shot. |
| static FlashEnergy | Indicates the strobe energy at the time the image is captured, as measured in Beam Candle Power Seconds(BCPS). |
| static FlashpixVersion | The Flashpix format version supported by a FPXR file. |
| static FocalLength | The actual focal length of the lens, in mm. |
| static FocalLengthIn35MmFilm | This tag indicates the equivalent focal length assuming a 35mm film camera, in mm. A value of 0 means the focal length is unknown. Note that this tag differs from the FocalLength tag. |
| static FocalPlaneResolutionUnit | Indicates the unit for measuring FocalPlaneXResolution and FocalPlaneYResolution. This value is the same as the ResolutionUnit. |
| static FocalPlaneXResolution | Indicates the number of pixels in the image width (X) direction per FocalPlaneResolutionUnit on the camera focal plane. |
| static FocalPlaneYResolution | Indicates the number of pixels in the image height (Y) direction per FocalPlaneResolutionUnit on the camera focal plane. |
| static GPSAltitude | Indicates the altitude based on the reference in GPSAltitudeRef. Altitude is expressed as one RATIONAL value. The reference unit is meters. |
| static GPSAltitudeRef | Indicates the altitude used as the reference altitude. If the reference is sea level and the altitude is above sea level, 0 is given. If the altitude is below sea level, a value of 1 is given and the altitude is indicated as an absolute value in the GPSAltitude tag. |
| static GPSAreaInformation | A character string recording the name of the GPS area. The first byte indicates the character code used, and this is followed by the name of the GPS area. |
| static GPSDOP | Indicates the GPS DOP (data degree of precision). An HDOP value is written during two-dimensional measurement, and PDOP during three-dimensional measurement. |
| static GPSDateStamp | A character string recording date and time information relative to UTC (Coordinated Universal Time). The format is YYYY:MM:DD. |
| static GPSDestBearing | Indicates the bearing to the destination point. The range of values is from 0.00 to 359.99. |
| static GPSDestBearingRef | Indicates the reference used for giving the bearing to the destination point. 'T' denotes true direction and 'M' is magnetic direction. |
| static GPSDestDistance | Indicates the distance to the destination point. |
| static GPSDestDistanceRef | Indicates the unit used to express the distance to the destination point. 'K', 'M' and 'N' represent kilometers, miles and knots. |
| static GPSDestLatitude | Indicates the latitude of the destination point. The latitude is expressed as three RATIONAL values giving the degrees, minutes, and seconds, respectively. If latitude is expressed as degrees, minutes and seconds, a typical format would be dd/1,mm/1,ss/1. When degrees and minutes are used and, for example, fractions of minutes are given up to two decimal places, the format would be dd/1,mmmm/100,0/1. |
| static GPSDestLatitudeRef | Indicates whether the latitude of the destination point is north or south latitude. The ASCII value 'N' indicates north latitude, and 'S' is south latitude. |
| static GPSDestLongitude | Indicates the longitude of the destination point. The longitude is expressed as three RATIONAL values giving the degrees, minutes, and seconds, respectively. If longitude is expressed as degrees, minutes and seconds, a typical format would be ddd/1,mm/1,ss/1. When degrees and minutes are used and, for example, fractions of minutes are given up to two decimal places, the format would be ddd/1,mmmm/100,0/1. |
| static GPSDestLongitudeRef | Indicates whether the longitude of the destination point is east or west longitude. ASCII 'E' indicates east longitude, and 'W' is west longitude. |
| static GPSDifferential | Indicates whether differential correction is applied to the GPS receiver. |
| static GPSIfdPointer | The gps ifd pointer. |
| static GPSImgDirection | Indicates the direction of the image when it was captured. The range of values is from 0.00 to 359.99. |
| static GPSImgDirectionRef | Indicates the reference for giving the direction of the image when it is captured. 'T' denotes true direction and 'M' is magnetic direction. |
| static GPSLatitude | Indicates the latitude. The latitude is expressed as three RATIONAL values giving the degrees, minutes, and seconds, respectively. If latitude is expressed as degrees, minutes and seconds, a typical format would be dd/1,mm/1,ss/1. When degrees and minutes are used and, for example, fractions of minutes are given up to two decimal places, the format would be dd/1,mmmm/100,0/1. |
| static GPSLatitudeRef | Indicates whether the latitude is north or south latitude. |
| static GPSLongitude | Indicates the longitude. The longitude is expressed as three RATIONAL values giving the degrees, minutes, and seconds, respectively. If longitude is expressed as degrees, minutes and seconds, a typical format would be ddd/1,mm/1,ss/1. When degrees and minutes are used and, for example, fractions of minutes are given up to two decimal places, the format would be ddd/1,mmmm/100,0/1. |
| static GPSLongitudeRef | Indicates whether the longitude is east or west longitude. |
| static GPSMapDatum | Indicates the geodetic survey data used by the GPS receiver. |
| static GPSMeasureMode | Indicates the GPS measurement mode. - 2- or 3- dimensional. |
| static GPSProcessingMethod | A character string recording the name of the method used for location finding. The first byte indicates the character code used, and this is followed by the name of the method. |
| static GPSSatellites | Indicates the GPS satellites used for measurements. This tag can be used to describe the number of satellites, their ID number, angle of elevation, azimuth, SNR and other information in ASCII notation. The format is not specified. If the GPS receiver is incapable of taking measurements, value of the tag shall be set to NULL. |
| static GPSSpeed | Indicates the speed of GPS receiver movement. |
| static GPSSpeedRef | Indicates the unit used to express the GPS receiver speed of movement. 'K' 'M' and 'N' represents kilometers per hour, miles per hour, and knots. |
| static GPSStatus | Indicates the status of the GPS receiver when the image is recorded. |
| static GPSTimestamp | Indicates the time as UTC (Coordinated Universal Time). TimeStamp is expressed as three RATIONAL values giving the hour, minute, and second. |
| static GPSTrack | Indicates the direction of GPS receiver movement. The range of values is from 0.00 to 359.99. |
| static GPSTrackRef | Indicates the reference for giving the direction of GPS receiver movement. 'T' denotes true direction and 'M' is magnetic direction. |
| static GPSVersionID | Indicates the version of GPSInfoIFD. |
| static GainControl | This tag indicates the degree of overall image gain adjustment. |
| static Gamma | Gamma value |
| static ISOSpeed | Information about iso speed value as defined in ISO 12232 |
| static ISOSpeedLatitudeYYY | This tag indicates ISO speed latitude yyy value as defined in ISO 12232 |
| static ISOSpeedLatitudeZZZ | This tag indicates ISO speed latitude zzz value as defined in ISO 12232 |
| static ImageDescription | A character string giving the title of the image. It may be a comment such as "1988 company picnic" or the like. |
| static ImageLength | The number of rows of image data. |
| static ImageUniqueID | The image unique id. |
| static ImageWidth | The number of columns of image data, equal to the number of pixels per row. |
| static JPEGInterchangeFormat | The offset to the start byte (SOI) of JPEG compressed thumbnail data. This is not used for primary image JPEG data. |
| static JPEGInterchangeFormatLength | The number of bytes of JPEG compressed thumbnail data. This is not used for primary image JPEG data. JPEG thumbnails are not divided but are recorded as a continuous JPEG bitstream from SOI to EOI. Appn and COM markers should not be recorded. Compressed thumbnails must be recorded in no more than 64 Kbytes, including all other data to be recorded in APP1. |
| static LensMake | This tag records lens manufacturer |
| static LensModel | This tag records lens`s model name and model number |
| static LensSerialNumber | This tag records the serial number of interchangable lens |
| static LensSpecification | This tag notes minimum focal length, maximum focal length, minimum F number in the minimum focal length and minimum F number in maximum focal length |
| static LightSource | The kind light source. |
| static Make | The manufacturer of the recording equipment. This is the manufacturer of the DSC, scanner, video digitizer or other equipment that generated the image. When the field is left blank, it is treated as unknown. |
| static MakerNote | A tag for manufacturers of Exif writers to record any desired information. The contents are up to the manufacturer, but this tag should not be used for any other than its intended purpose. |
| static MaxApertureValue | The max aperture value. |
| static MeteringMode | The metering mode. |
| static Model | The model name or model number of the equipment. This is the model name or number of the DSC, scanner, video digitizer or other equipment that generated the image. When the field is left blank, it is treated as unknown. |
| static OECF | Indicates the Opto-Electric Conversion Function (OECF) specified in ISO 14524. |
| static Orientation | The image orientation viewed in terms of rows and columns. |
| static PhotographicSensitivity | Indicates the ISO Speed and ISO Latitude of the camera or input device as specified in ISO 12232. |
| static PhotometricInterpretation | The pixel composition. |
| static PixelXDimension | Information specific to compressed data. When a compressed file is recorded, the valid width of the meaningful image shall be recorded in this tag, whether or not there is padding data or a restart marker. |
| static PixelYDimension | Information specific to compressed data. When a compressed file is recorded, the valid height of the meaningful image shall be recorded in this tag |
| static PlanarConfiguration | Indicates whether pixel components are recorded in a chunky or planar format. If this field does not exist, the TIFF default of 1 (chunky) is assumed. |
| static PrimaryChromaticities | The chromaticity of the three primary colors of the image. Normally this tag is not necessary, since colorspace is specified in the colorspace information ColorSpace tag. |
| static RecommendedExposureIndex | Indicates recommended exposure index |
| static ReferenceBlackWhite | The reference black point value and reference white point value. No defaults are given in TIFF, but the values below are given as defaults here. The color space is declared in a color space information tag, with the default being the value that gives the optimal image characteristics Interoperability these conditions |
| static RelatedSoundFile | The related sound file. |
| static ResolutionUnit | The unit for measuring XResolution and YResolution. The same unit is used for both XResolution and YResolution. If the image resolution is unknown, 2 (inches) is designated. |
| static RowsPerStrip | The number of rows per strip. This is the number of rows in the image of one strip when an image is divided into strips. |
| static SamplesPerPixel | The number of components per pixel. Since this standard applies to RGB and YCbCr images, the value set for this tag is 3. |
| static Saturation | This tag indicates the direction of saturation processing applied by the camera when the image was shot. |
| static SceneCaptureType | This tag indicates the type of scene that was shot. It can also be used to record the mode in which the image was shot. |
| static SceneType | Indicates the type of scene. If a DSC recorded the image, this tag value shall always be set to 1, indicating that the image was directly photographed. |
| static SensingMethod | Indicates the image sensor type on the camera or input device. |
| static SensitivityType | Type of photographic sensitivity |
| static Sharpness | This tag indicates the direction of sharpness processing applied by the camera when the image was shot |
| static ShutterSpeedValue | The shutter speed value. |
| static Software | This tag records the name and version of the software or firmware of the camera or image input device used to generate the image. The detailed format is not specified, but it is recommended that the example shown below be followed. When the field is left blank, it is treated as unknown. |
| static SpatialFrequencyResponse | This tag records the camera or input device spatial frequency table and SFR values in the direction of image width, image height, and diagonal direction, as specified in ISO 12233. |
| static SpectralSensitivity | Indicates the spectral sensitivity of each channel of the camera used. |
| static StandardOutputSensitivity | Indicates standard output sensitivity of camera |
| static StripByteCounts | The total number of bytes in each strip. |
| static StripOffsets | For each strip, the byte offset of that strip. It is recommended that this be selected so the number of strip bytes does not exceed 64 Kbytes. Aux tag. |
| static SubjectArea | This tag indicates the location and area of the main subject in the overall scene. |
| static SubjectDistance | The distance to the subject, given in meters. |
| static SubjectDistanceRange | This tag indicates the distance to the subject. |
| static SubjectLocation | Indicates the location of the main subject in the scene. The value of this tag represents the pixel at the center of the main subject relative to the left edge, prior to rotation processing as per the Rotation tag. |
| static SubsecTime | A tag used to record fractions of seconds for the DateTime tag. |
| static SubsecTimeDigitized | A tag used to record fractions of seconds for the DateTimeDigitized tag. |
| static SubsecTimeOriginal | A tag used to record fractions of seconds for the DateTimeOriginal tag. |
| static TransferFunction | A transfer function for the image, described in tabular style. Normally this tag is not necessary, since color space is specified in the color space information ColorSpace tag. |
| static UserComment | A tag for Exif users to write keywords or comments on the image besides those in ImageDescription, and without the character code limitations of the ImageDescription tag. |
| static WhiteBalance | This tag indicates the white balance mode set when the image was shot. |
| static WhitePoint | The chromaticity of the white point of the image. Normally this tag is not necessary, since color space is specified in the colorspace information ColorSpace tag. |
| static XResolution | The number of pixels per ResolutionUnit in the ImageWidth direction. When the image resolution is unknown, 72 [dpi] is designated. |
| static YCbCrCoefficients | The matrix coefficients for transformation from RGB to YCbCr image data. |
| static YCbCrPositioning | The position of chrominance components in relation to the luminance component. This field is designated only for JPEG compressed data or uncompressed YCbCr data. The TIFF default is 1 (centered); but when Y:Cb:Cr = 4:2:2 it is recommended in this standard that 2 (co-sited) be used to record data, in order to improve the image quality when viewed on TV systems. When this field does not exist, the reader shall assume the TIFF default. In the case of Y:Cb:Cr = 4:2:0, the TIFF default (centered) is recommended. If the reader does not have the capability of supporting both kinds of YCbCrPositioning, it shall follow the TIFF default regardless of the value in this field. It is preferable that readers " be able to support both centered and co-sited positioning. |
| static YCbCrSubSampling | The sampling ratio of chrominance components in relation to the luminance component. |
| static YResolution | The number of pixels per ResolutionUnit in the ImageLength direction. The same value as XResolution is designated. |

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

* namespace [com.aspose.cad.exif](../../com.aspose.cad.exif/)
* assembly [Aspose.CAD](../../)

