---
id: add-password-to-pdf-with-permissions
url: merger/net/add-password-to-pdf-with-permissions
title: Add password to PDF with permissions
weight: 2
description: "This article explains how to add password for PDF document with permissions using GroupDocs.Merger for .NET."
keywords: Add password to PDF with permissions
productName: GroupDocs.Merger for .NET
hideChildren: False
---
You can easy protect PDF document with permissions, using the "GroupDocs.Merger for .NET" product.

The following example demonstrates how to secure PDF document with permissions in C# code:

*   Initialize [PdfSecurityOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/PdfSecurityOptions) class with new document password and set Permissions property with enum value of [PdfSecurityPermissions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/PdfSecurityPermissions);
*   Set the OwnerPassword property to a password of its own: without it, the document password is the owner's as well, and the permissions restrict no one who can open the document;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [AddPassword](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/addpassword) method and pass [PdfSecurityOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/PdfSecurityOptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

{{< tabs "add-password-to-pdf-with-permissions" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.pdf";
string filePathOut = "./result.pdf";

PdfSecurityOptions pdfSecurityOptions = new PdfSecurityOptions("SAMPLE_PASSWORD");
// Give the owner a password of their own, so the permissions bind whoever opens the file with SAMPLE_PASSWORD
pdfSecurityOptions.OwnerPassword = "OWNER_PASSWORD";
pdfSecurityOptions.Permissions = PdfSecurityPermissions.DenyModification;

using (Merger merger = new Merger(filePath))
{
    merger.AddPassword(pdfSecurityOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.pdf" >}}
{{< tab-text >}}
`sample.pdf` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/security-operations/add-password-to-pdf-with-permissions/sample.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.pdf" >}}  
```text
Binary file (PDF, 204 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/security-operations/add-password-to-pdf-with-permissions/AddPasswordToPdfWithPermissions/result.pdf)
{{< /tab >}}
{{< /tabs >}}
