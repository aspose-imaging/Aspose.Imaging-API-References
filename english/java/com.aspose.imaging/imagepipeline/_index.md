---
title: ImagePipeline
second_title: Aspose.Imaging for Java API Reference
description: Represents a deferred image processing pipeline.
type: docs
weight: 63
url: /java/com.aspose.imaging/imagepipeline/
---
**Inheritance:**
java.lang.Object
```
public final class ImagePipeline
```

Represents a deferred image processing pipeline.

--------------------

The pipeline does not own image data and does not create snapshots of source images. Each pipeline step stores references to images passed to it. An [ImagePipeline](../../com.aspose.imaging/imagepipeline) instance is not thread-safe. The actual image processing is performed only when [applyPendingChanges](../../com.aspose.imaging/imagepipeline\#applyPendingChanges) is called. Source and target images must remain in the expected state until pending changes are applied. The result of every operation is written into the target image.
## Constructors

| Constructor | Description |
| --- | --- |
| [ImagePipeline()](#ImagePipeline--) |  |
## Methods

| Method | Description |
| --- | --- |
| [getPendingCount()](#getPendingCount--) | Gets the number of pending changes. |
| [hasPendingChanges()](#hasPendingChanges--) | Gets a value indicating whether this pipeline has pending changes. |
| [isApplying()](#isApplying--) | Gets a value indicating whether this pipeline is currently applying pending changes. |
| [blend(RasterImage target, RasterImage overlay, Point origin)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.Point-) | Adds a deferred normal blend operation with an overlay alpha value = 255. |
| [blend(RasterImage target, RasterImage overlay, Point origin, byte overlayAlpha)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.Point-byte-) | Adds a deferred normal blend operation. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-) | Adds a deferred normal blend operation with an origin point = (0,0) and an overlay alpha value = 255. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode, byte overlayAlpha)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-byte-) | Adds a deferred blend operation. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-) | Adds a deferred blend operation with an overlay alpha value = 255. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, byte overlayAlpha)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-byte-) | Adds a deferred blend operation. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-com.aspose.imaging.Rectangle-) | Adds a deferred blend operation with an overlay alpha value = 255. |
| [blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea, byte overlayAlpha)](#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-com.aspose.imaging.Rectangle-byte-) | Adds a deferred blend operation. |
| [applyPendingChanges()](#applyPendingChanges--) | Applies all pending changes in the order they were added. |
| [clearPendingChanges()](#clearPendingChanges--) | Removes all pending changes without applying them. |
### ImagePipeline() {#ImagePipeline--}
```
public ImagePipeline()
```


### getPendingCount() {#getPendingCount--}
```
public int getPendingCount()
```


Gets the number of pending changes.

**Returns:**
int - the number of pending changes.
### hasPendingChanges() {#hasPendingChanges--}
```
public boolean hasPendingChanges()
```


Gets a value indicating whether this pipeline has pending changes.

**Returns:**
boolean - a value indicating whether this pipeline has pending changes.
### isApplying() {#isApplying--}
```
public boolean isApplying()
```


Gets a value indicating whether this pipeline is currently applying pending changes.

**Returns:**
boolean - a value indicating whether this pipeline is currently applying pending changes.
### blend(RasterImage target, RasterImage overlay, Point origin) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.Point-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, Point origin)
```


Adds a deferred normal blend operation with an overlay alpha value = 255. The overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay image will be placed. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, Point origin, byte overlayAlpha) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.Point-byte-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, Point origin, byte overlayAlpha)
```


Adds a deferred normal blend operation. The overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay image will be placed. |
| overlayAlpha | byte | The overlay alpha value. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode)
```


Adds a deferred normal blend operation with an origin point = (0,0) and an overlay alpha value = 255. The overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) |  |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode, byte overlayAlpha) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-byte-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode, byte overlayAlpha)
```


Adds a deferred blend operation. The overlay image is blended over the target image at point (0, 0). The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) | The blend mode. |
| overlayAlpha | byte | The overlay alpha value. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin)
```


Adds a deferred blend operation with an overlay alpha value = 255. The whole overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) | The blend mode. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay image will be placed. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, byte overlayAlpha) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-byte-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, byte overlayAlpha)
```


Adds a deferred blend operation. The whole overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) | The blend mode. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay image will be placed. |
| overlayAlpha | byte | The overlay alpha value. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-com.aspose.imaging.Rectangle-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea)
```


Adds a deferred blend operation with an overlay alpha value = 255. The whole overlay image is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) | The blend mode. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay image will be placed. |
| overlayArea | [Rectangle](../../com.aspose.imaging/rectangle) |  |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea, byte overlayAlpha) {#blend-com.aspose.imaging.RasterImage-com.aspose.imaging.RasterImage-com.aspose.imaging.imagefilters.filteroptions.BlendingMode-com.aspose.imaging.Point-com.aspose.imaging.Rectangle-byte-}
```
public ImagePipeline blend(RasterImage target, RasterImage overlay, BlendingMode mode, Point origin, Rectangle overlayArea, byte overlayAlpha)
```


Adds a deferred blend operation. The specified overlay area is blended over the target image at the specified origin. The result is written into the target image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| target | [RasterImage](../../com.aspose.imaging/rasterimage) | The target image to modify. |
| overlay | [RasterImage](../../com.aspose.imaging/rasterimage) | The overlay image to blend over the target image. |
| mode | [BlendingMode](../../com.aspose.imaging.imagefilters.filteroptions/blendingmode) | The blend mode. |
| origin | [Point](../../com.aspose.imaging/point) | The target image point where the overlay area will be placed. |
| overlayArea | [Rectangle](../../com.aspose.imaging/rectangle) | The overlay image area to use. |
| overlayAlpha | byte | The overlay alpha value. |

**Returns:**
[ImagePipeline](../../com.aspose.imaging/imagepipeline) - This pipeline instance.
### applyPendingChanges() {#applyPendingChanges--}
```
public void applyPendingChanges()
```


Applies all pending changes in the order they were added. Applied changes are removed from the pipeline.

--------------------

If an exception occurs while applying a step, all previously applied steps remain applied, and all not-yet-applied steps remain pending.

### clearPendingChanges() {#clearPendingChanges--}
```
public void clearPendingChanges()
```


Removes all pending changes without applying them.

