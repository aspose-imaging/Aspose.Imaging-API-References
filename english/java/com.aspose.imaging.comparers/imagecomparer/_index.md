---
title: ImageComparer
second_title: Aspose.Imaging for Java API Reference
description: The image comparer.
type: docs
weight: 10
url: /java/com.aspose.imaging.comparers/imagecomparer/
---
**Inheritance:**
java.lang.Object
```
public final class ImageComparer
```

The image comparer.
## Methods

| Method | Description |
| --- | --- |
| [compare(RasterImage image1, RasterImage image2, IImageComparerOptions comparerOptions)](#compare-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.comparers.options.IImageComparerOptions-) | Compares two raster images using the specified comparer options. |
| [compare(InputStream stream1, InputStream stream2, IImageComparerOptions comparerOptions)](#compare-java.io.InputStream-java.io.InputStream-com.aspose.imaging.comparers.options.IImageComparerOptions-) | Compares two raster images loaded from the provided streams using the specified comparer options. |
| [compare(String fileName1, String fileName2, IImageComparerOptions comparerOptions)](#compare-java.lang.String-java.lang.String-com.aspose.imaging.comparers.options.IImageComparerOptions-) | Compares two raster images loaded from files using the specified comparer options. |
| [createDifferenceMask(RasterImage image1, RasterImage image2)](#createDifferenceMask-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-) | Creates a difference mask image that highlights pixel differences between two raster images. |
| [createDifferenceMask(InputStream stream1, InputStream stream2)](#createDifferenceMask-java.io.InputStream-java.io.InputStream-) | Creates a difference mask image by loading images from binary streams. |
| [createDifferenceMask(String fileName1, String fileName2)](#createDifferenceMask-java.lang.String-java.lang.String-) | Creates a difference mask image by loading images from files. |
### compare(RasterImage image1, RasterImage image2, IImageComparerOptions comparerOptions) {#compare-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.comparers.options.IImageComparerOptions-}
```
public static IImageComparerResult compare(RasterImage image1, RasterImage image2, IImageComparerOptions comparerOptions)
```


Compares two raster images using the specified comparer options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| image1 | [RasterImage](../../com.aspose.imaging/rasterimage) | The first raster image to compare. |
| image2 | [RasterImage](../../com.aspose.imaging/rasterimage) | The second raster image to compare. |
| comparerOptions | [IImageComparerOptions](../../com.aspose.imaging.comparers.options/iimagecompareroptions) | The options that control the comparison algorithm. |

**Returns:**
[IImageComparerResult](../../com.aspose.imaging.comparers/iimagecomparerresult) - The comparison result. PSNR returns [PsnrComparerResult](../../com.aspose.imaging.comparers/psnrcomparerresult); others expose similarity 0-100.
### compare(InputStream stream1, InputStream stream2, IImageComparerOptions comparerOptions) {#compare-java.io.InputStream-java.io.InputStream-com.aspose.imaging.comparers.options.IImageComparerOptions-}
```
public static IImageComparerResult compare(InputStream stream1, InputStream stream2, IImageComparerOptions comparerOptions)
```


Compares two raster images loaded from the provided streams using the specified comparer options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream1 | java.io.InputStream | The first stream to compare. For decoded comparers the stream must contain valid image data. |
| stream2 | java.io.InputStream | The second stream to compare. For decoded comparers the stream must contain valid image data. |
| comparerOptions | [IImageComparerOptions](../../com.aspose.imaging.comparers.options/iimagecompareroptions) | The options that control the comparison algorithm.

--------------------

With [BinaryComparerOptions](../../com.aspose.imaging.comparers.options/binarycompareroptions) the streams are compared as raw bytes and are not loaded as images. Otherwise, images are loaded from the streams. This method does not dispose the streams. |

**Returns:**
[IImageComparerResult](../../com.aspose.imaging.comparers/iimagecomparerresult) - The comparison result. PSNR returns [PsnrComparerResult](../../com.aspose.imaging.comparers/psnrcomparerresult); others expose similarity 0-100.
### compare(String fileName1, String fileName2, IImageComparerOptions comparerOptions) {#compare-java.lang.String-java.lang.String-com.aspose.imaging.comparers.options.IImageComparerOptions-}
```
public static IImageComparerResult compare(String fileName1, String fileName2, IImageComparerOptions comparerOptions)
```


Compares two raster images loaded from files using the specified comparer options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fileName1 | java.lang.String | The full path to the first file to compare. |
| fileName2 | java.lang.String | The full path to the second file to compare. |
| comparerOptions | [IImageComparerOptions](../../com.aspose.imaging.comparers.options/iimagecompareroptions) | The options that control the comparison algorithm.

--------------------

Opens the files in read-only mode and disposes the file streams. With [BinaryComparerOptions](../../com.aspose.imaging.comparers.options/binarycompareroptions) file bytes are compared without decoding images. |

**Returns:**
[IImageComparerResult](../../com.aspose.imaging.comparers/iimagecomparerresult) - The comparison result. PSNR returns [PsnrComparerResult](../../com.aspose.imaging.comparers/psnrcomparerresult); others expose similarity 0-100.
### createDifferenceMask(RasterImage image1, RasterImage image2) {#createDifferenceMask-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-}
```
public static RasterImage createDifferenceMask(RasterImage image1, RasterImage image2)
```


Creates a difference mask image that highlights pixel differences between two raster images.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| image1 | [RasterImage](../../com.aspose.imaging/rasterimage) | The first raster image to compare. Must have the same dimensions as the second image. |
| image2 | [RasterImage](../../com.aspose.imaging/rasterimage) | The second raster image to compare. Must have the same dimensions as the first image.

--------------------

This method generates a visual representation of differences between two images, which can be useful for debugging, quality assurance, or image comparison analysis. The output image has the same dimensions as the input images and preserves the pixel format where possible. |

**Returns:**
[RasterImage](../../com.aspose.imaging/rasterimage) - A new [RasterImage](../../com.aspose.imaging/rasterimage) representing the difference mask. In the resulting image, pixels where the two input images differ are highlighted, typically in red or another contrasting color, while matching pixels are rendered in black or neutral tones.
### createDifferenceMask(InputStream stream1, InputStream stream2) {#createDifferenceMask-java.io.InputStream-java.io.InputStream-}
```
public static RasterImage createDifferenceMask(InputStream stream1, InputStream stream2)
```


Creates a difference mask image by loading images from binary streams.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream1 | java.io.InputStream | The first stream containing image data. Must be readable and contain valid image data. |
| stream2 | java.io.InputStream | The second stream containing image data. Must be readable and contain valid image data.

--------------------

Images are loaded from the streams. This method does not dispose the streams. |

**Returns:**
[RasterImage](../../com.aspose.imaging/rasterimage) - A new [RasterImage](../../com.aspose.imaging/rasterimage) representing the difference mask, highlighting pixel differences between the two loaded images.
### createDifferenceMask(String fileName1, String fileName2) {#createDifferenceMask-java.lang.String-java.lang.String-}
```
public static RasterImage createDifferenceMask(String fileName1, String fileName2)
```


Creates a difference mask image by loading images from files.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fileName1 | java.lang.String | The full path to the first image file. The file must exist and contain valid image data. |
| fileName2 | java.lang.String | The full path to the second image file. The file must exist and contain valid image data.

--------------------

This method opens file streams in read-only mode and disposes them after loading images. It is suitable for comparing images stored on disk without manually managing streams. |

**Returns:**
[RasterImage](../../com.aspose.imaging/rasterimage) - A new [RasterImage](../../com.aspose.imaging/rasterimage) representing the difference mask, highlighting pixel differences between the two images loaded from files.
