---
id: get-document-information
url: merger/net/get-document-information
title: Get document information
weight: 2
description: "This article explains how to detect document file type and calculate pages count when merge PDF, Word(DOC, DOCX), Excel(XLS, XLSX), PowerPoint(PPT, PPTX) files with GroupDocs.Merger."
keywords: Word, DOC, DOCX, Excel, XLS, XLSX, PowerPoint, PPT, PPTX
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to get document information which includes:
*   [Type](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.result/documentinfo/type) - indicates document file type, extension, format name etc.
*   [PageCount](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.result/documentinfo/pagecount) - indicates count of pages for text processing document, worksheets in a spreadsheet or slides in a presentation;
*   [Page info](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.result/ipageinfo) - describes properties for each document page. For example, height and width in pixels when document page is previewed as image, page number, visibility etc.

The following code sample demonstrates how to get document information.
{{< tabs "get-document-information" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Result;
// ...

using (Merger merger = new Merger("sample.vsdx"))
{
    IDocumentInfo info = merger.GetDocumentInfo();
    Console.WriteLine($"Format: {info.Type.FileFormat}");
    Console.WriteLine($"Pages: {info.PageCount}");
    Console.WriteLine($"Size: {info.Size} bytes");
    foreach (IPageInfo page in info.Pages)
    {
        Console.WriteLine($"  page {page.Number}: {page.Width}x{page.Height}");
    }
}
```
{{< /tab >}}
{{< tab "sample.vsdx" >}}
{{< tab-text >}}
`sample.vsdx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/get-document-information/sample.vsdx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "get-document-information.txt" >}}  
```text
Format: Visio Drawing
Pages: 3
Size: 11619 bytes
  page 1: 16x11
  page 2: 8x11
  page 3: 11x8
```
[Download full output](/merger/net/_output_files/developer-guide/get-document-information/GetDocumentInformation/get-document-information.txt)
{{< /tab >}}
{{< /tabs >}}
