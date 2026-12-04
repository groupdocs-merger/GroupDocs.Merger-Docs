---
id: remove-document-password
url: merger/net/remove-document-password
title: Remove document password
weight: 4
description: "This article explains how to remove password for PDF, Word, Excel, PowerPoint documents by using GroupDocs.Merger for .NET."
keywords: Remove document password protection, Remove PDF password, Remove Word document password, Remove Excel spreadsheet password, Remove PowerPoint presentation password
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to remove password from password-protected document. Here are the steps to remove document password:

*   Initialize [LoadOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/loadoptions) class specifying current password;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream and pass [LoadOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/loadoptions) object to it;
*   Call [RemovePassword](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/removepassword) method;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

The following code sample demonstrates how to remove document password:

{{< tabs "remove-document-password" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.docx";
string filePathOut = "./result.docx";

LoadOptions loadOptions = new LoadOptions("SAMPLE_PASSWORD");

using (Merger merger = new Merger(filePath, loadOptions))
{
    merger.RemovePassword();
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/security-operations/remove-document-password/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 9 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/security-operations/remove-document-password/RemoveDocumentPassword/result.docx)
{{< /tab >}}
{{< /tabs >}}
