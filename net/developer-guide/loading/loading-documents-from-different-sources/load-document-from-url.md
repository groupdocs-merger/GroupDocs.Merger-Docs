---
id: load-document-from-url
url: merger/net/load-document-from-url
title: Load document from URL
weight: 3
description: "This article explains how to load PDF, Word, Excel, PowerPoint documents from URL when using GroupDocs.Merger for .NET."
keywords: Load document from URL, Load document by URL GroupDocs.Merger
productName: GroupDocs.Merger for .NET
hideChildren: False
---
The following example downloads a document into memory and opens it from a stream:

{{< tabs "load-document-from-url" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.IO;
using System.Net.Http;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Result;
// ...

string url = "https://docs.groupdocs.com/merger/net/_sample_files/developer-guide/loading/loading-documents-from-different-sources/load-document-from-url/sample.pdf";

// Download the document into memory
using HttpClient client = new HttpClient();
byte[] content = await client.GetByteArrayAsync(url);

using (Merger merger = new Merger(new MemoryStream(content)))
{
    IDocumentInfo info = merger.GetDocumentInfo();
    Console.WriteLine($"Format: {info.Type.FileFormat}");
    Console.WriteLine($"Pages: {info.PageCount}");
}
```
{{< /tab >}}
{{< tab "sample.pdf" >}}
{{< tab-text >}}
`sample.pdf` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/loading/loading-documents-from-different-sources/load-document-from-url/sample.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "load-document-from-url.txt" >}}  
```text
Format: Portable Document Format File
Pages: 3
```
[Download full output](/merger/net/_output_files/developer-guide/loading/loading-documents-from-different-sources/load-document-from-url/LoadDocumentFromUrl/load-document-from-url.txt)
{{< /tab >}}
{{< /tabs >}}
