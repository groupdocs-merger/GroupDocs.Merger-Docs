---
id: add-document-password
url: merger/net/add-document-password
title: Add document password
weight: 1
description: "This article explains how to add document password for PDF, Word, Excel, PowerPoint and  other file types using GroupDocs.Merger for .NET."
keywords: Add document password, Add PDF password, Add Word password, Add Excel password, Add PowerPoint password
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**GroupDocs.Merger** allows to add document password. Here are the steps to add document password:

*   Initialize [AddPasswordOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/addpasswordoptions) class with new document password;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [AddPassword](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/addpassword) method and pass [AddPasswordOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/addpasswordoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

The following code sample demonstrates how to add document password.

{{< tabs "add-document-password" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.pptx";
string filePathOut = "./result.pptx";

AddPasswordOptions addOptions = new AddPasswordOptions("SAMPLE_PASSWORD");

using (Merger merger = new Merger(filePath))
{
    merger.AddPassword(addOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.pptx" >}}
{{< tab-text >}}
`sample.pptx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/security-operations/add-document-password/sample.pptx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.pptx" >}}  
```text
Binary file (PPTX, 202 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/security-operations/add-document-password/AddDocumentPassword/result.pptx)
{{< /tab >}}
{{< /tabs >}}
