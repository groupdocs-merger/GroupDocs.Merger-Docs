---
id: fluent-syntax
url: merger/net/fluent-syntax
title: Fluent syntax
weight: 6
description: "Following this guide you will learn how to use fluent syntax of GroupDocs.Merger for .NET API."
keywords: Merger fluent syntax
productName: GroupDocs.Merger for .NET
hideChildren: False
---
Fluent syntax provides a compact call for most public methods of **[GroupDocs.Merger](https://products.groupdocs.com/merger/net)**.

These methods include:
* Join two or more documents,
* Join a specific or group of pages from various documents,
* Split a document into several resultant documents,
* Split document by providing specific page numbers,
* Change page position within a document,
* Remove single or multiple pages from the document,
* Rotate the page to an angle of 90, 180, or 270 degrees,
* Swap the position of two pages within a document,
* Extract a specific page or a range of pages from the document,
* Change page orientation (portrait, landscape) of specific or all pages within a document,
* Set, update or remove the document password,
* etc.
  
Please see the example how to use the fluent syntax below:

{{< tabs "merge-documents-with-fluent-syntax" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

using (Merger merger = new Merger("document1.pdf"))
{
    merger
    .Join("document2.docx")
    .Join("document3.pptx")
    .Join("document4.xlsx")
    .Save("./merged.pdf");
}
```
{{< /tab >}}
{{< tab "document1.pdf" >}}
{{< tab-text >}}
`document1.pdf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/fluent-syntax/document1.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "document2.docx" >}}
{{< tab-text >}}
`document2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/fluent-syntax/document2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "document3.pptx" >}}
{{< tab-text >}}
`document3.pptx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/fluent-syntax/document3.pptx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "document4.xlsx" >}}
{{< tab-text >}}
`document4.xlsx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/fluent-syntax/document4.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.pdf" >}}  
```text
Binary file (PDF, 1000 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/fluent-syntax/MergeDocumentsWithFluentSyntax/merged.pdf)
{{< /tab >}}
{{< /tabs >}}

