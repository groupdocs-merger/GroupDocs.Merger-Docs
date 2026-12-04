---
id: load-document-from-local-disk
url: merger/net/load-document-from-local-disk
title: Load document from local disk
weight: 1
description: "This article explains how to load PDF, Word, Excel, PowerPoint documents from local disk when using GroupDocs.Merger for .NET."
keywords: Load document from local disk, Load document from file path, Load document with GroupDocs.Merger, PDF, Word, Excel, PowerPoint
productName: GroupDocs.Merger for .NET
hideChildren: False
---
When the source document is located on the local disk **[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows you to load it via [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class constructor specifying absolute or relative path to it.  
The following code snippet shows how to load documents from local disk.

{{< tabs "load-document-from-local-disk" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Result;
// ...

string filePath = "sample.docx";
using (Merger merger = new Merger(filePath))
{
    IDocumentInfo info = merger.GetDocumentInfo();
    Console.WriteLine($"Format: {info.Type.FileFormat}");
    Console.WriteLine($"Pages: {info.PageCount}");
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/loading/loading-documents-from-different-sources/load-document-from-local-disk/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "load-document-from-local-disk.txt" >}}  
```text
Format: Microsoft Word Open XML Document
Pages: 2
```
[Download full output](/merger/net/_output_files/developer-guide/loading/loading-documents-from-different-sources/load-document-from-local-disk/LoadDocumentFromLocalDisk/load-document-from-local-disk.txt)
{{< /tab >}}
{{< /tabs >}}
