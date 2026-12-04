---
id: get-supported-file-types
url: merger/net/get-supported-file-types
title: Get supported file types
weight: 1
description: "This article explains how to obtain supported file formats list when merge PDF, Word(DOC, DOCX), Excel(XLS, XLSX), PowerPoint(PPT, PPTX) documents with GroupDocs.Merger within your .NET applications."
keywords: Word, DOC, DOCX, Excel, XLS, XLSX, PowerPoint, PPT, PPTX
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to get the list of all [supported file types]({{< ref "merger/net/getting-started/supported-document-formats.md" >}}) by following the below steps:

*   Call [GetSupportedFileTypes](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain/filetype/getsupportedfiletypes) of [FileType](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain/filetype) class;
*   Enumerate through the collection of [FileType](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain/filetype) objects.

The following code sample demonstrates how to get supported file formats list.

{{< tabs "get-supported-file-types" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using GroupDocs.Merger.Domain;
// ...

IEnumerable<FileType> supportedFileTypes = FileType
    .GetSupportedFileTypes()
    .OrderBy(f => f.Extension);

foreach (FileType fileType in supportedFileTypes)
    Console.WriteLine(fileType);
```
{{< /tab >}}
{{< tab "get-supported-file-types.txt" >}}  
```text
7-Zip Compressed File (.7z)
Bitmap Image File (.bmp)
Bzip2 Compressed File (.bz2)
Comma Separated Values File (.csv)
Microsoft Word Document (.doc)
Word Open XML Macro-Enabled Document (.docm)
Microsoft Word Open XML Document (.docx)
Word Document Template (.dot)
Word Open XML Macro-Enabled Document Template (.dotm)
Word Open XML Document Template (.dotx)
[TRUNCATED]
```
[Download full output](/merger/net/_output_files/developer-guide/get-supported-file-types/GetSupportedFileTypes/get-supported-file-types.txt)
{{< /tab >}}
{{< /tabs >}}
