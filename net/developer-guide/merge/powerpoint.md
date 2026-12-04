---
id: merge-powerpoint
url: merger/net/merge/powerpoint
title: Merge PowerPoint Presentations
weight: 50
description: "This article demonstrates how to merge PowerPoint presentation files of PPT, PPTX, ODP and may other formats with couple C# code lines and GroupDocs.Merger for .NET."
keywords: Merge Presentations, Merge PPT files, Merge PPTX files
productName: GroupDocs.Merger for .NET
hideChildren: False
toc: True
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge PPSX files in C#
    appDescription: Merge PPSX in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge PPSX files in C# 
        description: Learn how to merge PPSX files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
        steps:
        - name: Load source PPSX files 
          text: Create an instance of Merger class and pass source PPSX file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          imageUrl: merger/net/images/merge-files-step-1.png
          imageHeight: 157
          imageWidth: 645
        - name: Add other PPSX files
          text: Add other PPSX files you want to merge into a single document with Join method of Merger class.
          imageUrl: merger/net/images/merge-files-step-2.png
          imageHeight: 144
          imageWidth: 603
        - name: Merge PPSX files and save result 
          text: Call Merger class Save method and pass the filename for the resultant PPSX file as parameter.
          imageUrl: merger/net/images/merge-files-step-3.png
          imageHeight: 151
          imageWidth: 646
---

You must be familiar with **PPTX** and **PPT** extension files, these are Presentation file formats that store collection of records to accommodate presentation data such as: slides, shapes, text, animations, video, audio and embedded objects. A presentation can be saved/converted into other file formats as well such as PDF, BMP, PNG, JPEG, and XPS.

Common Presentation file extensions and their associated file formats include **PPTX**, **PPT**, **PPSX** and **PPS**.

## How to merge PPSX presentations

PPSX, Power Point Slide Show, file are created using Microsoft PowerPoint 2007 and above for Slide Show purpose. It is an update to the PPS file format that was supported by Microsoft PowerPoint 97-2003 versions. When a PPSX file is shared with another user and opened, it starts as PowerPoint show unlike PPTX file that opens in editable mode. The sequence of slide show is the same as in the original presentation. All the slides accompany the images, sounds and other embedded media accompany the presentation slides to the PPSX during the slideshow.

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source PPSX file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Add another PPSX file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method. Repeat this step for other PPSX documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged PPSX file as parameter.

{{< tabs "merge-ppsx-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source PPSX file
using (Merger merger = new Merger("sample1.ppsx"))
{
    // Add another PPSX file to merge
    merger.Join("sample2.ppsx");
    // Merge PPSX files and save result
    merger.Save("./merged.ppsx");
}
```
{{< /tab >}}
{{< tab "sample1.ppsx" >}}
{{< tab-text >}}
`sample1.ppsx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/powerpoint/sample1.ppsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.ppsx" >}}
{{< tab-text >}}
`sample2.ppsx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/powerpoint/sample2.ppsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.ppsx" >}}  
```text
Binary file (PPSX, 348 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/powerpoint/MergePpsxFiles/merged.ppsx)
{{< /tab >}}
{{< /tabs >}}

NOTE: You may merge other Presentation formats like PPTX, PPT and PPS in the same way as shown above. For this provide files by specifying their names with extension.

## How to merge PPTX streams

Please read the following article: [How to correctly merge PPTX streams]({{< ref "merger/net/getting-started/use-cases/how-to-correctly-merge-documents-using-csharp.md" >}})

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge PowerPoint Live Demo

GroupDocs.Merger for .NET provides an online [**PowerPoint Merger App**](https://products.groupdocs.app/merger/powerpoint), which allows you to try it for free and check its quality and accuracy.
