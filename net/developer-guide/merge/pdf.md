---
id: merge-pdf
url: merger/net/merge/pdf
title: Merge PDF
description: "Learn how to merge PDF files, combine PDF files into one file programmatically in C# language using GroupDocs.Merger for .NET library."
keywords: Merge PDF files in C#, Combine PDF files programmatically
productName: GroupDocs.Merger for .NET
weight: 30
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge PDF files in C#
    appDescription: Merge PDF in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge PDF files in C# 
        description: Learn how to merge PDF files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
        steps:
        - name: Load source PDF files 
          text: Create an instance of Merger class and pass source PDF file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          imageUrl: merger/net/images/merge-files-step-1.png
          imageHeight: 157
          imageWidth: 645
        - name: Add other PDF files
          text: Add other PDF files you want to merge into a single document with Join method of Merger class.
          imageUrl: merger/net/images/merge-files-step-2.png
          imageHeight: 144
          imageWidth: 603
        - name: Merge PDF files and save result 
          text: Call Merger class Save method and pass the filename for the resultant PDF file as parameter.
          imageUrl: merger/net/images/merge-files-step-3.png
          imageHeight: 151
          imageWidth: 646
---

## How to merge PDF files in C\#

[GroupDocs.Merger](https://products.groupdocs.com/merger/net) allows developers to merge PDF files when it's needed to organize multiple
 PDF files into single document or send fewer attachments etc. And you can do this without any third-party software or manual work involved.
 With GroupDocs.Merger it is possible to combine PDF documents of any size and structure - all text, images, tables, graphs, forms and other content will be preserved.

The following example demonstrates how to merge PDF files with several lines of C# code:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source PDF file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Add another PDF file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method. Repeat this step for other PDF documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged PDF file as parameter.

{{< tabs "merge-pdf-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source PDF file
using (Merger merger = new Merger("sample1.pdf"))
{
    // Add another PDF file to merge
    merger.Join("sample2.pdf");
    // Merge PDF files and save result
    merger.Save("./merged.pdf");
}
```
{{< /tab >}}
{{< tab "sample1.pdf" >}}
{{< tab-text >}}
`sample1.pdf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/pdf/sample1.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.pdf" >}}
{{< tab-text >}}
`sample2.pdf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/pdf/sample2.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.pdf" >}}  
```text
Binary file (PDF, 602 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/pdf/MergePdfFiles/merged.pdf)
{{< /tab >}}
{{< /tabs >}}

### How to merge PDF files with bookmarks in C\#

Also, there is an ability to merge Pdf files with bookmarks, please see an according example below:

{{< tabs "merge-pdf-files-with-bookmarks" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source PDF file
using (Merger merger = new Merger("sample1.pdf"))
{
    // Init PdfJoinOptions with UseBookmarks flag
    PdfJoinOptions pdfJoinOptions = new PdfJoinOptions();
    pdfJoinOptions.UseBookmarks = true;
    // Add another PDF file to merge
    merger.Join("sample2.pdf", pdfJoinOptions);
    // Merge PDF files and save result
    merger.Save("./merged.pdf");
}
```
{{< /tab >}}
{{< tab "sample1.pdf" >}}
{{< tab-text >}}
`sample1.pdf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/pdf/sample1.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.pdf" >}}
{{< tab-text >}}
`sample2.pdf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/pdf/sample2.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.pdf" >}}  
```text
Binary file (PDF, 602 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/pdf/MergePdfFilesWithBookmarks/merged.pdf)
{{< /tab >}}
{{< /tabs >}}

### How to correctly merge PDF streams in C\#

You can read the following article: [How to correctly merge PDF streams]({{< ref "merger/net/getting-started/use-cases/how-to-correctly-merge-documents-using-csharp.md" >}})

### About PDF File Format

Portable Document Format (PDF) is a type of document created by Adobe back in the 1990s. The purpose of this file format was to introduce a standard for representation of documents and other reference material in a format that is independent of application software, hardware as well as Operating System. PDF files can be opened in Adobe Acrobat Reader/Writer as well in most modern browsers like Chrome, Safari, Firefox via extensions/plug-ins.

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge PDF Live Demo

GroupDocs.Merger for .NET provides an online [**PDF Merger App**](https://products.groupdocs.app/merger/pdf), which allows you to try it for free and check its quality and accuracy.

[!["Merge PDF"](/merger/net/images/merge/merge-pdf.png)](https://products.groupdocs.app/merger/pdf)