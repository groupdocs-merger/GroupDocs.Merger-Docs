---
id: merge-archives
url: merger/net/merge/archives
title: Merge archives
description: "Learn how to merge archive files, combine archive files into one file programmatically in C# language using GroupDocs.Merger for .NET library."
keywords: Merge archive files in C#, Combine archive files programmatically
productName: GroupDocs.Merger for .NET
toc: True
weight: 15
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge archive files in C#
    appDescription: Merge archive in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge archive files in C# 
        description: Learn how to merge archive files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
        steps:
        - name: Load source archive files 
          text: Create an instance of Merger class and pass source archive file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          archiveUrl: merger/net/images/merge-files-step-1.png
          archiveHeight: 157
          archiveWidth: 645
        - name: Add other archive files
          text: Add other archive files you want to merge into a single document with Join method of Merger class.
          archiveUrl: merger/net/images/merge-files-step-2.png
          archiveHeight: 144
          archiveWidth: 603
        - name: Merge archive files and save result 
          text: Call Merger class Save method and pass the filename for the resultant archive file as parameter.
          archiveUrl: merger/net/images/merge-files-step-3.png
          archiveHeight: 151
          archiveWidth: 646
---

## How to merge archive files in C\#

[GroupDocs.Merger](https://products.groupdocs.com/merger/net) allows developers to combine multiple ZIP documents in the preferred order and save them as a single file. You will not spend your time doing these operations manually on desktop software.
 With GroupDocs.Merger it is possible to combine archive documents of any archive extensions such as ZIP or TAR.

The following example demonstrates how to merge archive files with several lines of C# code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source archive file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Add another archive file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method. Repeat this step for other archive documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged archive file as parameter.

{{< tabs "merge-archives" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source archive file
using (Merger merger = new Merger("sample1.zip"))
{
    // Add another archive file to merge
    merger.Join("sample2.zip");
    // Merge archive files and save result
    merger.Save("./merged.zip");
}
```
{{< /tab >}}
{{< tab "sample1.zip" >}}
{{< tab-text >}}
`sample1.zip` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/archives/sample1.zip) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.zip" >}}
{{< tab-text >}}
`sample2.zip` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/archives/sample2.zip) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.zip" >}}  
```text
Binary file (ZIP, 1.2 MB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/archives/MergeArchives/merged.zip)
{{< /tab >}}
{{< /tabs >}}

### Merge different archive file formats

This section describes how to merge different archive file formats using GroupDocs.Merger API. Please look at the articles listed below:

* [How to merge archives to ZIP in C\#]({{< ref "merger/net/getting-started/use-cases/how-to-merge-archives-to-zip-using-csharp.md" >}})

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge Archives Live Demo

GroupDocs.Merger for .NET provides online [**ZIP Merger App**](https://products.groupdocs.app/merger/zip) and [**TAR Merger App**](https://products.groupdocs.app/merger/tar), which allow you to try it for free and check its quality and accuracy.