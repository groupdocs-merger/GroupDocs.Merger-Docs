---
id: merge-pages-in-arbitrary-order
url: merger/net/merge-pages-in-arbitrary-order
title: Merge pages in the arbitrary order
weight: 120
description: "This article explains how to merge arbitrary pages from different documents into a single PDF, DOCX, Excel or PowerPoint document using GroupDocs.Merger for .NET."
keywords: Merge PDF pages into one PDF document, Combine document pages into single document, Merge pages into document using GroupDocs.Merger for .NET
productName: GroupDocs.Merger for .NET
toc: True
hideChildren: False
---
With **[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** you can combine different pages from multiple source documents into a single document. 

* To merge the entire first document along with specific pages from the second and subsequent documents, you can make use of the [PageJoinOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/pagejoinoptions/) object, which is explained in detail in the [Merge pages from various documents]({{< ref "merger/net/developer-guide/merge/merge-pages-from-various-documents.md" >}}) section.

* To merge arbitrary pages from all the source documents, you can use the [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/) object, which is explained on this page.


Using the [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/) object, you can define the specific order in which the pages from the source documents will be combined. For instance, you can merge the 3rd page from Document A with the 2nd page from Document B and then with the 1st page from Document A.

To start using the `PageBuilder` class, you need to create an instance of it. You can then use the `AddPage` method to append a single page, or the `AddPageRange` method to append a range of pages. Once you have added all the pages in the required order, you can apply them to the documents by calling the `Merger.ApplyPageBuilder` method.

{{< alert style="info" >}}
`PageBuilder` works with paged formats such as PDF, Word processing documents and multi-page TIFF images. It is not available after a join with `ImageJoinOptions`, and while a spreadsheet joined with `SpreadsheetJoinMode.Rows` is pending: in both cases `CreatePageBuilder` or `ApplyPageBuilder` throws `GroupDocsMergerException`.
{{< /alert >}}


## Specifying the required pages by their number

The `AddPage` method allows several ways to define the page to be added.
The easiest way is to pass the `IPageInfo` object that describes the page's source document and its number. 

Here are the steps to combine several pages from various documents specifying the pages by their numbers:

*   Create a [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object and provide the path or stream of the source file.
*   Use the [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join/#join_3) to add another source document. Repeat this step for each document you want to merge.
*   Create a [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/) object by calling the `Merger.CreatePageBuilder` method.
*   Call the [AddPage](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/addpage) method and pass the `IPageInfo` object describing the appropriate page. Note that the `Documents` and `Pages` collections are zero-based: `Documents[0].Pages[0]` is page 1 of the first document.  Repeat this step for every page you want to add.
*   Use the [ApplyPageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/applypagebuilder) method to apply the specified order of pages to the merged document.
*   Save the resulting document by calling the [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and providing a file path.


{{< tabs "merge-pages-in-order-by-page" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Builders;
// ...

string filePath = "sample1.docx";
string filePath2 = "sample2.docx";
string filePathOut = "./result.docx";

using (Merger merger = new Merger(filePath))
{
    merger.Join(filePath2);

    PageBuilder pageBuilder = merger.CreatePageBuilder();
    // Add page 1 from the first document
    pageBuilder.AddPage(pageBuilder.Documents[0].Pages[0]);
    // Add page 3 from the second document
    pageBuilder.AddPage(pageBuilder.Documents[1].Pages[2]);
    // Add page 2 from the first document
    pageBuilder.AddPage(pageBuilder.Documents[0].Pages[1]);
    // Add page 2 from the second document
    pageBuilder.AddPage(pageBuilder.Documents[1].Pages[1]);
    // Add page 1 from the second document
    pageBuilder.AddPage(pageBuilder.Documents[1].Pages[0]);
    // Add page 3 from the first document
    pageBuilder.AddPage(pageBuilder.Documents[0].Pages[2]);

    // Apply the page order
    merger.ApplyPageBuilder(pageBuilder);

    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 13 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/merge-pages-in-arbitrary-order/MergePagesInOrderByPage/result.docx)
{{< /tab >}}
{{< /tabs >}}

## Specifying the required pages by document index and page number

When adding many pages, taking them from the `Documents` and `Pages` collections is not optimal, since that requires loading document information. To improve performance, you can skip loading the document information and pass the document index and the page number directly.

To combine several pages from various documents specifying the document index and the page number:

*   Create a [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object and provide the path or stream of the source file.
*   Use the [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join/#join_3) to add another source document. Repeat this step for each document you want to merge.
*   Create a [PageBuilderOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/pagebuilderoptions/) object and set the `LoadDocumentInfo` property to `false`.
*   Create a [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/) object by calling the `Merger.CreatePageBuilder` method and pass the `PageBuilderOptions` to it.
*   Call the [AddPage](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/addpage) method and pass the source document index (starting from 0) and the number of the needed page (starting from 1). Repeat this step for every page you want to add.
*   Call the [ApplyPageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/applypagebuilder) method to apply the specified order of pages to the merged document.
*   Save the resulting document by calling the [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and providing a file path.

{{< tabs "merge-pages-in-order-by-number" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Builders;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample1.docx";
string filePath2 = "sample2.docx";
string filePathOut = "./result.docx";

using (Merger merger = new Merger(filePath))
{
    merger.Join(filePath2);

    PageBuilderOptions pageBuilderOptions = new PageBuilderOptions();
    pageBuilderOptions.LoadDocumentInfo = false;

    PageBuilder pageBuilder = merger.CreatePageBuilder(pageBuilderOptions);
    // Add page 1 from the first document
    // AddPage takes the document's index (0 is the document the Merger opened, 1 the first one joined) and the page number
    pageBuilder.AddPage(0, 1);
    // Add page 3 from the second document
    pageBuilder.AddPage(1, 3);
    // Add page 2 from the first document
    pageBuilder.AddPage(0, 2);
    // Add page 2 from the second document
    pageBuilder.AddPage(1, 2);
    // Add page 1 from the second document
    pageBuilder.AddPage(1, 1);
    // Add page 3 from the first document
    pageBuilder.AddPage(0, 3);

    // Apply the page order
    merger.ApplyPageBuilder(pageBuilder);

    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 13 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/merge-pages-in-arbitrary-order/MergePagesInOrderByNumber/result.docx)
{{< /tab >}}
{{< /tabs >}}
## Specifying the range of the required pages

When you need to add multiple pages at once, you can use the `AddPageRange` method. It accepts an array of `IPageInfo` objects, each describing the appropriate page.

Here are the steps to combine several pages from various documents specifying them as a range:

*   Create a [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object and provide the path or stream of the source file.
*   Use the [Join](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/join/#join_3) to add another source document. Repeat this step for each document you want to merge.
*   Create a [PageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/) object by calling the `Merger.CreatePageBuilder` method.
*   Call the [AddPageRange](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.builders/pagebuilder/addpagerange) method and pass an array of `IPageInfo` objects describing the appropriate pages. Please note that the `Documents` and `Pages` collections are zero-based: `Documents[0].Pages[0]` is page 1 of the first document.
*   Use the [ApplyPageBuilder](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/applypagebuilder) method to apply the specified order of pages to the merged document.
*   Save the resulting document by calling the [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and providing a file path.


{{< tabs "merge-pages-in-order-as-range" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Builders;
using GroupDocs.Merger.Domain.Result;
// ...

string filePath = "sample1.docx";
string filePath2 = "sample2.docx";
string filePathOut = "./result.docx";

using (Merger merger = new Merger(filePath))
{
    merger.Join(filePath2);

    PageBuilder pageBuilder = merger.CreatePageBuilder();
    // Specify a range of pages
    IPageInfo[] range = new IPageInfo[] {
                    pageBuilder.Documents[0].Pages[0], // Page 1 from the first document
                    pageBuilder.Documents[1].Pages[2], // Page 3 from the second document
                    pageBuilder.Documents[0].Pages[1], // Page 2 from the first document
                    pageBuilder.Documents[1].Pages[1], // Page 2 from the second document
                    pageBuilder.Documents[1].Pages[0], // Page 1 from the second document
                    pageBuilder.Documents[0].Pages[2], // Page 3 from the first document
                };
    // Append a range of pages
    pageBuilder.AddPageRange(range);

    // Apply the page order
    merger.ApplyPageBuilder(pageBuilder);

    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/merge-pages-in-arbitrary-order/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 13 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/merge-pages-in-arbitrary-order/MergePagesInOrderAsRange/result.docx)
{{< /tab >}}
{{< /tabs >}}
