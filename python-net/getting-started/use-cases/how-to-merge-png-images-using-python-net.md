---
id: how-to-merge-png-images-using-python-net
url: merger/python-net/getting-started/use-cases/how-to-merge-png-images-using-python-net
title: How to merge PNG images using Python via .NET
description: "Learn how to merge PNG image files, combine PNG image files into one file programmatically in python-net language using GroupDocs.Merger for Python via .NET library."
keywords: Merge PNG image files in Python via .NET, Combine PNG image files programmatically
productName: GroupDocs.Merger for Python via .NET
weight: 3
structuredData:
    productCode: merger
    productPlatform: python-net
    appName: Merge PNG image files in Python via .NET
    appDescription: Merge PNG image in a quick and efficient way using python-net language and GroupDocs.Merger for Python via .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge PNG image files in Python via .NET 
        description: Learn how to merge PNG image files in python-net language and GroupDocs.Merger for Python via .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/python-net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-python-net
        steps:
        - name: Load source image files 
          text: Create an instance of Merger class and pass source image file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          imageUrl: merger/net/images/merge-files-step-1.png
          imageHeight: 157
          imageWidth: 645
        - name: Add other image files
          text: Add other image files you want to merge into a single document with Join method of Merger class.
          imageUrl: merger/net/images/merge-files-step-2.png
          imageHeight: 144
          imageWidth: 603
        - name: Merge image files and save result 
          text: Call Merger class Save method and pass the filename for the resultant image file as parameter.
          imageUrl: merger/net/images/merge-files-step-3.png
          imageHeight: 151
          imageWidth: 646
---

## PNG Merger Python via .NET API

[GroupDocs.Merger](https://products.groupdocs.com/merger/python-net) allows developers to combine multiple PNG documents in the preferred order and save them as a single file.

## About PNG File Format

PNG, Portable Network Graphics, refers to a type of raster image file format that uses lossless compression. This file format was created as a replacement of Graphics Interchange Format (GIF) and has no copyright limitations. However, PNG file format does not support animations. PNG file format supports lossless image compression that makes it popular among its users. With the passage of time, PNG has evolved as one of the most widely used image file formats.

### Download and Configure

Install GroupDocs.Merger for Python via .NET from PyPI with `pip install groupdocs-merger-net`. [Installation]({{< ref "merger/python-net/getting-started/installation" >}}) covers the other options.

### How to merge PNG files in horizontal mode

The following example demonstrates how to merge image files in horizontal mode with a few lines of Python code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) class and pass source image file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Create an instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) class and pass a [FileType](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain/filetype/) and a value of [ImageJoinMode](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinmode/) as constructor parameters.
* Add another image file to merge with [join](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/join/) method and pass instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) class as a method parameter. Repeat this step for other image documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) class [save](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/save/) method and specify the filename for the merged image file as parameter.

{{< tabs "merge-png-images-horizontally" >}}
{{< tab "merge_png_images_horizontally.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import ImageJoinOptions, ImageJoinMode

def merge_png_images_horizontally():
    with Merger("./sample1.png") as merger:
        image_join_options = ImageJoinOptions(FileType.PNG, ImageJoinMode.HORIZONTAL)
        merger.join("./sample2.png", image_join_options)
        merger.join("./sample3.png", image_join_options)
        merger.save("./merged.png")

if __name__ == "__main__":
    merge_png_images_horizontally()
```
{{< /tab >}}
{{< tab "sample1.png" >}}
{{< tab-text >}}
`sample1.png` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-png-images-using-python-net/sample1.png) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.png" >}}
{{< tab-text >}}
`sample2.png` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-png-images-using-python-net/sample2.png) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample3.png" >}}
{{< tab-text >}}
`sample3.png` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-png-images-using-python-net/sample3.png) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.png" >}}  
```text
Binary file (PNG, 787 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/how-to-merge-png-images-using-python-net/merge_png_images_horizontally/merged.png)
{{< /tab >}}
{{< /tabs >}}

### Code Examples

Please find more [use-cases and complete Python via .NET sources]({{< ref "merger/python-net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge PNG Live Demo

GroupDocs.Merger for Python via .NET provides an online [**PNG Merger App**](https://products.groupdocs.app/merger/png), which allows you to try it for free and check its quality and accuracy.