---
id: how-to-merge-bmp-images-using-python-net
url: merger/python-net/getting-started/use-cases/how-to-merge-bmp-images-using-python-net
title: How to merge BMP images using Python via .NET
description: "Learn how to merge BMP image files, combine BMP image files into one file programmatically in python-net language using GroupDocs.Merger for Python via .NET library."
keywords: Merge BMP image files in Python via .NET, Combine BMP image files programmatically
productName: GroupDocs.Merger for Python via .NET
weight: 3
structuredData:
    productCode: merger
    productPlatform: python-net
    appName: Merge BMP image files in Python via .NET
    appDescription: Merge BMP image in a quick and efficient way using python-net language and GroupDocs.Merger for Python via .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge BMP image files in Python via .NET 
        description: Learn how to merge BMP image files in python-net language and GroupDocs.Merger for Python via .NET API, without the use of any third-party software like Microsoft or Open Office.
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

## BMP Merger Python via .NET API

[GroupDocs.Merger](https://products.groupdocs.com/merger/python-net) allows developers to combine multiple BMP documents in the preferred order and save them as a single file.

## About BMP File Format

Files having extension .BMP represent Bitmap Image files that are used to store bitmap digital images. These images are independent of graphics adapter and are also called device independent bitmap (DIB) file format. This independency serves the purpose of opening the file on multiple platforms such as Microsoft Windows and Mac. The BMP file format can store data as two-dimensional digital images in both monochrome as well as color format with various colour depths.

### Download and Configure

Install GroupDocs.Merger for Python via .NET from PyPI with `pip install groupdocs-merger-net`. [Installation]({{< ref "merger/python-net/getting-started/installation" >}}) covers the other options.

### How to merge BMP files in vertical mode

The following example demonstrates how to merge image files in vertical mode with a few lines of Python code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) class and pass source image file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Create an instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) class and pass a [FileType](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain/filetype/) and a value of [ImageJoinMode](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinmode/) as constructor parameters.
* Add another image file to merge with [join](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/join/) method and pass instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) class as a method parameter. Repeat this step for other image documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) class [save](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/save/) method and specify the filename for the merged image file as parameter.

{{< tabs "merge-bmp-images-vertically" >}}
{{< tab "merge_bmp_images_vertically.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import ImageJoinOptions, ImageJoinMode

def merge_bmp_images_vertically():
    with Merger("./sample1.bmp") as merger:
        image_join_options = ImageJoinOptions(FileType.BMP, ImageJoinMode.VERTICAL)
        merger.join("./sample2.bmp", image_join_options)
        merger.join("./sample3.bmp", image_join_options)
        merger.save("./merged.bmp")

if __name__ == "__main__":
    merge_bmp_images_vertically()
```
{{< /tab >}}
{{< tab "sample1.bmp" >}}
{{< tab-text >}}
`sample1.bmp` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-bmp-images-using-python-net/sample1.bmp) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.bmp" >}}
{{< tab-text >}}
`sample2.bmp` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-bmp-images-using-python-net/sample2.bmp) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample3.bmp" >}}
{{< tab-text >}}
`sample3.bmp` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/use-cases/how-to-merge-bmp-images-using-python-net/sample3.bmp) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.bmp" >}}  
```text
Binary file (BMP, 3.2 MB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/how-to-merge-bmp-images-using-python-net/merge_bmp_images_vertically/merged.bmp)
{{< /tab >}}
{{< /tabs >}}

### Code Examples

Please find more [use-cases and complete Python via .NET sources]({{< ref "merger/python-net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge BMP Live Demo

GroupDocs.Merger for Python via .NET provides an online [**BMP Merger App**](https://products.groupdocs.app/merger/bmp), which allows you to try it for free and check its quality and accuracy.