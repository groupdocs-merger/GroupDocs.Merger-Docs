---
id: remove-pages
url: merger/net/remove-pages
title: Remove pages
weight: 2
description: "Follow this guide and learn how to remove page from PDF or Word document, delete worksheet from Excel file or remove slides from PowerPoint presentations with GroupDocs.Merger API."
keywords: Remove page from document, Delete page from document, Remove page, Delete page
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** provides an ability to remove single page or a collection of specific page numbers from the source document.   
Here are the steps to remove document page(s):

{{< alert style="warning" >}}
Specify at least one page number. Calling `RemovePages` without page numbers (for example, with `new RemoveOptions()`) throws `GroupDocsMergerException` ("There are no page numbers to remove.").
{{< /alert >}}


*   Initialise [RemoveOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/removeoptions) class with page numbers to remove;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [RemovePages](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/removepages) method and pass [RemoveOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/removeoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and pass desired file path to save resultant document.

The following code sample demonstrates how to remove document pages:

{{< tabs "remove-pages" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.one";
string filePathOut = "./result.one";

RemoveOptions removeOptions = new RemoveOptions(new int[] { 3, 5 });

using (Merger merger = new Merger(filePath))
{
    merger.RemovePages(removeOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.one" >}}
{{< tab-text >}}
`sample.one` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/single-document-operations/remove-pages/sample.one) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.one" >}}  
```text
Binary file (ONE, 17 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/single-document-operations/remove-pages/RemovePages/result.one)
{{< /tab >}}
{{< /tabs >}}
