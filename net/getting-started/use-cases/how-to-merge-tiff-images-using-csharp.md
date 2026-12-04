---
id: how-to-merge-tiff-images-using-csharp
url: merger/net/getting-started/use-cases/how-to-merge-tiff-images-using-csharp
title: How to merge TIFF images using C#
description: "Learn how to merge TIFF image files, combine TIFF image files into one file programmatically in C# language using GroupDocs.Merger for .NET library."
keywords: Merge TIFF image files in C#, Combine TIFF image files programmatically
productName: GroupDocs.Merger for .NET
weight: 6
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge TIFF image files in C#
    appDescription: Merge TIFF image in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge TIFF image files in C# 
        description: Learn how to merge TIFF image files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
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

## TIFF Merger .NET API

[GroupDocs.Merger](https://products.groupdocs.com/merger/net) allows developers to combine multiple TIFF documents in the preferred order and save them as a single file.

## About TIFF File Format

TIFF, Tag Image File Format, is a computer file used to store raster graphics and image information. A favorite among photographers, TIFFs are a handy way to store high-quality images before editing if you want to avoid lossy file formats.

### Download and Configure

Use the [downloads section](https://downloads.groupdocs.com/merger/net) to download API DLLs or MSI installer or NuGet:
```csharp
PM> Install-Package GroupDocs.Merger
```

### Source TIFF images

!["Sample1.tiff"](/merger/net/images/jpg/sample1.jpg)
!["Sample2.tiff"](/merger/net/images/jpg/sample2.jpg)
!["Sample3.tiff"](/merger/net/images/jpg/sample3.jpg)

### How to merge TIFF files in vertical mode

The following example demonstrates how to merge image files in vertical mode with several lines of C# code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source image file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Create an instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinoptions) class and pass enum value of [ImageJoinMode](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinmode) as a constructor parameter.
* Add another image file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method and pass instance of [ImageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinoptions) class as a method parameter. Repeat this step for other image documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged image file as parameter.

{{< tabs "merge-tiff-images-vertically" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source image file
using (Merger merger = new Merger("sample1.tiff"))
{
    // Define image join options with vertical join mode
    ImageJoinOptions joinOptions = new ImageJoinOptions(ImageJoinMode.Vertical);
    // Add another image file to merge
    merger.Join("sample2.tiff", joinOptions);
    // Add next image file to merge
    merger.Join("sample3.tiff", joinOptions);
    // Merge image files and save result
    merger.Save("./merged.tiff");
}
```
{{< /tab >}}
{{< tab "sample1.tiff" >}}
{{< tab-text >}}
`sample1.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/sample1.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.tiff" >}}
{{< tab-text >}}
`sample2.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/sample2.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample3.tiff" >}}
{{< tab-text >}}
`sample3.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/sample3.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

### Result merged TIFF image

!["Merged.tiff"](/merger/net/images/jpg/merged_vertical.jpg)

### How to merge TIFF files page by page

A TIFF file can contain several pages (frames). When you join TIFF files without [ImageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/imagejoinoptions), their pages are appended one after another into a multi-page TIFF:

{{< tabs "merge-tiff-files-page-by-page" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source TIFF file
using (Merger merger = new Merger("scans1.tiff"))
{
    // Append all pages of another TIFF file
    merger.Join("scans2.tiff");
    // Save the multi-page result
    merger.Save("./merged.tiff");
}
```
{{< /tab >}}
{{< tab "scans1.tiff" >}}
{{< tab-text >}}
`scans1.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/scans1.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "scans2.tiff" >}}
{{< tab-text >}}
`scans2.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/scans2.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.tiff" >}}  
```text
Binary file (TIFF, 202 KB)
```
[Download full output](/merger/net/_output_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/MergeTiffFilesPageByPage/merged.tiff)
{{< /tab >}}
{{< /tabs >}}

To choose which pages to keep and in which order, use [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/). Pages can be taken from any of the files, including the first one. The document is identified by its index (starting from 0) and the page by its number (starting from 1):

{{< tabs "merge-tiff-pages-in-order" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Builders;
// ...

using (Merger merger = new Merger("scans1.tiff"))
{
    merger.Join("scans2.tiff");

    PageBuilder pageBuilder = merger.CreatePageBuilder();
    // Page 3 of the first file, page 2 of the second file, then page 1 of the first file
    // AddPage takes the document's index (0 is the document the Merger opened, 1 the first one joined) and the page number
    pageBuilder.AddPage(0, 3);
    pageBuilder.AddPage(1, 2);
    pageBuilder.AddPage(0, 1);

    merger.ApplyPageBuilder(pageBuilder);
    merger.Save("./merged.tiff");
}
```
{{< /tab >}}
{{< tab "scans1.tiff" >}}
{{< tab-text >}}
`scans1.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/scans1.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "scans2.tiff" >}}
{{< tab-text >}}
`scans2.tiff` is a sample file used in this example. Click [here](/merger/net/_sample_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/scans2.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.tiff" >}}  
```text
Binary file (TIFF, 142 KB)
```
[Download full output](/merger/net/_output_files/getting-started/use-cases/how-to-merge-tiff-images-using-csharp/MergeTiffPagesInOrder/merged.tiff)
{{< /tab >}}
{{< /tabs >}}

{{< alert style="warning" >}}
`PageBuilder` is not available after a join with `ImageJoinOptions`: the images are then composed into one layout rather than a page sequence, so `CreatePageBuilder` and `ApplyPageBuilder` throw `GroupDocsMergerException`. Join TIFF files without `ImageJoinOptions` to compose them page by page.
{{< /alert >}}

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge TIFF Live Demo

GroupDocs.Merger for .NET provides an online [**TIFF Merger App**](https://products.groupdocs.app/merger/tiff), which allows you to try it for free and check its quality and accuracy.