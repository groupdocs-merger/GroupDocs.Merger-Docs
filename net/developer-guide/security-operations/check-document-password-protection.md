---
id: check-document-password-protection
url: merger/net/check-document-password-protection
title: Check document password-protection
weight: 3
description: "This article explains how to check whether PDF, Word, Excel, PowerPoint document is password protected or not, and how to do this using GroupDocs.Merger for .NET."
keywords: Check document password protection, Check PDF protected, Check Word document protected, Check Excel document protected
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to check document for password-protection. The result will be **true** if document has password for opening set, in other case **false** will be returned.

Here are the steps to check document password-protection:

*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [IsPasswordSet](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/ispasswordset) method.

The following code sample demonstrates how to check document password-protection.

{{< tabs "check-document-password-protection" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Merger;
// ...

bool isPasswordSet = false;
string filePath = "sample.xlsx";

using (Merger merger = new Merger(filePath))
{
    isPasswordSet = merger.IsPasswordSet();
}

Console.WriteLine($"Is password set: {isPasswordSet}");
```
{{< /tab >}}
{{< tab "sample.xlsx" >}}
{{< tab-text >}}
`sample.xlsx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/security-operations/check-document-password-protection/sample.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "check-document-password-protection.txt" >}}  
```text
Is password set: True
```
[Download full output](/merger/net/_output_files/developer-guide/security-operations/check-document-password-protection/CheckDocumentPasswordProtection/check-document-password-protection.txt)
{{< /tab >}}
{{< /tabs >}}
