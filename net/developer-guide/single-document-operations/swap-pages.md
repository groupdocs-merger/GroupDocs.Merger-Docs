---
id: swap-pages
url: merger/net/swap-pages
title: Swap pages
weight: 6
description: "This article explains how to rearrange document pages for PDF, Word, Excel, PowerPoint and many other file types using GroupDocs.Merger for .NET."
keywords: Swap document pages, Change document pages position, Rearrange document pages, Swap PDF pages, Swap Word document pages, Swap Excel worksheets, Rearrange PDF pages
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** allows to swap two pages positions within the source document. The result is a new document where two pages have their positions exchanged.

Here are the steps to swap document pages:
*   Initialize [SwapOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/swapoptions) class with page numbers to swap;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [SwapPages](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/swappages) method and pass [SwapOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/swapoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method specifying file path to save resultant document.

The following code sample demonstrates how to split document:

{{< tabs "swap-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.pptx";
string filePathOut = "./result.pptx";

int pageNumber1 = 3;
int pageNumber2 = 6;
SwapOptions swapOptions = new SwapOptions(pageNumber2, pageNumber1);

using (Merger merger = new Merger(filePath))
{
    merger.SwapPages(swapOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.pptx" >}}
{{< tab-text >}}
`sample.pptx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/swap-pages/sample.pptx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.pptx" >}}  
```text
Binary file (PPTX, 197 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/swap-pages/SwapPages/result.pptx)
{{< /tab >}}
{{< /tabs >}}
