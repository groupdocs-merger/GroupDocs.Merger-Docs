---
id: merge-html
url: merger/net/merge/html
title: Merge HTML
description: "Learn how to merge HTML files, combine HTML files into one file programmatically in C# language using GroupDocs.Merger for .NET library."
keywords: Merge HTML files in C#, Combine HTML files programmatically
productName: GroupDocs.Merger for .NET
weight: 10
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge HTML files in C#
    appDescription: Merge HTML in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge HTML files in C# 
        description: Learn how to merge HTML files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
        steps:
        - name: Load source HTML files 
          text: Create an instance of Merger class and pass source HTML file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          imageUrl: merger/net/images/merge-files-step-1.png
          imageHeight: 157
          imageWidth: 645
        - name: Add other HTML files
          text: Add other HTML files you want to merge into a single document with Join method of Merger class.
          imageUrl: merger/net/images/merge-files-step-2.png
          imageHeight: 144
          imageWidth: 603
        - name: Merge HTML files and save result 
          text: Call Merger class Save method and pass the filename for the resultant HTML file as parameter.
          imageUrl: merger/net/images/merge-files-step-3.png
          imageHeight: 151
          imageWidth: 646
---

HTML (Hyper Text Markup Language) is the extension for web pages created for display in browsers. Known as language of the web, HTML has evolved with requirements of new information requirements to be displayed as part of web pages. The latest variant is known as HTML 5 that gives a lot of flexibility for working with the language. HTML pages are either received from server, where these are hosted, or can be loaded from local system as well.

## How to merge HTML files programmatically

When you need to merge multiple HTML pages into a single file you can do this  with help of [GroupDocs.Merger](https://products.groupdocs.com/merger/net) and all content like text, images, tables, graphs, forms etc. will be preserved.

The following in an example of how to merge HTML files programmatically:

* Create an instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source HTML file path as a constructor parameter. You may specify absolute or relative file path as per your requirements.
* Add another HTML file to merge with [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join) method. Repeat this step for other HTML documents you want to merge.
* Call [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save) method and specify the filename for the merged HTML file as parameter.

{{< tabs "merge-html-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source HTML file
using (Merger merger = new Merger("sample1.html"))
{
    // Add another HTML file to merge
    merger.Join("sample2.html");
    // Merge HTML files and save result
    merger.Save("./merged.html");
}
```
{{< /tab >}}
{{< tab "sample1.html" >}}
{{< tab-text >}}
`sample1.html` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/html/sample1.html) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.html" >}}
{{< tab-text >}}
`sample2.html` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/html/sample2.html) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.html" >}}  
```text
HTML file (113 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/html/MergeHtmlFiles/merged.html)
{{< /tab >}}
{{< /tabs >}}

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge HTML Live Demo

GroupDocs.Merger for .NET provides an online [**HTML Merger App**](https://products.groupdocs.app/merger/html), which allows you to try it for free and check its quality and accuracy.
