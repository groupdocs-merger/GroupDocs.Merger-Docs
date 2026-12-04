---
id: how-to-merge-jpg-images-using-csharp
url: merger/net/getting-started/use-cases/how-to-merge-jpg-images-using-csharp
title: How to merge JPG images using C#
description: "Learn how to merge JPG image files, combine JPG image files into one file programmatically in C# language using GroupDocs.Merger for .NET library."
keywords: Merge JPG image files in C#, Combine JPG image files programmatically
productName: GroupDocs.Merger for .NET
weight: 1
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge JPG image files in C#
    appDescription: Merge JPG image in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge JPG image files in C# 
        description: Learn how to merge JPG image files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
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

## JPG Merger .NET API

[GroupDocs.Merger](https://products.groupdocs.com/merger/net) allows developers to combine multiple JPG documents in the preferred order and save them as a single file.

## About JPG File Format

JPEG is a type of image format that is saved using the method of lossy compression. The output image, as result of compression, is a trade-off between storage size and image quality. Users can adjust the compression level to achieve the desired quality level while at the same time reduce the storage size. Image quality is negligibly affected if 10:1 compression is applied to the image. The higher the compression value, the higher the degradation in image quality.

### Download and Configure

Use the [downloads section](https://downloads.groupdocs.com/merger/net) to download API DLLs or MSI installer or NuGet:
```csharp
PM> Install-Package GroupDocs.Merger
```

### Source JPG images

!["Sample1.jpg"](/merger/net/images/jpg/sample1.jpg)
!["Sample2.jpg"](/merger/net/images/jpg/sample2.jpg)
!["Sample3.jpg"](/merger/net/images/jpg/sample3.jpg)

### How to merge JPG files as photo collage

The following example demonstrates how to merge image files as photo collage with several lines of C# code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source image file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Create an instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinoptions) class and pass enum value of [ImageJoinMode](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinmode) as a constructor parameter.
* Add another image file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method and pass instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinoptions) class as a method parameter. Repeat this step for other image documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged image file as parameter.

{{< tabs "merge-jpg-images-as-collage" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source image file
using (Merger merger = new Merger("sample1.jpg"))
{
    // Define image join options with horizontal join mode
    ImageJoinOptions joinOptions = new ImageJoinOptions(ImageJoinMode.Horizontal);
    // Add another image file to merge
    merger.Join("sample2.jpg", joinOptions);
    // Define image join options with vertical join mode
    joinOptions = new ImageJoinOptions(ImageJoinMode.Vertical);
    // Add next image file to merge
    merger.Join("sample3.jpg", joinOptions);
    // Merge image files and save result
    merger.Save("./merged.jpg");
}
```
{{< /tab >}}
{{< tab "sample1.jpg" >}}
{{< tab-text >}}
`sample1.jpg` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-jpg-images-using-csharp/sample1.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.jpg" >}}
{{< tab-text >}}
`sample2.jpg` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-jpg-images-using-csharp/sample2.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample3.jpg" >}}
{{< tab-text >}}
`sample3.jpg` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-jpg-images-using-csharp/sample3.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.jpg" >}}  
```text
Binary file (JPG, 113 KB)
```
[Download full output](/merger/net/_output_files/getting-started/use-cases/how-to-merge-jpg-images-using-csharp/MergeJpgImagesAsCollage/merged.jpg)
{{< /tab >}}
{{< /tabs >}}

### Result merged JPG image

!["Merged.jpg"](/merger/net/images/jpg/merged_grid.jpg)

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge JPG Live Demo

GroupDocs.Merger for .NET provides an online [**JPG Merger App**](https://products.groupdocs.app/merger/jpg), which allows you to try it for free and check its quality and accuracy.