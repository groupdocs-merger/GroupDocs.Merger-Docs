---
id: load-password-protected-document
url: merger/net/load-password-protected-document
title: Load password-protected document
weight: 2
description: "This article explains how to load password-protected PDF, Word, Excel, PowerPoint documents when using GroupDocs.Merger for .NET."
keywords: Load password-protected document, Load protected document with GroupDocs.Merger
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to manipulate with documents that are protected with a password.

The following are the steps to load password-protected documents.

*   Instantiate [LoadOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/loadoptions) object and specify source document password;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream and [LoadOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/loadoptions) object created at previous step.

The following code sample shows how to load password-protected documents.

{{< tabs "load-password-protected-document" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
using GroupDocs.Merger.Domain.Result;
// ...

string filePath = "sample.docx";
LoadOptions loadOptions = new LoadOptions("SAMPLE_PASSWORD");

using (Merger merger = new Merger(filePath, loadOptions))
{
    IDocumentInfo info = merger.GetDocumentInfo();
    Console.WriteLine($"Format: {info.Type.FileFormat}");
    Console.WriteLine($"Pages: {info.PageCount}");
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/loading/load-password-protected-document/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "load-password-protected-document.txt" >}}  
```text
Format: Microsoft Word Open XML Document
Pages: 2
```
[Download full output](/merger/net/_output_files/developer-guide/loading/load-password-protected-document/LoadPasswordProtectedDocument/load-password-protected-document.txt)
{{< /tab >}}
{{< /tabs >}}
