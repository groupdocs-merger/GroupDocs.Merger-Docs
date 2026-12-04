---
id: rotate-pages
url: merger/net/rotate-pages
title: Rotate pages
weight: 9
description: "Following this guide you will learn how to change PDF document page rotation angle using GroupDocs.Merger for .NET API."
keywords: Rotate PDF pages, Rotate document pages, Change PDF page rotation angle 
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to change page rotation angle by setting it to 90, 180 or 270 degrees for specific or all document pages.  
Here are the steps to change page rotation:

*   Initialize [RotateOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/rotateoptions) class with desired rotation angle and page numbers;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [Rotate](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/rotate) method and pass [RotateOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/rotateoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

The following code sample demonstrates how to change page rotation:

{{< tabs "rotate-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.pdf";
string filePathOut = "./result.pdf";

RotateOptions rotateOptions = new RotateOptions(RotateMode.Rotate180, new int[] { 2, 3, 6 });

using (Merger merger = new Merger(filePath))
{
    merger.Rotate(rotateOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.pdf" >}}
{{< tab-text >}}
`sample.pdf` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/rotate-pages/sample.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.pdf" >}}  
```text
Binary file (PDF, 323 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/rotate-pages/RotatePages/result.pdf)
{{< /tab >}}
{{< /tabs >}}

## Rotate all pages

When no page numbers are specified, every page of the document is rotated.

The following code sample demonstrates how to rotate all document pages:

{{< tabs "rotate-all-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.pdf";
string filePathOut = "./result.pdf";

RotateOptions rotateOptions = new RotateOptions(RotateMode.Rotate90);

using (Merger merger = new Merger(filePath))
{
    merger.Rotate(rotateOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.pdf" >}}
{{< tab-text >}}
`sample.pdf` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/rotate-pages/sample.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.pdf" >}}  
```text
Binary file (PDF, 328 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/rotate-pages/RotateAllPages/result.pdf)
{{< /tab >}}
{{< /tabs >}}
