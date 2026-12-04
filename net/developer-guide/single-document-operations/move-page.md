---
id: move-page
url: merger/net/move-page
title: Move page
weight: 1
description: "This article demonstrates how to move document page to another position within PDF, Word, Excel, PowerPoint document using GroupDocs.Merger API."
keywords: Move document page, Move PDF page, Move Word document page, Move page to another position
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** provides a move page feature which allows you to manipulate page ordering by moving any page(s) to new position within a document.   
This can be done by following the steps below:

*   Initialise [MoveOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/moveoptions) class and specify current and new page numbers;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [MovePage](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/movepage) method and pass [MoveOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/moveoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and pass desired file path to save resultant document.

The following code sample demonstrates on how to move page to a new position:

{{< tabs "move-page" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

int pageNumber = 6;
int newPageNumber = 1;
MoveOptions moveOptions = new MoveOptions(pageNumber, newPageNumber);

using (Merger merger = new Merger("sample.xlsx"))
{
    merger.MovePage(moveOptions);
    merger.Save("./result.xlsx");
}
```
{{< /tab >}}
{{< tab "sample.xlsx" >}}
{{< tab-text >}}
`sample.xlsx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/move-page/sample.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.xlsx" >}}  
```text
Binary file (XLSX, 17 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/move-page/MovePage/result.xlsx)
{{< /tab >}}
{{< /tabs >}}
