---
title: IHasMaxDifferencePercent
second_title: Aspose.Imaging for Java API Reference
description: Comparer options that allow a configurable percent of difference.
type: docs
weight: 14
url: /java/com.aspose.imaging.comparers.options/ihasmaxdifferencepercent/
---
**All Implemented Interfaces:**
[com.aspose.imaging.comparers.options.IImageComparerOptions](../../com.aspose.imaging.comparers.options/iimagecompareroptions)
```
public interface IHasMaxDifferencePercent extends IImageComparerOptions
```

Comparer options that allow a configurable percent of difference.
## Methods

| Method | Description |
| --- | --- |
| [getMaxDifferencePercent()](#getMaxDifferencePercent--) | Gets the percent of compared items that may differ (0-100). |
| [setMaxDifferencePercent(Double value)](#setMaxDifferencePercent-java.lang.Double-) | Sets the percent of compared items that may differ (0-100). |
### getMaxDifferencePercent() {#getMaxDifferencePercent--}
```
public abstract Double getMaxDifferencePercent()
```


Gets the percent of compared items that may differ (0-100). When ``, comparison returns the actual similarity percent. When set, comparison returns 0 if the difference exceeds this percent; otherwise the actual similarity.

**Returns:**
java.lang.Double - the percent of compared items that may differ (0-100).
### setMaxDifferencePercent(Double value) {#setMaxDifferencePercent-java.lang.Double-}
```
public abstract void setMaxDifferencePercent(Double value)
```


Sets the percent of compared items that may differ (0-100). When ``, comparison returns the actual similarity percent. When set, comparison returns 0 if the difference exceeds this percent; otherwise the actual similarity.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.Double | the percent of compared items that may differ (0-100). |

