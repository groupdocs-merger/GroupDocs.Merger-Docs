---
id: change-page-orientation
url: merger/net/change-page-orientation
title: Change page orientation
weight: 8
description: "Following this guide you will learn how to change Word document page orientation to Portrait or Landscape using GroupDocs.Merger for .NET."
keywords: DOCX page orientation, Change Word page orientation, Page Portrait orientation, Page Landscape orientation, 
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to set **Portrait** or **Landscape** page orientation for specific or all document pages.

Here are the steps to change page orientation:

*   Initialize [OrientationOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/orientationoptions) class with desired orientation mode and page numbers;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [ChangeOrientation](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/changeorientation) method and pass [OrientationOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/orientationoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

The following code sample demonstrates how to change page orientation:

{{< tabs "change-orientation-of-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.docx";
string filePathOut = "./result.docx";

OrientationOptions orientationOptions = new OrientationOptions(OrientationMode.Landscape, new int[] { 3, 4 });

using (Merger merger = new Merger(filePath))
{
    merger.ChangeOrientation(orientationOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/change-page-orientation/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 16 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/change-page-orientation/ChangeOrientationOfPages/result.docx)
{{< /tab >}}
{{< /tabs >}}

## Change orientation of all pages

When no page numbers are specified, the orientation of every page is changed. This applies to PDF, XPS, Word processing, spreadsheet, Visio and presentation documents.

The following code sample demonstrates how to change the orientation of all document pages:

{{< tabs "change-orientation-of-all-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.docx";
string filePathOut = "./result.docx";

OrientationOptions orientationOptions = new OrientationOptions(OrientationMode.Landscape);

using (Merger merger = new Merger(filePath))
{
    merger.ChangeOrientation(orientationOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/change-page-orientation/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 16 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/change-page-orientation/ChangeOrientationOfAllPages/result.docx)
{{< /tab >}}
{{< /tabs >}}
